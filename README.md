# Opera 便携版

Opera 的 Windows 便携版构建，基于 [ChromiumPortable](https://github.com/Piracola/ChromiumPortable) 构建核心。

- 安装包来源：[ftp.opera.com](https://ftp.opera.com/pub/opera/desktop/) 的官方离线安装包，附 `.sha256sum` 校验
- 目标：`opera_stable`（x64）、`opera_arm64`（ARM64）
- 注入目标是 `opera_elf.dll`，`opera.exe` 的数字签名不受影响
- 集成 Chrome++，用户数据保存在解压根目录的 `Data`、`Cache`
- 下载与说明：<https://piracola.github.io/ChromiumPortable/opera/>

## 构建

```powershell
$env:GITHUB_TOKEN = (gh auth token)
$exe = ..\ChromiumPortable\target\release\portable-builder.exe
& $exe --config browser.json --workdir . build-targets opera_stable,opera_arm64
```

构建核心的使用方法见 [ChromiumPortable/docs/DEVELOPMENT.md](https://github.com/Piracola/ChromiumPortable/blob/main/docs/DEVELOPMENT.md)。
Opera 版权归 Opera Norway AS 所有，本仓库只包含构建配置与脚本，遵循 MIT 许可证。
