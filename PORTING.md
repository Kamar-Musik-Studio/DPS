# Porting DPS to macOS and Linux - research notes

Status: **research only**. There are no macOS or Linux builds yet, and none can be
built or tested from the Windows machine this project is developed on.

## Where DPS stands

DPS is Windows-only by construction. It injects a DLL into Discord and patches
`discord_media_core.dll` (x64 inline hooks, Win64 ABI), then draws a GDI overlay.

| Crate | Platform dependency |
| --- | --- |
| `shared` | Portable Rust. INI config, Opus constants, PE `.text` parsing and a x64 prologue scanner. The PE scanner only makes sense on Windows, but the DSP/config half is portable. |
| `hook/src/fx.rs` | Portable Rust: biquad EQ and compressor. |
| `hook/src/lib.rs` | Windows-only: detours into `discord_media_core.dll`, Win64 function pointers, `VirtualProtect` trampolines. |
| `hook/src/aec.rs` | Windows-only: WASAPI loopback reference. |
| `hook/src/ui.rs` | Windows-only: GDI overlay window. |
| `hook/src/update.rs` | Windows-only: WinHTTP and `LoadLibraryW` hot swap. |
| `cli` | Windows-only: `CreateRemoteThread` + `LoadLibraryW` injection. |
| `dps-launch`, `dsp-app`, `installer` | Windows GUI apps with `.rc` resources and PE metadata. |

## Target platforms

### Linux
- Discord runs as an Electron app (`.deb` / tar.gz), usually with PulseAudio or
  PipeWire through Chromium's audio service.
- The app bundle (`app.asar`) is not code-signed, so patching the client JS is
  realistic - that is how BetterDiscord/Vencord style mods work there.
- A native hook is also possible (ELF, `LD_PRELOAD`, or ptrace injection), but
  the Opus encoder lives in a Chromium media library, not in a Windows-style
  `discord_media_core.dll`.
- Unknown: whether Discord on Linux even downmixes the mic to mono. Chromium can
  request stereo capture, so the bug may look different or not exist.

### macOS
- Discord is a signed, hardened-runtime Electron app (universal Mach-O).
- Injecting a dylib requires bypassing library validation; the usual route is
  re-signing the app ad hoc, which is what asar-based mods do there.
- The audio path is the same Chromium/WebRTC stack as Linux.
- Unknown: the same mono question as Linux.

## Strategy options

A. **Native hook port** (closest to today's design): Mach-O/ELF scanning, per-OS
   ABI, per-OS injection. Most work, most fragile, needs deep testing.
B. **asar/JS patch** (lowest effort): patch the client bundle to request stereo
   capture and skip the mono downmix. No native code injection, but tied to
   Discord's JS internals and breaks on updates.
C. **Virtual device + DSP** (fully decoupled): expose a virtual microphone whose
   signal is processed by our portable DSP, and let Discord record from it. Needs
   a CoreAudio HAL plugin on macOS and a PulseAudio/PipeWire module on Linux.
   No Discord internals are touched; the DSP stays shared.

A sensible order is to validate the problem first (Phase 0), then try B on Linux
(no signing), then decide between A and C for macOS.

## Phased plan

- **Phase 0 - validate (blocked)**: needs a Mac and/or Linux machine. Confirm the
  mono problem, inspect Discord's asar and audio modules, list the Opus encoder
  and capture config paths.
- **Phase 1 - portable core**: extract `fx.rs` + the config half of `shared` into a
  platform-neutral `dps-dsp` crate with tests. Can start now on Windows.
- **Phase 2 - Linux prototype**: asar patch or `LD_PRELOAD` hook, whichever Phase 0
  shows to be viable.
- **Phase 3 - macOS**: decide between asar patch (re-sign) and a HAL virtual device.
- **Phase 4 - UI**: the GDI overlay has no direct equivalent. Options: reuse the
  INI + a small CLI, or a cross-platform UI (eg. egui/wgpu) later. The audio chain
  does not depend on the overlay.

## Naming

Once real builds exist, release assets can be named `DPS-Win-x.y.z.exe`,
`DPS-Linux-x.y.z` and `DPS-Mac-x.y.z`. The Windows updater downloads the asset
literally named `DPS.exe`, so that name must stay on Windows releases.

## What is needed to continue

- A macOS machine (or VM with GPU passthrough is not needed; audio is enough) and
  a Linux machine or VM with a working Discord install.
- A decision on how much fidelity is required: native hook vs JS patch vs
  virtual device.
