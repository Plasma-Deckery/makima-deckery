# deckery-controller

Steam Deck controller library used by `makima-deckery` and `deckery-auth` (through its `deckery-input` crate).

The crate owns everything specific to the Steam Deck as a physical device: finding the raw controller hidraw node, reading its HID reports, turning them into button/axis events and trackpad frames, haptic playback, click-pressure thresholds, and Lizard Mode suppression. Higher-level concerns — input mapping, virtual devices, config routing — belong in the consuming binary.

The crate is hidraw-only. The earlier evdev backend, with its reconnecting reader, `EVIOCGRAB` handling and the D-Bus grab-yield protocol (`org.Deckery.Controller1`), was removed (issue #47). Suspend/resume is handled by the consumer: makima watches logind itself (`src/resume_watcher.rs`) and rebuilds the session.

---

## Module layout

```
lib.rs              SteamDeckController, ControllerSession, ControllerEvent, hidraw discovery
hidraw.rs           PadFrame reader + unified writer (owns the hidraw fd)
hid_report.rs       raw 64-byte report → ControllerEvent::Input (buttons, sticks, triggers, pads)
haptic.rs           HapticPulse / HapticChain / HapticRequest + async player task
lizard_mode.rs      Lizard Mode suppression config and report builders
```

---

## Getting started

Construct a `SteamDeckController` either from a known evdev path (makima, which finds the device through its config's `[device] names`) or by scanning for the device by name (deckery-auth, standalone tools):

```rust
// From a known path:
let controller = SteamDeckController::from_evdev(Path::new("/dev/input/event7"));

// Or by scanning evdev names ("Steam Deck", "Valve Software Steam Controller"):
let controller = SteamDeckController::find().ok_or("no Steam Deck controller found")?;
```

Both look up the hidraw sibling immediately (`controller.hidraw_path`). Then call `start()` to spawn the background tasks:

```rust
let session = controller.start(
    device_error_notify.clone(),
    Some(LizardModeSuppression { suppress_buttons: true, suppress_mouse: true }),
).await?;
```

`start()` fails with `io::ErrorKind::NotFound` when no hidraw sibling was found.

`ControllerSession` holds the caller-facing ends of all internal channels:

- `event_rx: Receiver<ControllerEvent>` — button and axis events synthesised from the hidraw reports.
- `pad_rx: Option<Receiver<PadFrame>>` — trackpad frames, sent only when a report changed them. Always `Some` from `start()`.
- `haptic_tx: Option<Sender<HapticRequest>>` — send haptic chains here. Always `Some` from `start()`.
- `lizard_mode: LizardModeHandle` — call `.set(cfg)` to update Lizard Mode suppression live. **Must be kept alive** for the session lifetime — dropping it shuts down the hidraw writer.
- `click_pressure: Option<ClickPressureHandle>` — call `.set(Some(cfg))` once at session start; the firmware keeps the value until a USB reset. Dropping the handle does not stop the writer.

---

## Events

```rust
ControllerEvent::Input(InputEvent)  // a synthesised button/axis event
ControllerEvent::Reconnected        // kept for consumers; not sent by the hidraw backend
ControllerEvent::ReleaseAll         // kept for consumers; nothing sends it since the grab protocol was removed
```

`Input` events reproduce what the hid-steam evdev gamepad device would have emitted. This is needed because, on newer kernels, hid-steam removes that evdev device while a process holds the hidraw node open. The button and axis map in `hid_report.rs` was cross-checked against the kernel driver's `steam_deck_button_mappings` / `steam_deck_axis_mappings`.

On a hidraw read error the reader exits and fires `device_error_notify`, so the consumer can rebuild the session.

---

## Haptics

Send `HapticRequest { pad, chain }` on `haptic_tx`. A `HapticChain` is either `Single(HapticPulse)` or `Chain(Vec<HapticChainStep>)`, where each step is a pulse plus an optional `pause_ms`. The player task evaluates the chain, sleeping between steps, and hands each pulse to the writer as feature report `0x8F`, so the caller never waits.

`HapticPulse` defaults (serde): `duration_us = 8000`, `interval_us = 8000`, `count = 3`, `gain_db = 0`.

`HapticPad::Left` and `Right` are sent as wire values 1 and 0, the reverse of the hid-steam constant names — measured on hardware.

---

## Lizard Mode suppression

The Steam Deck controller ships in Lizard Mode: it emulates a mouse and keyboard so Steam's UI works without a driver. The writer suppresses it with a heartbeat every 4 s: `suppress_buttons` sends `0x81` (clear digital mappings), `suppress_mouse` sends `0x87` setting the trackpads to `TRACKPAD_NONE` (the full settings report on the first send, SDL's minimal watchdog report after that). When the heartbeat stops, the firmware turns Lizard Mode back on after about 8 s. Dropping `LizardModeHandle` stops the heartbeat and exits the writer.

```rust
// Live update without session restart:
session.lizard_mode.set(Some(LizardModeSuppression {
    suppress_buttons: true,
    suppress_mouse:   true,
}));
```

`LizardModeSuppression::from_setting("buttons,mouse")` parses makima's `SUPPRESS_LIZARD_MODE` value; `"false"`, `"off"`, `"none"`, `"0"` return `None`.

---

## hidraw discovery

`find_controller_hidraw_for_evdev` walks sysfs from the evdev node up to its USB device and collects the hidraw nodes under that device. The raw controller channel is the one without an `input/` subdirectory; the others back the emulated keyboard and mouse. The first such node by name wins.

```
evdev:  /sys/class/input/eventN/device  → …/usb_device/usb_iface/HID_A/input/inputN
hidraw: /sys/class/hidraw/hidrawN/device → …/usb_device/usb_iface/HID_B   (no input/ → raw controller)
        /sys/class/hidraw/hidrawM/device → …/usb_device/usb_iface/HID_C   (has input/ → emulated)
```

Comparing at the USB-device level rather than the interface also covers QEMU passthrough, where each HID interface is its own USB interface.

---

## Testing

`cargo test -p deckery-controller` runs without hardware:

- `hidraw.rs` — `PadFrame` offsets and click/touch bits, ordering of frames, the haptic report layout and pad wire values, and the writer's lifetime (exits when the haptic channel or Lizard handle goes, survives click-pressure drops and updates, heartbeat fires after the interval).
- `hid_report.rs` — synthesis: nothing for an unchanged report, buttons, stick axes and Y negation, triggers not negated, only changed fields.
- `haptic.rs` — chain evaluation and timing (with `tokio::time::pause`).
- `lizard_mode.rs` — `from_setting` parsing and the report builders.
- `lib.rs` — discovery and `start()` failing without a hidraw sibling.

---

## Limitations

**hidraw discovery is sysfs-dependent.** Non-standard kernel configurations, containers without `/sys`, or non-Steam Deck hardware give `hidraw_path = None`, and `start()` fails.

**`click_pressure` is not re-sent on USB reset.** The firmware keeps click-pressure thresholds until a USB reset; after one it reverts to its default. The library does not re-send on its own; makima sets it again when it rebuilds the session.
