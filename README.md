<div align="center">

<img src="assets/icon.png" width="64" alt="DPS icon" />

# DPS

**D**iscord **P**hoenix **S**tereo

True stereo microphone for Discord Phoenix on Windows.

[![Platform](https://img.shields.io/badge/platform-Windows%20x64-FF5A1F?style=flat-square)](#)
[![Discord](https://img.shields.io/badge/Discord-Phoenix-5865F2?style=flat-square&logo=discord&logoColor=white)](#)
[![Codec](https://img.shields.io/badge/Opus-stereo%20384k-FF5A1F?style=flat-square)](#)
[![License](https://img.shields.io/badge/license-MIT-8C8C8C?style=flat-square)](#)
[![Server](https://img.shields.io/badge/Discord-join%20server-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/CVN2e4H54A)

</div>

---

**DPS** is a native add-on for **Discord Phoenix** that keeps your microphone
in real 2-channel stereo all the way to Opus, instead of the mono downmix
Discord normally produces. It ships with a docked ember-themed overlay that
also hosts a parametric EQ, a compressor, gain and limiter controls.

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
- True-peak limiter (`LIMIT`), acoustic echo canceller (`AEC`) and APM bypass
- Parametric EQ: peak / low shelf / high shelf / low pass / high pass, editable
  gain and Q, presets
- Compressor with presets and a live gain-reduction meter
- Built-in gain boost (-12 to +30 dB)
- Docked overlay with live L/R meters, `Alt+Shift+S` to show or hide
- Updates itself in place - no Discord restart since v1.6.1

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

### Updating

When a newer release exists, the overlay footer shows
`UPDATE vX.Y.Z - klik untuk pasang`. Click it and DPS replaces itself in place:
Discord stays open (v1.6.1 and newer) and you only rejoin voice. Releases
before v1.6.1 restart Discord once.

## Overlay controls

| Control | What it does |
| --- | --- |
| L / R meters | Move only when real stereo separation is detected. Flat = mono. |
| `LIMIT` | True-peak lookahead limiter (inter-sample safe) |
| `AEC` | Acoustic echo cancellation using the speaker loopback |
| `CBR 384k` / `VBR 64-384k` | Constant or variable bitrate |
| `GAIN` slider + presets | Send volume (-12 to +30 dB) |
| `EQ` | EQ page: click the curve to add a band, click a dot to select it, edit type / gain / Q, apply presets |
| `COMP` | Compressor page: threshold, ratio, attack, release, makeup, presets, GR meter |
| `UPDATE` line | Appears when a newer release exists; installs in place |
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

**Do I have to close Discord to update DPS?**
No since v1.6.1. Click the `UPDATE` line in the overlay: the new DLL loads into
the running Discord. Rejoin voice afterwards to re-create the encoder.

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

## Links

- Discord: https://discord.gg/CVN2e4H54A
- GitHub: https://github.com/Kamar-Musik-Studio

## License

MIT
