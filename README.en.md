# Opera Portable

Windows portable build of Opera, produced with the [ChromiumPortable](https://github.com/Piracola/ChromiumPortable) builder.

- Package source: official offline installers from [ftp.opera.com](https://ftp.opera.com/pub/opera/desktop/), verified via the published `.sha256sum`
- Targets: `opera_stable` (x64), `opera_arm64` (ARM64)
- Injection targets `opera_elf.dll`, so `opera.exe` keeps its Authenticode signature
- Chrome++ integrated; profile and cache live in `Data` and `Cache` next to the app
- Downloads and notes: <https://piracola.github.io/ChromiumPortable/opera/>

## Build

```powershell
$env:GITHUB_TOKEN = (gh auth token)
$exe = ..\ChromiumPortable\target\release\portable-builder.exe
& $exe --config browser.json --workdir . build-targets opera_stable,opera_arm64
```

See [ChromiumPortable/docs/DEVELOPMENT.md](https://github.com/Piracola/ChromiumPortable/blob/main/docs/DEVELOPMENT.md) for the builder itself.
Opera is copyright Opera Norway AS. This repository only holds build configuration and scripts, MIT licensed.
