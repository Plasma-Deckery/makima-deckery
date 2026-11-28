# Makima Deckery

> Deckery-specific fork of [cyber-sushi/makima](https://github.com/cyber-sushi/makima).

The heart of Deckery — the input remapper. Reads the Steam Deck's controller reports directly from hidraw (other devices: evdev), applies a TOML config, and emits keyboard/mouse events via uinput. Part of [Plasma Deckery](https://github.com/Plasma-Deckery/deckery).

---

## Setup

Makima Deckery is installed and managed as part of the Deckery suite.

→ [Deckery Setup Guide](https://plasma-deckery.github.io/deckery/setup-guide/)

`install.sh` (one-time setup and build) and `redeploy.sh` here are for development from source.

---

## Development

All development happens inside the `deckery` distrobox container (created by `install.sh`, shared with deckery-hud). After making source changes:

```bash
bash redeploy.sh          # build + restart service in one step
```

Running tests and building manually inside the container:

```bash
distrobox enter deckery
cargo build --release
cargo test
```

Or in one line without entering the container:

```bash
distrobox enter deckery -- cargo test
```

---

## What's different from upstream

- **Bug fixes** — D-Pad remapping, x11rb Wayland crash, evdev reconnect on device error (all submitted as upstream PRs)
- **Event-driven window focus** — KWin D-Bus script on KDE, Hyprland's event socket (`$XDG_RUNTIME_DIR/hypr/…`, `/tmp/hypr` on older releases) on Hyprland; no polling, no latency. sway and niri are polled. The desktop comes from the session's `XDG_CURRENT_DESKTOP` (the unit no longer hard-codes it), or from the running compositor process (`src/desktop_detect.rs`)
- **Per-app configs with inheritance** — app overrides only declare what differs; base config is merged at runtime
- **Binding attributes** — `label`, `note`, `silent`, `haptic`, `no_pause` and `while_gaming` per binding
- **Hints** — display-only labels for shortcuts that already fall out of the base config (R5 emits Ctrl, so R5+Up *is* Ctrl+Up) but had no entry anywhere and were therefore invisible in the HUD. A `[hints]` line attaches a name without creating a binding or touching the event path → [docs/hints.md](docs/hints.md)
- **Gaming Mode** — Steam games are auto-detected on window focus (after a configurable focus delay, `focus_threshold_ms`) and activate Gaming Mode, disabling remapping except `while_gaming` bindings so Deckery and in-game input don't collide
- **Auto-mute** — `auto_mute = true` mutes a Steam game while its window is not focused and unmutes it when you come back
- **Haptic feedback** — configurable haptic pulses on the Steam Deck's trackpad actuators, triggered by bindings (`haptic =`), trackpad clicks, movement, trackball rolling and two-finger gestures, and Gaming Mode transitions
- **State export** → `$XDG_RUNTIME_DIR/makima-state.json` — all state needed for a real-time button preview HUD: active bindings, modifier context, currently held buttons, last executed action, and analog sensor values (sticks, trackpads, IMU)
- **Trackpad modes** — each trackpad emulated as a standard system touchpad device (activating existing gesture recognition tools) or run as a trackball; both together can form one two-finger gesture device
- **Lizard Mode suppression** — periodic hidraw heartbeat keeps the `hid-steam` kernel driver's built-in mouse/scroll fallback disabled without Steam running; configurable via `SUPPRESS_LIZARD_MODE`
- **Control socket** — pause/resume, Gaming Mode, switching configs and exclusive groups, analog export, via `$XDG_RUNTIME_DIR/makima-control.sock`
- **Steam Deck keycodes** — `BTN_GRIPL/R/L2/R2` for the back paddles via patched `evdev` crate
- **Test suite** — unit tests for resolver, state export, analog helpers, config parsing, trackpad routing and haptic report encoding, plus end-to-end tests that drive the real event loop (`src/event_loop/tests/`)

→ [Full documentation](https://plasma-deckery.github.io/deckery/projects/makima-deckery/)

---

### Binding attributes

Bindings support an extended inline-table syntax alongside the simple array form:

```toml
[remap]
L1-X = { keys = ["KEY_LEFTCTRL", "KEY_C"], label = "Copy (Ctrl+C)" }
R2   = { keys = ["BTN_LEFT"], no_pause = true, silent = true, haptic = { pad = "right" } }

[commands]
L3 = { run = ["deckery-hud-toggle"], no_pause = true, label = "Toggle HUD" }
```

Button names are the aliases the base config's `[device] aliases` declares (`L1`, `X`, `R5`, …); the kernel names (`BTN_TL`, …) work too.

→ [Full bindings reference](https://plasma-deckery.github.io/deckery/projects/makima-deckery/bindings/)

---

### Application-aware configuration

On window focus change, makima automatically loads the matching per-app config. App overrides only declare what differs from the base config — everything else is inherited. Filenames are free: a config declares what it is through its content — `[device]` makes it a base config, `[module]` gives it activation conditions.

```toml
# apps/Firefox.toml
[module]
match_window_class = ["firefox", "org.mozilla.firefox"]

[remap]
R1-Left  = ["KEY_LEFTALT", "KEY_LEFT"]   # R1+← → Back
R1-Right = ["KEY_LEFTALT", "KEY_RIGHT"]  # R1+→ → Forward
R1-Y     = ["KEY_LEFTCTRL", "KEY_R"]     # R1+Y → Reload
```

Any button used on the left of a combo is a modifier automatically; `CUSTOM_MODIFIERS` in `[settings]` is only needed for a modifier that appears in no combo.

---

### Trackpad emulation as system touchpads

Steam Deck trackpads are similar to laptop trackpads — even including haptic feedback coils. As part of the Steam Deck controller, they are invisible to the standard Linux input stack. Normally Steam Input is required to read from them and emulate mouse movements. Deckery reads the raw data streams and emulates both pads as standard Linux multitouch devices.

→ [Trackpad architecture reference](https://plasma-deckery.github.io/deckery/reference/trackpad-architecture/)

```toml
[trackpad.left]
mode = "mt-trackpad"   # creates "Deckery Left Trackpad" virtual MT device

[trackpad.right]
mode = "mt-trackpad"   # creates "Deckery Right Trackpad" virtual MT device

[trackpad]
combined_gesture_device = true   # also creates "Deckery Combined Trackpad" for two-finger gestures
# mode = "disabled" # default per pad — no virtual device, but position is still tracked in state.json
# mode = "trackball" # relative pointer with momentum, like Steam Input's trackball option
```

Setting `combined_gesture_device = true` enables both trackpads simultaneously for pinch-zoom and scroll. When one finger lifts, the other pad goes back to its own device once it lifts too or moves on noticeably, so the gesture's kinetic scroll is not cancelled.

A pad in `mode = "trackball"` drives the pointer instead of acting as a touchpad: finger movement moves it, a flick sets it rolling, friction slows it down, and touching the pad again stops it. The pad ticks as the ball rolls, faster at speed. Dragging and rolling tick on one raster, the pad's `grid` (cells across the pad, default 8). Its keys (`sensitivity`, `friction`, `min_fling_speed`, `stop_speed`, `grid`, `haptic.on_roll`) are documented at the top of `src/trackball.rs`.

Haptic feedback is configurable per pad: press and release edges are independent events, and distance-gated movement haptics are also supported. Every haptic value takes the same form as a binding's `haptic =` without `pad`: a single event (`{ duration_us = 4000, count = 1 }`) or a list of steps with `pause_ms`. What gates a movement tick — `pixel_interval` (default 12000 raw units on a pad, 3000 on the gesture device) or a trackball's `grid` — is a key of the pad section, not of the haptic. See the [trackpad configuration docs](https://plasma-deckery.github.io/deckery/projects/makima-deckery/trackpad/) for the full config reference.

> **Tip:** makima writes "Tap to click" off for the Deckery pads by default (`[trackpad.<side>.kde] tap_to_click`). If you turn it on and use quick two-hand gestures (e.g. pinch-zoom), expect stray clicks. Touching down with one pad slightly before the other briefly routes through that pad's individual channel before gesture mode activates; the router's forced clean-lift on gesture entry looks like a fast tap-and-release to libinput, which tap-to-click would otherwise turn into a spurious click.

---

### Lizard Mode suppression

The `hid-steam` kernel driver keeps a built-in mouse/scroll fallback ("Lizard Mode") active unless suppressed. Without it, trackpads emit mouse events directly via the kernel driver, bypassing makima entirely.

Makima-deckery suppresses it via a periodic hidraw heartbeat. It is on by default (`SUPPRESS_LIZARD_MODE = "buttons,mouse"`). If makima exits, the heartbeat stops and Lizard Mode re-activates within ~8 s.

→ [Full Lizard Mode reference](https://plasma-deckery.github.io/deckery/reference/lizard-mode/)

---

### State export → `$XDG_RUNTIME_DIR/makima-state.json`

On every input event, makima writes a fully-resolved state snapshot to `$XDG_RUNTIME_DIR/makima-state.json`. This allows the Deckery HUD overlay to display live button mappings without re-implementing any of makima's lookup logic. In paused mode, it enables a live preview of button combinations without any actions firing.

→ [Full state.json reference](https://plasma-deckery.github.io/deckery/reference/state-json/)
