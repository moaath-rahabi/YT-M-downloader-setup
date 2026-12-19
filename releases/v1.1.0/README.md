# v1.1.0 Release Notes

- **Version:** `v1.1.0`
- **Publish Date:** `2026-12-19`
- **Status:** Latest stable release (GitHub Releases)
- **Interactive Download Page:** [moaath-rahabi.github.io/rahabi-downloader.html#windows](https://moaath-rahabi.github.io/rahabi-downloader.html#windows)

## Downloads

| Asset | Download | Size |
|-------|----------|------|
| `Ultimate-YT-Downloader-Setup-1.1.0-win-x64.exe` | [⬇ Download Installer](https://github.com/moaath-rahabi/YT-M-downloader-setup/releases/download/v1.1.0/Ultimate-YT-Downloader-Setup-1.1.0-win-x64.exe) | `138.80 MB` (`145,537,222` bytes) |
| `Ultimate-YT-Downloader-Setup-1.1.0-win-x64.exe.sha256` | [⬇ Download SHA-256](https://github.com/moaath-rahabi/YT-M-downloader-setup/releases/download/v1.1.0/Ultimate-YT-Downloader-Setup-1.1.0-win-x64.exe.sha256) | `114 B` |

## SHA-256 Checksum

```text
5cc9d1dbd17d5f3d0ed63f4289876aa6e110f3c6c1b59d6825a83077a557a50d
```

Verify in PowerShell:

```powershell
Get-FileHash ".\Ultimate-YT-Downloader-Setup-1.1.0-win-x64.exe" -Algorithm SHA256
```

## Bundled Components

- `.NET 10.0.15` Desktop Runtime (self-contained `win-x64`)
- `yt-dlp` (`2026.11.23`) — updatable in-app via **Update yt-dlp**
- `FFmpeg 8.1.4` (`ffmpeg.exe` & `ffprobe.exe`)
- `Deno v2.9.8` JS runtime for YouTube support
- Third-party license notices (`licenses\`)

## Highlights

- Offline all-in-one NSIS solid-LZMA installer for Windows 10/11 64-bit (`x64`).
- Per-user installation under `%LocalAppData%\Programs\Ultimate YT Downloader` — **no admin rights required**.
- Live download progress bar with **Cancel** button.
- Defaults to your Windows **Downloads** folder; persists settings, logs, and `yt-dlp` updates under `%AppData%\YT-M Downloader\`.
- Supports `single`, `playlist`, and `audio` (MP3) downloads, `compatible` / `best` quality presets, optional subtitles, and Dark/Light Mode.

## Installation & SmartScreen Note

1. Run `Ultimate-YT-Downloader-Setup-1.1.0-win-x64.exe` (no administrator prompt needed).
2. Because this installer is unsigned, **Windows SmartScreen** may show *"Windows protected your PC"*. Click **More info** → **Run anyway** only after verifying the SHA-256 hash above.
3. Launch **Ultimate YT Downloader** from the Start Menu.
