# Ultimate YT Downloader (GUI) — Windows x64 Installer

Official Windows installer distribution for **Ultimate YT Downloader**.

This repository is for **app delivery and GitHub Releases only** (installer files, checksums, release notes, and preview assets). Source code is maintained in a private development repository.

> **Interactive Download Page (EN / AR):** [moaath-rahabi.github.io/rahabi-downloader.html#windows](https://moaath-rahabi.github.io/rahabi-downloader.html#windows)

## Download Latest Release (`v1.1.0` — 2026-12-19)

**Offline All-in-One Windows x64 Installer** — includes `.NET 10.0.15` Desktop Runtime, `yt-dlp`, `FFmpeg`, `ffprobe`, and `Deno` out of the box.

| Asset | Download | Size |
|-------|----------|------|
| `Ultimate-YT-Downloader-Setup-1.1.0-win-x64.exe` (Recommended) | [⬇ Download v1.1.0 Installer](https://github.com/moaath-rahabi/YT-M-downloader-setup/releases/download/v1.1.0/Ultimate-YT-Downloader-Setup-1.1.0-win-x64.exe) | `138.80 MB` |
| `Ultimate-YT-Downloader-Setup-1.1.0-win-x64.exe.sha256` | [⬇ Download SHA-256](https://github.com/moaath-rahabi/YT-M-downloader-setup/releases/download/v1.1.0/Ultimate-YT-Downloader-Setup-1.1.0-win-x64.exe.sha256) | `114 B` |

- **Official SHA-256:** `5cc9d1dbd17d5f3d0ed63f4289876aa6e110f3c6c1b59d6825a83077a557a50d`
- **All Releases:** [github.com/moaath-rahabi/YT-M-downloader-setup/releases](https://github.com/moaath-rahabi/YT-M-downloader-setup/releases)

## What's Bundled in `v1.1.0`

- **Self-contained `.NET 10.0.15` Desktop Runtime** — no separate runtime download required
- **`yt-dlp` (`2026.11.23`)** — updatable directly from inside the app
- **`FFmpeg 8.1.4` & `ffprobe`** — high-quality audio/video muxing and MP3 extraction
- **`Deno v2.9.8`** — bundled JavaScript runtime for YouTube extraction
- **Third-party licenses** included in the installed `licenses\` folder

## System Requirements

- **Windows 10 or Windows 11 (64-bit / x64)**
- **No administrator privileges required** — installs per-user under `%LocalAppData%\Programs\Ultimate YT Downloader`
- Internet connection for downloading media and updating `yt-dlp`
- Local write permission for your chosen download folder (defaults to your Windows **Downloads** folder)

## Main Capabilities

- Download modes: `single`, `playlist`, and `audio` (MP3)
- Quality presets: `compatible` and `best`
- Optional subtitle download/embedding
- Built-in **Update yt-dlp** button (stores updates under `%AppData%\YT-M Downloader\updates\`)
- Live download progress bar with **Cancel** support
- Reusable saved defaults & persistent last selected mode (`%AppData%\YT-M Downloader\config\settings.bat`)
- Optional **Dark Mode** toggle
- Output console panel with `cmd` / `file` log modes, **Copy Output**, and **Clear Output**
- Full Start Menu shortcut and clean Windows uninstaller

## Installation & First Run

1. Download [`Ultimate-YT-Downloader-Setup-1.1.0-win-x64.exe`](https://github.com/moaath-rahabi/YT-M-downloader-setup/releases/download/v1.1.0/Ultimate-YT-Downloader-Setup-1.1.0-win-x64.exe).
2. *(Optional)* Verify the SHA-256 hash in PowerShell (see below).
3. Double-click the installer — no admin prompt is needed.
   - If **Windows SmartScreen** appears (because the installer is unsigned), click **More info** → **Run anyway**.
4. Open **Ultimate YT Downloader** from the Start Menu.
5. Paste a media URL, pick `single`, `playlist`, or `audio`, and click **Start Download** — everything is already bundled and ready to use.
6. Whenever sites change, click **Update yt-dlp** inside the app to pull the latest extractor without reinstalling.

## Security and SHA-256 Verification

Verify your downloaded installer locally in PowerShell:

```powershell
Get-FileHash ".\Ultimate-YT-Downloader-Setup-1.1.0-win-x64.exe" -Algorithm SHA256
```

Expected hash for `v1.1.0`:

```text
5cc9d1dbd17d5f3d0ed63f4289876aa6e110f3c6c1b59d6825a83077a557a50d
```

- Download installers only from official releases on [moaath-rahabi/YT-M-downloader-setup](https://github.com/moaath-rahabi/YT-M-downloader-setup/releases).
- Because this independent tool is not signed with a commercial code-signing certificate, Windows SmartScreen displays a standard publisher notice on first run.

## Troubleshooting

- **Installer blocked by SmartScreen**: Click **More info** → **Run anyway** only if you downloaded it from the official release above and verified the SHA-256 hash.
- **Downloads fail on a site that changed recently**: Click **Update yt-dlp** inside the app and retry.
- **Permission errors**: Change the Download Path to a user-writable folder such as `%UserProfile%\Downloads` or `D:\Downloads`.
- **No visible logs**: Switch Log Mode (`cmd` / `file`) and use **Copy Output** for diagnostics.

## Previous Releases

### `v1.0.0` — 2026-03-24 *(Superseded by `v1.1.0`)*

Legacy installers kept in repository history for reference:

| Installer | Download |
|-----------|----------|
| `setup.exe` | [⬇ Download v1.0.0 setup.exe](https://github.com/moaath-rahabi/YT-M-downloader-setup/raw/main/releases/v1.0.0/setup.exe) |
| `UYT Downloader.msi` | [⬇ Download v1.0.0 MSI](https://github.com/moaath-rahabi/YT-M-downloader-setup/raw/main/releases/v1.0.0/UYT%20Downloader.msi) |

## Documentation

- `CHANGELOG.md` — Full version history
- `releases/README.md` — Published releases index
- `releases/v1.1.0/README.md` — Latest `v1.1.0` release notes
- `releases/v1.0.0/README.md` — Legacy `v1.0.0` release notes
