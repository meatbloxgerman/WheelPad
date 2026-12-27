# WheelPad

**Turn your Thrustmaster T80 racing wheel into a virtual Xbox 360 controller.** Free and open source, written in Rust.

Some games, for example many Roblox experiences, work with a controller but not with a steering wheel. WheelPad reads your wheel and presents it to Windows as an Xbox controller.

> **Early release:** WheelPad has not been widely tested yet. Please report problems under *Issues*.

## Features

- Virtual Xbox 360 controller: steering, triggers, buttons and D-Pad
- Click a button on the on-screen controller to assign it
- Send keyboard keys from wheel buttons (for example `E` to shift up)
- Response curves with deadzone, output limit, axis inversion and a cubic spline editor
- 5-step calibration for steering and pedals
- Live view of the wheel, pedals and buttons
- Single `.exe`, no Python needed

## Requirements

- Windows 10 or 11 (64-bit)
- [ViGEmBus driver](https://github.com/nefarius/ViGEmBus/releases) (no longer maintained by its author, but required)
- Thrustmaster T80. Other wheels may work, but are untested.

## Getting started

1. Install the ViGEmBus driver.
2. Download `WheelPad.exe` from the **Releases** page.
3. Plug in your wheel and start WheelPad.
4. Open the **Calibration** tab and follow the 5 steps.
5. Assign your buttons, then start your game.

Your settings are saved in `wheelpad.json` next to the `.exe`.

## Troubleshooting

| Problem | Solution |
|---|---|
| "ViGEmBus driver missing" | Install the driver and restart WheelPad. |
| "No wheel found" | Check the USB connection and wait a few seconds. |
| Inputs happen twice | Close other mapping tools (x360ce, JoyToKey, ...). You can hide the real wheel with [HidHide](https://github.com/nefarius/HidHide). |
| Windows SmartScreen warning | The file is not code-signed. You can also build it yourself. |

## Build from source

Install [Rust](https://rustup.rs), then run:

```
cargo build --release
```

## License

MIT, see [LICENSE](LICENSE).

## Disclaimer

WheelPad is an independent fan project. It is not affiliated with or endorsed by Thrustmaster, Microsoft, Xbox or Roblox. All trademarks belong to their owners. Use at your own risk and follow the rules of the games you play.
