# DPS

Stereo microphone fix for Discord Phoenix on Windows.

Discord captures the microphone in mono even when the input device has two
channels. DPS hooks the media engine in memory, keeps capture at 2 channels and
sends Opus in stereo. Nothing on disk is modified.

## What it does

- Keeps microphone capture stereo (2ch, 48 kHz).
- Sends stereo Opus at a configurable bitrate (384 kbps by default).
- Optional true-peak limiter, APM bypass and echo suppression.
- Small overlay with L/R meters, toggles and a gain slider.

## Requirements

- Windows 10/11 x64
- Discord Phoenix (Stable, PTB or Canary)

## Usage

Run `DPS.exe` and accept the UAC prompt. It closes the running Discord clients,
installs itself to `%LocalAppData%\PhoenixStereo`, injects, and reopens the same
clients.

Recommended Discord settings (Settings -> Voice & Video):

- Input Profile: `Custom`
- Noise Suppression: `None`
- Echo Cancellation: `Off`
- Automatic Gain Control: `Off`
- Bypass System Audio Input Processing: `On`

Then join (or rejoin) a voice channel. `Alt+Shift+S` shows or hides the overlay.

## Downloads

Builds are published on the Releases page.

## Build

```powershell
cargo build --release --workspace
```

Requires Windows x64, the Rust toolchain and the Windows SDK (`rc.exe`).

## Notes

- Only Discord's audio path is touched; the UI and other features are left alone.
- Hooks are resolved structurally, so minor Discord updates usually keep working.

## License

MIT
