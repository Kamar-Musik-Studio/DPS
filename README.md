<div align="center">

<img src="assets/icon.png" width="64" alt="DPS icon" />

# DPS

**D**iscord **P**hoenix **S**tereo

True stereo microphone for Discord Phoenix on Windows.

[![Platform](https://img.shields.io/badge/platform-Windows%20x64-FF5A1F?style=flat-square)](#)
[![Discord](https://img.shields.io/badge/Discord-Phoenix-5865F2?style=flat-square&logo=discord&logoColor=white)](#)
[![Codec](https://img.shields.io/badge/Opus-stereo%20384k-FF5A1F?style=flat-square)](#)
[![License](https://img.shields.io/badge/license-MIT-8C8C8C?style=flat-square)](LICENSE)
[![Server](https://img.shields.io/badge/Discord-join%20server-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/CVN2e4H54A)

</div>

---

**DPS** is a small native add-on for **Discord Phoenix** that keeps your
microphone in real 2-channel stereo all the way to Opus, instead of the mono
downmix Discord normally produces.

## Preview

![DPS overlay](assets/overlay.png)

## The problem

Discord always captures the microphone as a single channel - even when the
input device has two. A stereo interface, a mixer, or a DAW chain gets folded
down to mono, and the stereo image is lost for music, instruments, ASMR and
any stereo effect.

## What it does

- Keeps microphone capture stereo (2 channels, 48 kHz)
- Sends stereo Opus at a configurable bitrate (384 kbps by default)
- Optional true-peak limiter, echo suppression and APM bypass
- Small overlay with L/R meters, toggles and a gain slider

## Supported

| | |
| --- | --- |
| Client | **Discord Phoenix** - Stable, PTB, Canary, Development |
| OS | Windows 10 / 11 x64 |

## Download and use

1. Get `DPS.exe` from the **[Releases](https://github.com/Kamar-Musik-Studio/DPS/releases)** page.
2. Run it and accept the UAC prompt. It closes the running Discord clients, installs the payload, injects, and reopens the same clients.
3. In Discord, open **Settings → Voice & Video**. DPS already bypasses Discord's
   own audio processing, so the important one is the input profile - the rest
   matters only if you turn that bypass off:

   | Setting | Value |
   | --- | --- |
   | Input Profile | `Custom` |
   | Noise Suppression | `None` |
   | Echo Cancellation | `Off` |
   | Automatic Gain Control | `Off` |
   | Bypass System Audio Input Processing | `On` |

4. Join (or rejoin) a voice channel. `Alt+Shift+S` shows or hides the overlay.

## Overlay controls

| Control | What it does |
| --- | --- |
| L / R meters | Move only when real stereo separation is detected. Flat = mono. |
| `LIMIT` | Soft limiter, prevents harsh clipping |
| `AEC` | Echo cancellation (experimental) |
| `CBR 384k` / `VBR 64-384k` | Constant or variable bitrate |
| `GAIN` slider + presets | Send volume (-12 to +30 dB) |
| `?` | Built-in help page |
| `−` / `×` | Collapse to a small badge / hide |

## FAQ

**Does it modify Discord?**
No. DPS works in memory only - no Discord file is patched, and no network or
account access is involved.

**Does it work with normal Discord?**
No. It targets **Discord Phoenix** (the new client). Regular Electron Discord
is left alone - DPS only closes and reopens it if it was running.

**Do my friends need it too?**
No. Only the sender needs DPS. Listeners hear stereo if their device and
headset support it.

**Why is my meter flat?**
The input is mono. Set the Windows recording device to 2 channels / 48 kHz
(or route a stereo signal through a virtual mixer), then rejoin voice.

**Will it survive Discord updates?**
Usually. Hooks are resolved structurally, so minor updates keep working. If a
big update breaks it, a DPS update is needed.

## Troubleshooting

- **Overlay not visible** - press `Alt+Shift+S`, make sure Discord Phoenix is
  running, then run `DPS.exe` again.
- **No stereo** - check the Windows recording device is 2ch/48 kHz and Input
  Profile is `Custom`. If you disabled the APM bypass, also turn noise
  suppression / echo cancellation / AGC off.
- **Discord won't start after using DPS** - close all Discord windows, then run
  `DPS.exe` again. To disable injection completely, create an empty file named
  `disable_hook` in `%LocalAppData%\PhoenixStereo`.

## Notes

- Only Discord's audio path is touched. The UI and other Discord features are left alone.
- Regular Discord (Electron) is not modified - it is only closed and reopened if it was running.

## Credits

- [99f9/PhoenixStereo](https://github.com/99f9/PhoenixStereo) - original project. Its overlay UI was used as a reference and has been redesigned for DPS.

## Links

- Discord: https://discord.gg/CVN2e4H54A
- GitHub: https://github.com/Kamar-Musik-Studio

## License

MIT
