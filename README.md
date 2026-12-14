# DPS

**DPS** stands for **D**iscord **P**hoenix **S**tereo - the stereo microphone fix for **Discord Phoenix** on Windows.

DPS is a small native add-on that runs inside Discord's media engine. Discord
captures your microphone in mono even when the input device has two channels;
DPS keeps capture at 2 channels and sends Opus in stereo. Nothing in the
Discord installation is modified.

## Preview

![DPS overlay](assets/overlay.png)

## Supported

- **Discord Phoenix** (the new Discord client): Stable, PTB, Canary and Development
- Windows 10 / 11 x64

## Download and use

1. Get `DPS.exe` from the [Releases](https://github.com/Kamar-Musik-Studio/DPS/releases) page.
2. Run it and accept the UAC prompt. It closes the running Discord clients, installs the payload, injects, and reopens the same clients.
3. In Discord, open Settings -> Voice & Video and set:
   - Input Profile: `Custom`
   - Noise Suppression: `None`
   - Echo Cancellation: `Off`
   - Automatic Gain Control: `Off`
   - Bypass System Audio Input Processing: `On`
4. Join (or rejoin) a voice channel. `Alt+Shift+S` shows or hides the overlay.

The overlay has L/R meters, the `LIMIT`, `ECHO` and `CBR/VBR` switches, a gain
slider with presets, and a `?` help page.

## What's new

See [CHANGELOG.md](CHANGELOG.md).

## Notes

- Only Discord's audio path is touched. The UI and other Discord features are left alone.
- Regular Discord (Electron) is not modified - it is only closed and reopened if it was running.
- Hooks are resolved structurally, so minor Discord updates usually keep working.

## License

MIT

## Links

- Discord: https://discord.gg/CVN2e4H54A
- GitHub: https://github.com/Kamar-Musik-Studio
