# Security Policy

## Supported versions

Only the latest published release of DPS (`DPS.exe` from the
[Releases](https://github.com/Kamar-Musik-Studio/DPS/releases) page) gets
security fixes. The DPS application is proprietary and its source code is not
published (see [NOTICE](NOTICE)).

## Reporting a vulnerability

Please report security problems **privately** instead of opening a public issue:

1. Use GitHub's private vulnerability reporting on this repository:
   **Security → Report a vulnerability**
   (https://github.com/Kamar-Musik-Studio/DPS/security/advisories/new), or
2. Contact the author on the Discord server: https://discord.gg/CVN2e4H54A

Please include:

- the DPS version (shown in the overlay footer) and your Windows version,
- what the problem is and what you expected to happen,
- steps to reproduce, and any log lines from
  `%LOCALAPPDATA%\PhoenixStereo\phoenix_stereo.log` or
  `%LOCALAPPDATA%\PhoenixStereo\watcher_startup.log`.

**Do not include** your Discord token, password, cookies, local storage or any
other personal or account data. Redact personal paths and names. See
[PRIVACY.md](PRIVACY.md) for what DPS stores locally.

## What DPS does (and does not do)

- It does not read, store or send your Discord token, password or account data.
- It has no telemetry. The only network connections are the GitHub requests
  listed in the README under "Network connections".
- It injects a hook DLL into Discord Phoenix in memory and only touches the
  audio path. No Discord file is patched.
- The encoder-cache maintenance removes broken `wmf-dx11` AV1 encoder entries
  from Discord's `hw-caps-v1.json` and marks that cache file read-only.
- The optional one-click screen-share repair removes broken Intel AV1 encoder
  Media Foundation registrations. It asks for administrator approval (UAC) only
  after you accept the dialog, and exports every key to a `.reg` backup with a
  restore script first.
- DPS runs without administrator rights (`asInvoker`); the only elevation is
  the optional screen-share repair.

## Known limitations and risks

- Modifying the Discord client may violate Discord's Terms of Service, and
  account sanctions are possible. DPS is use-at-your-own-risk software.
- Unsigned builds may trigger antivirus heuristics. Only run builds from this
  repository's Releases page.
- Discord updates can change the hooked functions; if a DPS update is needed,
  the overlay shows it.

## Out of scope

Issues that require an already compromised or heavily modified machine, social
engineering, or Discord-side account actions are out of scope.
