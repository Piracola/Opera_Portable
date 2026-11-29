<div align="center">

# Opera Portable

Portable Opera with Chrome++ integrated, built automatically by GitHub Actions for both Windows x64 and ARM64.

[![Latest release][badge-release]][link-release]
[![Total downloads][badge-downloads]][link-release]
[![Build status][badge-build]][link-actions]
[![License][badge-license]][link-license]

**Language / 语言:** [简体中文](README.md) · **English**

**[⬇ Download the latest release][link-release]** · **[📖 Usage guide & FAQ][link-site]**

</div>

## About

[ChromiumPortable](https://github.com/Piracola/ChromiumPortable)'s `watch-upstream` workflow reads Opera's official offline installer index, [ftp.opera.com/pub/opera/desktop](https://ftp.opera.com/pub/opera/desktop/), every day, takes the highest version listed, downloads `Opera_<version>_Setup_x64.exe` / `_Setup_arm64.exe` and checks it against Opera's `.sha256sum`; a mismatch aborts the build immediately. GitHub Actions then integrates Chrome++ and repackages the result as a portable build.

The injection target is `opera_elf.dll`, so `opera.exe` keeps its upstream signature untouched. Every upstream version gets its own GitHub Release, so upgrading never overwrites the download links of older versions.

The build system is provided by [ChromiumPortable](https://github.com/Piracola/ChromiumPortable); this repository only holds the build configuration. For a local build, see the core repository's [development docs](https://github.com/Piracola/ChromiumPortable/blob/main/docs/DEVELOPMENT.md).

## Quick start

1. Download an archive from [Releases](https://github.com/Piracola/Opera_Portable/releases/latest) — `Opera_Portable_x64_...7z` is the x64 build, `Opera_Portable_arm64_...7z` is ARM64 — and extract it anywhere.
2. Run `开始.bat` to create the `Opera.lnk` shortcut inside the extraction folder, then launch from that shortcut.

<details>
<summary>Archives and architectures</summary>

| Architecture | Archive |
| --- | --- |
| Windows x64 | `Opera_Portable_x64_<version>_<date>.7z` |
| Windows ARM64 (Windows 11 on Arm) | `Opera_Portable_arm64_<version>_<date>.7z` |

The ARM64 archive pairs Opera's official ARM64 installer with a matching-architecture Chrome++ component. The engine rewrites the ARM64 PE on an x64 machine using the x64 `setdll`, and the verify stage checks the import table plus `Machine = 0xAA64` on both `opera.exe` and `version.dll`; an actual launch test has to happen on ARM64 Windows.

</details>

## Updating

1. Close the browser.
2. Delete the `Opera` folder, or rename it to `Opera old` if you want a rollback option.
3. Extract the `Opera` folder from the new archive and leave `Data` and `Cache` alone.

## Features

Everything below is included and enabled by default unless noted; adjust or switch it off in `chrome++.ini`:

- Profile data and cache live in the `Data` and `Cache` folders next to `Opera` (at the extraction root)
- Double-click a tab to close it; the last tab stays open
- Scroll the mouse wheel over the tab strip to switch tabs
- Open whatever sits in the address bar, or a bookmark, in a new foreground tab
- View saved passwords without going through the Windows sign-in prompt
- Optional extras: close tabs with the right mouse button, boss key, translate shortcut, key remapping, start/exit hooks and more (off by default; see `chrome++.ini`)
- More enhancements are documented in `chrome++.ini`

<details>
<summary>Changing the data directory</summary>

The location is set by the `data_dir` and `cache_dir` lines in `Opera\chrome++.ini`. Defaults are `%app%\..\Data` and `%app%\..\Cache`, where `%app%` is the folder holding `opera.exe`, so data lands next to `Opera`. Absolute paths are accepted and directories are created as needed. Note that the file is **UTF-16 encoded** (pick "Unicode" when saving from Notepad).

Because the defaults are relative to the program folder, moving the whole tree needs no edits. Switch to an absolute path if you want data stored outside the program folder.

</details>

## Uninstalling

Delete the extraction root. The portable build writes nothing to the registry.

## Related projects

- [ChromiumPortable](https://github.com/Piracola/ChromiumPortable): shared build core — the Chrome++ component ships with the engine bundle from its `setdll/` folder, and the daily upstream check runs there too
- [Chrome-Portable](https://github.com/Piracola/Chrome-Portable): the Google Chrome portable build
- [Edge_Portable](https://github.com/Piracola/Edge_Portable): the Microsoft Edge portable build
- [Helium_Portable](https://github.com/Piracola/Helium_Portable): the Helium portable build
- [Brave_Portable](https://github.com/Piracola/Brave_Portable): the Brave portable build
- [Vivaldi_Portable](https://github.com/Piracola/Vivaldi_Portable): the Vivaldi portable build
- [Thorium_Portable](https://github.com/Piracola/Thorium_Portable): the Thorium portable build
- [CSE360_Portable](https://github.com/Piracola/CSE360_Portable): the 360 Extreme Explorer X portable build
- [Download site](https://piracola.github.io/ChromiumPortable/en/): download entry point and documentation for every portable build

<details>
<summary>Credits</summary>

| Project | Role |
| --- | --- |
| [Bush2021/chrome\_plus](https://github.com/Bush2021/chrome_plus) | Core portability components (Chrome++ / version.dll / setdll) |
| [ftp.opera.com/pub/opera/desktop](https://ftp.opera.com/pub/opera/desktop/) | Official Opera offline installers and `.sha256sum` files |

</details>

## License

Source in this repository is MIT licensed.

- Opera is copyright Opera Norway AS

---

<div align="center">

<sub>Built and maintained by</sub>

**Piracola**

</div>

<!-- Badge labels: percent-encode spaces, otherwise shields.io cannot parse the URL. -->
[badge-release]: https://img.shields.io/github/v/release/Piracola/Opera_Portable?display_name=tag&style=flat-square&color=ff1b2d&label=latest%20release
[badge-downloads]: https://img.shields.io/github/downloads/Piracola/Opera_Portable/total?style=flat-square&color=2ea043&label=total%20downloads
[badge-build]: https://img.shields.io/github/actions/workflow/status/Piracola/Opera_Portable/build.yml?branch=main&style=flat-square&label=build%20status
[badge-license]: https://img.shields.io/github/license/Piracola/Opera_Portable?style=flat-square&color=6e7681&label=license

[link-release]: https://github.com/Piracola/Opera_Portable/releases/latest
[link-site]: https://piracola.github.io/ChromiumPortable/en/opera/
[link-actions]: https://github.com/Piracola/Opera_Portable/actions/workflows/build.yml
[link-license]: https://github.com/Piracola/Opera_Portable/blob/main/LICENSE
