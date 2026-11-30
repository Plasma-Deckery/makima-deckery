# AGENTS.md — makima-deckery

This is the input engine of [Deckery](https://github.com/Plasma-Deckery/deckery):
it reads the Steam Deck's controller and turns buttons, combos, sticks and
trackpads into keys, shortcuts, commands and haptics. It is a fork of
[cyber-sushi/makima](https://github.com/cyber-sushi/makima).

**Read the main [AGENTS.md](https://github.com/Plasma-Deckery/deckery/blob/main/AGENTS.md)
first.** It explains the project, the request to contribute here or fork it
rather than build another tool from scratch, the proof-of-concept flow (a
rough PoC in an issue or draft PR is enough; the maintainer integrates and
reviews it), and the license. This file only adds what is specific to this repo.

**Don't like how makima behaves?** Forking is fine, merging back is better.
Before you diverge, look for the place where your preference could be
configurable: most behaviour here is already driven by TOML (bindings, modes,
trackpad settings, Gaming Mode) and desktop specifics sit behind adapters. A
new config key, mode or adapter, proposed here or built in your fork, lets
both behaviours coexist. The design principles behind this are in the main
AGENTS.md under *Design philosophy*; the conventions below are how they look
in this crate.

## Layout

| Area | Where |
|---|---|
| Config: parse, merge, discovery, layering, activation | `src/config.rs`, `src/config_registry.rs`, `src/preferences.rs`, `src/resolver.rs` → [docs/config-registry.md](docs/config-registry.md) |
| Hints (labels for shortcuts that need no binding) | [docs/hints.md](docs/hints.md) |
| Pure decisions | `src/machine.rs` (what an event means: frames out, state changes), `src/decode.rs` (what a raw Deck event is), `src/ledger.rs` (what is held down; the only source of key-ups) |
| The reader that applies them | `src/event_loop/` (`read_event.rs`, `convert_event.rs`, `ipc.rs`, `state.rs`, `sticks.rs`) |
| Output | `src/output/` (`action.rs`: the `OutputAction` vocabulary; `outputs.rs`: uinput devices, and the `Tap` used in tests), `src/virtual_devices.rs` |
| Devices and session | `src/udev_monitor.rs`, `src/device_tasks.rs`, `src/device_session.rs`, `src/session.rs` |
| Trackpads | `src/trackpad.rs`, `src/trackpad_router.rs`, `src/mt_trackpad.rs`, `src/gesture_pad.rs`, `src/scroll_pad.rs`, `src/trackball.rs` |
| Compositor adapters (window focus) | `src/compositor/`: `kde.rs`, `hyprland.rs`, `fallback.rs`; `mod.rs` says how to add one |
| Gaming Mode | `src/game_focus.rs`, `src/steam_detector.rs` |
| State out | `src/state_export.rs` (build the snapshot), `src/state_writer.rs` (write it) |
| Steam Deck hardware | `deckery-controller/` crate: hidraw, HID report decoding, haptics, lizard mode |
| Diagnostics | `src/bin/trace_record.rs` (records raw evdev + hidraw traces) |

The wider picture (services, `state.json`, the control socket) is in Deckery's
[architecture doc](https://github.com/Plasma-Deckery/deckery/blob/main/docs/reference/architecture.md).

## Building and testing

Builds run inside the `deckery` distrobox that the Deckery installer creates:

```bash
distrobox enter deckery -- cargo test
distrobox enter deckery -- cargo clippy --all-features --workspace --tests --no-deps
distrobox enter deckery -- cargo fmt --check
bash redeploy.sh          # release build, copy to ~/.local/bin, restart makima.service
```

CI runs `cargo check`, `cargo fmt` and `cargo clippy` on pushes to `main`, and
`cargo fmt` on pull requests.

Where the tests are:

- **Unit tests** sit next to their module as `<module>_tests.rs`, included with
  `#[path = "…_tests.rs"] mod tests;`. Larger suites are split by area into a
  directory: `machine_tests/`, `config_registry_tests/`, `state_export_tests/`.
- **End-to-end tests** in `src/event_loop/tests/` drive the production reader:
  Steam Deck input in through its channel, the real read loop, control-socket commands and
  Gaming Mode setter, configs loaded through `ConfigRegistry::load` from a
  scratch directory, and a `Tap` as the only output. No `/dev/uinput`, no
  session, no state file. A stuck key or a modifier that never lets go comes
  from the order the reader applies decisions in, so bugs of that kind get a
  test here.
- Timing tests use tokio's `test-util` (`time::pause()` / `advance()`), not
  real sleeps.

## Conventions

- **Pure planner, side effects at the edge.** Decisions live in pure code
  (`machine`, `decode`, `ledger`, the resolver) that takes state and input and
  returns actions. The reader and the output layer perform them. New logic goes
  on the pure side and gets a test there; if it changes ordering, add an
  end-to-end test too.
- **Small modules.** A new feature gets its own module rather than
  being appended to an existing one. Pull shared logic out instead of copying it.
- **Comments say why.** Module docs explain what a module decides and what it
  deliberately does not.
- **Only what the Deck produces.** Inherited upstream arms for devices the Deck
  cannot produce are left alone, not extended.
- **English commits**, imperative subject that names the behaviour
  ("Release the old hat direction on a direct reversal"), body with the reason.
- **Upstream:** this is a fork. Fixes that also apply to upstream makima are
  worth offering there too.

## Good places to help

- **Compositor adapters:** Hyprland exists but is untested on real hardware
  ([#36](https://github.com/Plasma-Deckery/makima-deckery/issues/36)); Sway and
  Niri have none yet.
- **DE-agnostic trackpad defaults** instead of KDE's `kcminputrc`
  ([#37](https://github.com/Plasma-Deckery/makima-deckery/issues/37)).

## License

GPL-3.0, like all of Deckery, including the notices inherited from upstream
makima. See [LICENSE](LICENSE) and the license section of the main AGENTS.md.
