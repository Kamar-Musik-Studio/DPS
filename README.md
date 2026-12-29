<div align="center">

<img src="assets/icon.png" width="64" alt="DPS icon" />

# DPS - Discord Phoenix Stereo

True stereo microphone for Discord Phoenix on Windows.

[![Download DPS.exe](https://img.shields.io/badge/download-DPS.exe-FF5A1F?style=flat-square&logo=windows&logoColor=white)](https://github.com/Kamar-Musik-Studio/DPS/releases/latest/download/DPS.exe)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-FF5A1F?style=flat-square)](#)
[![Discord](https://img.shields.io/badge/Discord-Phoenix-5865F2?style=flat-square&logo=discord&logoColor=white)](#)
[![Codec](https://img.shields.io/badge/Opus-stereo%20384k-FF5A1F?style=flat-square)](#)
[![License](https://img.shields.io/badge/license-docs%20MIT-8C8C8C?style=flat-square)](LICENSE)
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

- Injects a hook DLL into Discord's process and hooks the audio functions of
  Discord's voice engine in memory. No Discord file is modified.
- Keeps microphone capture stereo (2 channels, 48 kHz)
- Sends stereo Opus at a configurable bitrate (384 kbps by default)
- True-peak limiter (`LIMIT`), acoustic echo canceller (`AEC`) and APM bypass
- Parametric EQ: peak / low shelf / high shelf / low pass / high pass, editable
  gain and Q, presets
- Compressor with presets and a live gain-reduction meter
- Built-in gain boost (-12 to +30 dB) and a balance monitor (L · stereo · R)
  to test each side
- Docked overlay with live L/R meters, `Alt+Shift+S` to show or hide
- Updates itself in place - no Discord restart since v1.5.2

Since v1.9.3 it runs without administrator rights. It only needs elevation if
Discord itself is running as administrator.

## Supported

| | |
| --- | --- |
| Client | **Discord Phoenix** - Stable, PTB, Canary, Development |
| OS | Windows 10 / 11 x64 |

macOS and Linux are not supported yet. See [PORTING.md](PORTING.md) for the
research notes and what a port would take.

## Download and use

1. Download **[`DPS.exe` (latest)](https://github.com/Kamar-Musik-Studio/DPS/releases/latest/download/DPS.exe)**,
   or pick a version from the **[Releases](https://github.com/Kamar-Musik-Studio/DPS/releases)** page.
   `DPS.exe` is all you need.
2. Run it. It closes the running Discord clients, installs the payload, injects,
   and reopens the same clients. No administrator prompt appears unless Discord
   itself runs elevated.
3. In Discord, open **Settings → Voice & Video** and set the **Input Profile**
   to `Studio` (pure audio, no processing). Nothing else is needed - DPS also
   bypasses Discord's audio processing on top of that, so no processing runs at
   all. If you prefer `Custom`, turn Noise Suppression, Echo Cancellation and
   Automatic Gain Control off.

4. Join (or rejoin) a voice channel. `Alt+Shift+S` shows or hides the overlay.

### Updating

When a newer release exists, the overlay footer shows
`UPDATE vX.Y.Z - click to install`. It is detected automatically while Discord
runs. Click it and DPS replaces itself in place: Discord stays open (v1.5.2 and
newer) and you only rejoin voice. Older installs restart Discord once.

## Screen share fix (broken Intel AV1 encoder)

Some Intel iGPU drivers register an "AV1 encoder" Media Foundation transform on
hardware that can only *decode* AV1 (UHD 770/730, 11th-gen Iris Xe, ...).
Discord Phoenix enumerates it, offers AV1 for Go Live, fails to encode, and
stutters through a failed negotiation at every stream start - sometimes stopping
the share with `No video encoder available`.

- Since v1.11.4 the background watcher keeps Discord's on-disk encoder cache
  free of those entries (no administrator rights needed). Set
  `fix_video_encoder=0` in `%LOCALAPPDATA%\PhoenixStereo\phoenix_stereo.ini`
  to disable it.
- Since v1.11.5 `DPS.exe` also detects the broken registration while Discord is
  closed and offers a one-click repair. Windows asks for administrator approval
  only after you accept. Before anything is removed, every key is exported to
  `%LOCALAPPDATA%\PhoenixStereo\av1-fix-backup\<timestamp>\key-N.reg` and a
  `restore-encoder-fix.bat` is written next to the backups. Intel GPUs with real
  AV1 encode (Arc, Meteor Lake) and unknown models are never touched.
- A driver update can re-create the registration. If screen share stutters
  again, run `DPS.exe` once and accept the repair dialog.
- Command line: `phoenix-stereo.exe --detect-encoder-issue` (exit codes: 0
  clean, 2 fixable, 3 skipped) and `phoenix-stereo.exe --fix-screen-share`.

## Network connections

DPS has no telemetry and never sends your audio anywhere except through
Discord's own voice connection. The only connections it makes are:

| When | Address | What is sent |
| --- | --- | --- |
| While Discord runs, every 10 s | `https://github.com/Kamar-Musik-Studio/DPS/releases.atom` | A plain HTTPS GET for the release list. No account, device or audio data. |
| When you click `UPDATE` | `https://github.com/Kamar-Musik-Studio/DPS/releases/download/<version>/DPS.exe` | A plain HTTPS GET of the new build. |

Both go to GitHub. Nothing else is contacted - no analytics, no Discord API,
no third-party servers.

## Risks and removal

- **Discord account**: modifying the Discord client can be treated as a Terms
  of Service violation, and account sanctions are possible. Use it at your own
  risk.
- **Antivirus**: an unsigned tool that injects code into another process is
  often flagged heuristically. DPS is not malware, but only run builds from
  this repository's Releases page.
- **Removing DPS**: close Discord, remove `DiscordPhoenixStereo` from the
  Windows startup list (Task Manager → Startup apps), end `phoenix-stereo.exe`,
  then delete `%LOCALAPPDATA%\PhoenixStereo`. No Discord file needs repairing
  because none is modified - just start Discord normally.
- **Quick disable**: create an empty file named `disable_hook` in
  `%LOCALAPPDATA%\PhoenixStereo` to stop injection without deleting anything.

### Risk notice

The risk notice, in English and Indonesian:

> This app is not designed to read, store or send your Discord token,
> password or account data. It modifies the Discord client (DLL injection)
> and connects to the internet for updates or downloads. Modifying the client
> may violate Discord's Terms of Service, and your account could be restricted
> or blocked. Use at your own risk. Provided as is, without warranty, and not
> affiliated with Discord.

> Aplikasi ini tidak dirancang untuk membaca, menyimpan, atau mengirim token,
> kata sandi, atau data akun Discord Anda. Aplikasi ini memodifikasi klien
> Discord (injeksi DLL) dan terhubung ke internet untuk pembaruan atau
> unduhan. Modifikasi klien dapat melanggar Ketentuan Layanan Discord, dan
> akun Anda bisa dibatasi atau diblokir. Gunakan atas risiko sendiri.
> Disediakan apa adanya, tanpa jaminan, dan tidak berafiliasi dengan Discord.

## Overlay controls

| Control | What it does |
| --- | --- |
| L / R meters | Move only when real stereo separation is detected. Flat = mono. |
| `LIMIT` | True-peak lookahead limiter (inter-sample safe) |
| `AEC` | Acoustic echo cancellation using the speaker loopback |
| `CBR 384k` / `VBR 64-384k` | Constant or variable bitrate |
| `GAIN` slider + presets | Send volume (-12 to +30 dB) |
| Balance slider | Attenuates the opposite side; `LEFT` / `RIGHT` percent readout. Double click resets to stereo |
| `EQ` | EQ page: click the curve to add a band, click a dot to select it, edit type / gain / Q, apply presets |
| `COMP` | Compressor page: threshold, ratio, attack, release, makeup, presets, GR meter |
| `UPDATE` line | Appears when a newer release exists; installs in place |
| `?` | Built-in help page |
| `−` / `×` | Collapse to a small badge / hide |

## FAQ

**Does it modify Discord?**
No. DPS works in memory only - no Discord file is patched. It does not access
your Discord account either; the only network use is the GitHub update check
(see Network connections).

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
No since v1.5.2. The overlay detects new releases by itself while Discord runs
and the `UPDATE` line appears within seconds. Click it: the new DLL loads into
the running Discord. Rejoin voice afterwards to re-create the encoder.

## Troubleshooting

- **Overlay not visible** - press `Alt+Shift+S`, make sure Discord Phoenix is
  running, then run `DPS.exe` again.
- **No stereo** - check the Windows recording device is 2ch/48 kHz and the
  Input Profile is `Studio` (or `Custom` with all processing off).
- **Discord won't start after using DPS** - close all Discord windows, then run
  `DPS.exe` again. To disable injection completely, create an empty file named
  `disable_hook` in `%LocalAppData%\PhoenixStereo`.
- **Screen share stutters at the start or says `No video encoder available`**
  - see [Screen share fix](#screen-share-fix-broken-intel-av1-encoder). Run
  `DPS.exe` once and accept the repair dialog.

## Notes

- Only Discord's audio path is touched. The UI and other Discord features are left alone.
- Regular Discord (Electron) is not modified - it is only closed and reopened if it was running.

## Documents

- [SECURITY.md](SECURITY.md) - how to report a security problem privately
- [PRIVACY.md](PRIVACY.md) - what is stored locally and which connections are made
- [TERMS.md](TERMS.md) - terms of use

## Links

- Discord: https://discord.gg/CVN2e4H54A
- GitHub: https://github.com/Kamar-Musik-Studio

## License

The documentation in this repository is MIT - see [LICENSE](LICENSE).
The DPS application itself is proprietary: its source code is not published.
See [NOTICE](NOTICE) for details.
