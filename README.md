# AI Usage Widget · releases

Official Windows and Linux release artifacts and update metadata for [AI Usage Widget](https://github.com/NicaRaduOctavian/ai-usage-widget).

AI Usage Widget is a small, always-on-top desktop companion that shows your local Claude Code and Codex CLI usage windows in one place. This repository exists only to distribute signed builds; it is not the application source repository.

## Download

Download the latest installer from [Releases](https://github.com/NicaRaduOctavian/ai-usage-widget-releases/releases/latest).

Each release includes:

- a Windows x64 installer (`.exe`)
- a Linux x64 AppImage (`.AppImage`)
- the updater manifest used by installed copies
- release notes describing the changes in that version

If you already have the widget installed, use **Check for updates** from the tray menu. Updates are downloaded from this repository and require your confirmation before installation.

## Trust & privacy

- Builds are produced by the release workflow for the companion project and signed for updater verification.
- The widget reads usage data from the local Claude Code and Codex CLI files it documents; this repository does not receive account credentials or usage data.
- Only download installers from the GitHub Releases page linked above. If an asset looks unexpected, please open an issue before running it.

## Version history

See the [release notes](https://github.com/NicaRaduOctavian/ai-usage-widget-releases/releases) for the full changelog and available versions.

## Support

For usage questions or reproducible bugs, open an issue in the [main project](https://github.com/NicaRaduOctavian/ai-usage-widget/issues) and include the widget version from the tray menu. Please do not post API tokens, credential files, or private usage logs.

## License

This repository contains distribution artifacts and updater metadata. See the main project for application source and licensing information.
