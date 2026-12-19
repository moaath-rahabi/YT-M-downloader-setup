# Changelog

All notable changes to this installer distribution are documented in this file.

The format is based on Keep a Changelog style and adapted for installer releases.

> Current publication status: `v1.1.0` (2026-12-19) is the latest stable release, published via GitHub Releases.

## [v1.1.0] - 2026-12-19

### Release Status
- Latest stable release (GitHub Releases)

### Installer Asset
- `Ultimate-YT-Downloader-Setup-1.1.0-win-x64.exe` (`138.80 MB`, SHA-256: `5cc9d1dbd17d5f3d0ed63f4289876aa6e110f3c6c1b59d6825a83077a557a50d`)
- `Ultimate-YT-Downloader-Setup-1.1.0-win-x64.exe.sha256`

### Added
- **Offline all-in-one NSIS installer (LZMA solid compression)** for Windows 10/11 64-bit (`x64`) bundling:
  - Self-contained `.NET 10.0.15` Desktop Runtime
  - `yt-dlp` (`2026.11.23`)
  - `FFmpeg 8.1.4` & `ffprobe`
  - `Deno v2.9.8` JS runtime for YouTube support
  - Third-party license notices (`licenses\`)
- **In-app `Update yt-dlp` action** storing updates cleanly under `%AppData%\YT-M Downloader\updates\`.
- **Live download progress bar** with activity indicator and **Cancel** support.
- Full Windows Start Menu shortcut and clean per-user uninstaller.

### Changed
- **No administrator privileges required**: installs per-user under `%LocalAppData%\Programs\Ultimate YT Downloader`.
- Default output directory now uses the user's Windows **Downloads** folder.
- User data (`tools\`, `config\settings.bat`, `logs\`, `updates\`) consolidated under `%AppData%\YT-M Downloader\`.
- Last selected download type (`DEFAULT_TYPE`) persists across launches.
- Distribution moved to official **GitHub Releases** (supporting >100 MB assets, live API sync, download counts, and SHA-256 digests).

### Fixed
- Eliminated the need for separate runtime or tool downloads on first run.

### Known Issues
- Installer is not signed with a commercial Authenticode certificate, so Windows SmartScreen displays a standard publisher notice (*More info → Run anyway*).

## [v1.0.0] - 2026-03-24

### Release Status
- Legacy release (superseded by `v1.1.0`)

### Installers
- `setup.exe`
- `UYT Downloader.msi`

### Added
- Initial public Windows installer distribution for Ultimate YT Downloader (GUI).
- GUI workflow for URL input, media type selection (`single`, `playlist`, `audio`), and profile selection (`compatible`, `best`).
- Built-in **Run Setup** action to initialize required runtime tools.
- Saved defaults support for repeat usage.
- Optional subtitle download toggle.
- Dark mode option.
- Output panel controls (`Copy Output`, `Clear Output`) and runtime status display.

### Changed
- N/A

### Fixed
- N/A

### Known Issues
- Superseded by `v1.1.0` offline all-in-one installer.
