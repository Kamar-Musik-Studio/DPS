# Privacy Policy

DPS is a local Windows tool. It has no account system, no analytics and no
telemetry.

## Data it reads and writes locally

| What | Where | Why |
| --- | --- | --- |
| Settings | `%LOCALAPPDATA%\PhoenixStereo\phoenix_stereo.ini` | Audio and overlay settings, including `fix_video_encoder` |
| Logs | `%LOCALAPPDATA%\PhoenixStereo\phoenix_stereo.log`, `watcher_startup.log`, `launcher.log`, `encoder-fix-result.txt` | Diagnostics: hook status, update checks, encoder cache maintenance, launcher and repair results |
| Staged hook copies | `%LOCALAPPDATA%\PhoenixStereo\staged\` | Hook DLLs loaded by the in-place update (hot swap) |
| Encoder-fix backups | `%LOCALAPPDATA%\PhoenixStereo\av1-fix-backup\<timestamp>\` | `.reg` exports and `restore-encoder-fix.bat` created only when the optional screen-share repair is used |
| Discord encoder cache | `%LOCALAPPDATA%\Discord*\phoenix\hw-caps-v1.json` | The watcher removes broken `wmf-dx11` AV1 encoder entries and marks the file read-only (`fix_video_encoder=1`, the default) |
| Discord output device setting | `%LOCALAPPDATA%\Discord*\phoenix\device_prefs.json` | Read only: lets AEC find the output device Discord plays voice on |

When the `AEC` switch is on, DPS captures the selected output device's audio (WASAPI
loopback) as a reference signal for echo cancellation. That audio is processed in
memory only and is never stored or sent anywhere.

No other files are read or written by DPS.

## Network connections

DPS connects only to GitHub (`github.com`):

| When | Address | What is sent |
| --- | --- | --- |
| While Discord runs, every 10 s | `https://github.com/Kamar-Musik-Studio/DPS/releases.atom` | A plain HTTPS GET for the release list. No account, device or audio data. |
| When you click `UPDATE` | `https://github.com/Kamar-Musik-Studio/DPS/releases/download/<version>/DPS.exe` | A plain HTTPS GET of the new build |

No audio, Discord messages, account data or files are uploaded anywhere. DPS
never connects to the Discord API.

As with any download from GitHub, GitHub itself sees the IP address of the
connection; see GitHub's own privacy statement for that.

## How to remove your data

1. Close Discord.
2. End `phoenix-stereo.exe` (for example in Task Manager).
3. Remove `DiscordPhoenixStereo` from the Windows startup list.
4. Delete the folder `%LOCALAPPDATA%\PhoenixStereo`.

If the screen-share repair was used, the backups in `av1-fix-backup` are
deleted with that folder. To restore a removed registration first, run the
`restore-encoder-fix.bat` inside the backup folder as administrator.

## Contact

Privacy questions: open an issue at
https://github.com/Kamar-Musik-Studio/DPS/issues or ask in
https://discord.gg/CVN2e4H54A. Security reports: see [SECURITY.md](SECURITY.md).
