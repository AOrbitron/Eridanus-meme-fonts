# Eridanus Meme Fonts

[Eridanus](https://github.com/AOrbitron/Eridanus) `giftoolbox/meme` 插件的可选扩展字体资源仓库。

为避免主仓库体积膨胀，原 PR #359 提交的 16 个 meme 专用字体（约 84.5 MiB）独立托管于本仓库，由 Eridanus 按配置按需自动下载。

## 目录结构

- `manifest.json`：字体清单（文件名、相对路径、字节数、SHA-256 校验值）
- `fonts/`：16 个 meme-generator 常用字体文件

## 使用方式

在 Eridanus 的 `run/giftoolbox/meme.config.yaml` 中开启：

```yaml
enable: true
auto_download_fonts: true
```

启动后插件会自动异步下载缺失字体到 `data/pictures/giftoolbox/fonts/` 并校验 SHA-256。
