# Changelog

## v1.11.7 - 2026-12-29

### Fixed
- AEC never started: the render-loopback mix format (`WAVE_FORMAT_EXTENSIBLE`, 32-bit float - the standard WASAPI shared-mode format) was parsed through a 20-byte copy of `WAVEFORMATEX`, so the SubFormat GUID at offset 24 was garbage. Every attempt was rejected with `AEC: unsupported loopback format tag=65534 bits=32 ch=2`. The parser now reads from the full `GetMixFormat` buffer.
- The AEC reference now follows the output device Discord actually plays voice on (read from `device_prefs.json`), falling back to the Windows default output.
- Delay estimation rewritten: energy envelopes correlate ~1.0 for steady content, so the estimator now uses normalized cross-correlation of the downsampled (1.5 kHz) mic and reference waveforms over a 341 ms window, searching 0-400 ms, locking after ~0.75 s and re-checking every 0.2 s, with hysteresis, a two-win debounce and a one-sample downward bias so the filter only needs non-negative lags.
- Filter weights are only reset when the delay moves more than 10 ms.

### Added
- AEC tests: reference-ring alignment, echo cancellation at 25/30/45/90/95/150 ms delays, double-talk, `WAVE_FORMAT_EXTENSIBLE` parsing, Discord output-device parsing, plus two ignored live tests (real loopback capture, COM `GetDevice`).

## v1.11.6 - 2026-12-29

### Fixed
- AEC (acoustic echo cancellation) did not cancel the other side's voice from the microphone:
  - The speaker-loopback ring buffer returned the oldest sample (2 s old) for delay 0 instead of the newest, so the automatic speaker -> microphone delay estimation correlated against stale audio.
  - Every microphone sample in a frame used the same fixed reference sample, holding the reference constant for the whole 10-20 ms frame and preventing the NLMS filter from modelling the echo.
  - The delay estimator could underflow (`env_pos + ENV_SLOTS - 1 - k - lag`) when `lag` was larger than the remaining envelope history, panicking in debug builds and reading wrong slots in release builds.
  - During double talk (local voice detected) the raw microphone was passed through unchanged, so other people's voices leaked back into the microphone. The echo estimate is now always subtracted; only the filter adaptation is frozen during double talk.
- Delay estimation now normalizes each lag separately, searches up to 400 ms (covers Bluetooth headsets) and uses a 96-block envelope ring so the correlation window never wraps.

### Added
- AEC unit tests with synthetic echo: reference ring alignment, echo cancellation at 30/40/90/150 ms delays, and double-talk behaviour.

## v1.11.5 - 2026-12-29

### Added
- One-click screen-share encoder repair. Some Intel iGPU drivers register an "AV1 encoder" Media Foundation transform on hardware that can only decode AV1 (UHD 770/730, 11th-gen Iris Xe, ...). Discord Phoenix enumerates it, offers AV1 for Go Live, fails to encode, and stutters through a failed negotiation at every stream start - sometimes stopping the share with "No video encoder available". `DPS.exe` now detects that broken registration while Discord is closed and offers the repair:
  - Windows asks for administrator approval only after you accept.
  - Every removed key is exported first to `%LOCALAPPDATA%\PhoenixStereo\av1-fix-backup\<timestamp>\key-N.reg`, with a `restore-encoder-fix.bat` next to it.
  - Only decode-only Intel iGPU families are repaired. Intel Arc / Meteor Lake (real AV1 encode) and unknown Intel models are never touched.
- New watcher flags: `--detect-encoder-issue` (exit 0 clean, 2 fixable, 3 skipped) and `--fix-screen-share`.

### Fixed
- The last remaining Indonesian strings in the overlay (`LEFT` / `RIGHT` balance readout, update line, help page, mono toast) and in the control panel are now English.
- The encoder repair verifies backups by the written file and deletions by querying the registry, so its log is correct on non-English Windows too.

## v1.11.4 - 2026-12-27

### Added
- Screen-share encoder cache maintenance. The watcher now keeps Discord Phoenix's hardware-encoder cache (`hw-caps-v1.json` in each Discord channel's data folder) free of AV1 entries added through the Windows Media Foundation path (`wmf-dx11`). On systems where that path enumerates an AV1 encoder that fails to initialize (for example the Intel iGPU AV1 MFT), Discord would otherwise offer AV1 for screen share, fail to encode, and renegotiate — freezing the stream for the first seconds of every share. Working AV1 encoders of other backends (for example NVIDIA RTX 40-series) and AV1 decoding are left untouched. The maintenance runs when the watcher starts and then every 10 seconds; cleaned files are marked read-only so Discord's background re-probe cannot write the broken entries back. Set `fix_video_encoder=0` in `phoenix_stereo.ini` to disable it.

### Changed
- All remaining user-facing strings (overlay toasts, launcher, installer, watcher messages) are now in English, matching the CHANGELOG and release notes.

## v1.11.3 - 2026-12-24

### Added
- Diagnostic startup logging in the watcher (`watcher_startup.log` next to `phoenix-stereo.exe`). Records every invocation, each early-exit reason, entry into the main loop, and a heartbeat every 60 seconds. This is the first step to finding why the watcher does not auto-start after a reboot.

### Changed
- No functional changes to audio or overlay. v1.11.3 exists to gather data on the watcher auto-start issue.

## v1.11.2 - 2026-12-22

### Changed
- The current settings are flushed to the INI right before a hot swap, so nothing configured is lost during an update.
- Release notes and Discord announcements are written in English from now on (the CHANGELOG already was).

## v1.11.1 - 2026-12-22

### Fixed
- The `EQUALIZER` and `COMPRESSOR` switches could not be turned off: their click handlers were removed by mistake during the reverb cleanup. Added a regression test that toggles both switches on and off.

## v1.11.0 - 2026-12-22

### Removed
- The reverb feature (added in v1.10.0) is gone: its DSP, the `REVERB` overlay page and the `reverb` INI key. The FX chain is EQ and compressor only again, and the navigation is back to two buttons.

## v1.10.2 - 2026-12-22

### Fixed
- The install folder resolution now skips any number of nested `staged` folders, not only one, so installs that already nested two levels deep return to the main folder again. Added a unit test for the nested case.

## v1.10.1 - 2026-12-22

### Fixed
- After a hot swap, the newly loaded DLL resolved its working folder from the `staged` subfolder, so the overlay read and wrote a different INI and log (and later updates nested into `staged\staged`). It now always uses the main install folder.

## v1.10.0 - 2026-12-22

### Added
- Reverb in the FX chain with a new `REVERB` overlay page (navigation is now EQ / COMP / REVERB): mix, decay, pre-delay, size, damping, bass multiplier, diffusion and modulation depth. High cut, low cut, mod rate and width are stored in the `reverb` INI key.
- Reverb presets are not included yet; all parameters are saved with the rest of the config.

## v1.9.3 - 2026-12-22

### Changed
- The launcher and the control panel no longer request administrator rights (`asInvoker`): they only touch `%LOCALAPPDATA%` and the user's own Discord processes, so there is no UAC prompt.
- The in-app updater starts the launcher without elevation.
- The README now states that the MIT license covers the documentation; the application itself is proprietary.

## v1.9.2 - 2026-12-19

### Fixed
- Toggling the EQUALIZER or COMPRESSOR switch (and stepping compressor parameters) changed the config without repainting the overlay, so the switch only appeared to turn on after some other event, like hovering a button. Every committed config change now repaints, and opening or closing a preset dropdown does too.

## v1.9.1 - 2026-12-19

### Changed
- The EQ and compressor preset picker is now a dropdown (`PILIH`) instead of `−` / `+` buttons: the list opens upwards over the page, the wheel scrolls it when it is longer than nine entries, and clicking an entry applies it. Clicking anywhere else closes it.

## v1.9.0 - 2026-12-19

### Added
- More built-in presets: the EQ now has 10 (added ASMR, Gaming, Rock, Lo-Fi, Telepon) and the compressor 8 (added Podcast, ASMR, Stream, Limit).
- Mouse wheel over the EQ page nudges the Q of the selected band, so it no longer has to be clicked button by button.

## v1.8.0 - 2026-12-19

### Added
- EQ and compressor presets can now be saved: `SAVE` stores the current settings as `Custom N` in `presets.txt` next to the INI, and the `−` / `+` buttons cycle through built-in and saved presets.
- `DEL` removes the selected saved preset. It is greyed out for built-in presets (they live in code and can never be deleted) and a saved one needs a second click within 3 seconds to confirm.

## v1.7.7 - 2026-12-19

### Changed
- Hot-swap staging copies and `.old` backups now live in `%LOCALAPPDATA%\PhoenixStereo\staged`, so the main folder always shows only the canonical `phoenix_stereo_hook.dll`. The staging folder is cleaned at the next start.

## v1.7.6 - 2026-12-19

### Changed
- The in-app update check now runs every 10 seconds (was 30), and the sleep step was fixed so a short interval can never turn into a busy loop.

## v1.7.5 - 2026-12-19

### Changed
- The startup cleanup now removes every versioned hook copy and `.old` backup, not only older ones: `phoenix_stereo_hook.dll` is the only hook file kept. Copies still in use by a running process are skipped until the next start.

## v1.7.4 - 2026-12-19

### Changed
- At startup the hook deletes the hook copies and `.old` backups left behind by earlier hot swaps, keeping only the current version's file. Files still mapped by a running Discord process are skipped until the next start.

## v1.7.3 - 2026-12-19

### Changed
- The executables now carry "Kamar Musik Studio Production" as their `CompanyName` metadata. This shows in the file properties; the SmartScreen "Unknown publisher" line needs a code-signing certificate.

## v1.7.2 - 2026-12-19

### Changed
- Releases now publish only `DPS.exe`. The hook DLL is embedded in the launcher and the in-app updater extracts it from the downloaded `DPS.exe` before hot-swapping, so the update flow is unchanged. If extraction fails, the launcher runs as before.

## v1.7.1 - 2026-12-19

### Fixed
- The input monitor turned the signal into mono when moved: the selected channel was copied to both ears. It is now a real stereo balance slider - moving left attenuates the right channel (full left mutes it) and vice versa - with a percentage readout (`KIRI` / `KANAN`) and a dead zone around the centre.

## v1.7.0 - 2026-12-19

### Added
- Input monitor slider in the overlay (L · stereo · R): hear only the left or only the right microphone channel on both ears to test the stereo signal. Double-click resets it to stereo. Saved as `input_channel` in the INI.

## v1.6.2 - 2026-12-19

### Changed
- The in-app update check now polls the releases Atom feed every 30 seconds instead of the REST API every 15 minutes, so a new release shows up within seconds without hitting GitHub's anonymous API rate limit.

## v1.6.1 - 2026-12-19

### Fixed
- High-shelf EQ bands were unstable (wrong sign in one RBJ coefficient), which could explode into NaN/Inf and mute the microphone permanently once the EQ was enabled and a band changed.
- The EQ now clears a channel's filter state if it ever becomes non-finite, so a blown filter can no longer poison the whole stream.

## v1.6.0 - 2026-12-19

### Added
- EQ editor: select a band on the curve, change its type (peak / low shelf / high shelf / low pass / high pass), gain and Q, double-click a dot to delete it, and apply presets (Flat, Vokal, Bass, Podcast, Musik).
- Compressor presets (Vokal, Musik, Agresif, Ringan) and a live gain-reduction meter.
- AEC: supports float, 16-bit, packed 24-bit and 32-bit integer loopback formats (including `WAVE_FORMAT_EXTENSIBLE`), resamples non-48 kHz devices, and reconnects automatically when the default playback device changes.

### Notes
- AEC still follows the default playback device; there is no per-device picker yet.

## v1.5.5 - 2026-12-19

### Added
- The update check now repeats every 15 minutes while Discord runs, so a new release appears in the overlay without restarting Discord; the UPDATE line and download progress repaint on their own.
- When the overlay is collapsed, a newly detected update shows as a toast on the pill.

## v1.5.4 - 2026-12-19

### Changed
- Redesigned the overlay help page: one card per control with an ON/OFF pill, a state-coloured accent bar and a page title.

## v1.5.3 - 2026-12-19

### Changed
- Removed the status text chip ("TRUE STEREO" / "STANDBY") from the overlay header on request; the status colour still shows as the thin line on top of the header.

## v1.5.2 - 2026-12-19

### Added
- UPDATE hot-swaps DPS inside the running Discord: the new DLL loads in-process, with no Discord restart and no admin prompt; you only rejoin voice. Releases now also ship `phoenix_stereo_hook.dll` for this. Without that asset the old full-installer path is used.
- The help page shows the current switch states.

### Changed
- The LIMIT switch is now the true-peak limiter; the hidden `true_peak` setting is gone.
- Overlay meters refresh every 16 ms with a shorter release, so they follow the voice with less delay, and the status chip returns to STANDBY by itself when you stop talking.

### Performance
- The APM detour no longer takes a lock on the audio thread.
- AEC filter math is vectorised (contiguous history, 8-way accumulators).
- EQ and compressor skip work when disabled; the compressor avoids per-sample log/pow below threshold.
- The overlay reuses its back buffer and only repaints when something visible changes.

## v1.5.1 - 2026-12-18

### Fixed
- The overlay update line did not respond to clicks: its clickable area sat under the EQ / COMP buttons. It now covers the text, so the one-click update works.

### Notes
- Installs on v1.4.0 and v1.5.0 cannot update by clicking, because their overlay has the bug. Run the new `DPS.exe` once manually. After that, the update line works.

## v1.5.0 - 2026-12-18

### Added
- New DPS logo: an ember tile with a speaker disc. It is the `DPS.exe` icon and the mark in the overlay header.

### Changed
- Overlay redesigned in the KM Studio ember theme: warm charcoal surfaces, ember accent, tinted status chip and LED switches.
- Footer is separated from the controls, and the L/R meters use one ember → amber → red ramp.
- Gain value and presets follow the ember accent (red above +15 dB).
- Visual change only: the audio path, hook and config are unchanged.

## v1.4.0 - 2026-12-15

### Added
- EQ page: interactive frequency-response curve with unlimited bands (click to add, drag to move, remove the last band).
- Compressor page with threshold / ratio / attack / release / makeup steppers.
- EQ and COMP buttons show an indicator when the effect is enabled.
- `eq_enabled`, `eq_bands` and `comp_*` config options.

### Changed
- Audio-thread FX flags are lock-free, and EQ/compressor changes apply immediately (no re-toggle needed).

### Removed
- VST2 hosting prototype (EQ and compressor are the useful parts).

## v1.3.3 - 2026-12-15

### Fixed
- One-click update now shows download progress (%) and requests Administrator through UAC before applying, instead of silently stalling.

## v1.3.2 - 2026-12-15

### Added
- One-click update inside the overlay: when a newer release exists, clicking the update line downloads the new `DPS.exe` and runs it. The launcher then closes Discord, replaces the payload and reopens Discord automatically.

## v1.3.1 - 2026-12-15

### Changed
- L/R meters now use mixer-style segments: teal at low level, amber in the middle, red at clip.

## v1.3.0 - 2026-12-15

### Added
- Built-in update checker: the overlay shows the current version, checks the latest DPS release on GitHub and offers an update link (you can always stay on the current version).
- `check_updates` config option (default on).

### Removed
- The unused echo-expander stage (`echo_cancel`); AEC is the only echo feature now.

## v1.2.2 - 2026-12-15

### Removed
- The unused FFT spectrum analyser that was still computed on every audio frame (lower CPU, no audible change).

## v1.2.1 - 2026-12-15

### Removed
- Unused 4x oversampling and soft-saturation stages (dead code, no behaviour change).

## v1.2.0 - 2026-12-15

### Added
- AEC (acoustic echo cancellation) option: adaptive filter with a speaker-loopback reference, automatic delay estimation and double-talk detection.
- True-peak look-ahead limiter (-1 dBTP ceiling) plus a limiter on/off switch.
- 4x oversampling option for non-linear processing.
- Soft saturation option.
- Built-in help page (`?`) explaining every switch.
- APM bypass is now ON by default: raw, full-band audio out of the box.

### Changed
- Overlay redesigned: slim portrait L/R meters, switches (`LIMIT` / `AEC` / `CBR-VBR`), gain slider with presets.
- Colour theme matches the KM Studio icon.
- Every switch starts OFF on a fresh install; your choices are remembered in the INI.

### Fixed
- Stereo guard now handles both 10 ms and 20 ms frames.
- TRUE STEREO verdict uses a level-independent L/R ratio (no longer changes with gain).
- Click-free gain ramping, and no mutex locks on the audio thread.
- Automatic log rotation at 512 KB.

### Compatibility
- Discord Phoenix Stable, PTB and Canary (latest builds).

## v1.1.0 - 2026-12-15

### Added
- Single-file launcher: detects running Discord clients, injects, reopens the same clients (multi client safe).
- Compact overlay with L/R meters, toggles and a gain slider.
- Toast mode for transient status messages.
- Optional APM bypass for fully raw full-band audio.

### Fixed
- Stereo guard improvements.
- Click-free gain ramping.
- Level-independent TRUE STEREO verdict.
- Automatic log rotation at 512 KB.

### Compatibility
- Discord Phoenix Stable, PTB and Canary media engines.
