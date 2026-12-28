# 双人硬行 · 发布仓库

本仓库只存放「双人硬行」的构建产物与更新清单，**不含源码**（源码在私有仓 [`yang-jk/ShuangrenYingxing`](https://github.com/yang-jk/ShuangrenYingxing)）。

- `update.json` — 应用内更新清单（版本号、更新说明、下载地址、SHA-256、大小）
- `ShuangrenYingxing-<版本>.apk` — 最新一版正式安装包（每次发版只保留最新一版）

App 内「设置 → 关于 → 检查更新」会读取这里的 `update.json`，从多个镜像地址下载 APK 并校验后安装。

下载地址（任一可用即可）：

- `https://gh-proxy.com/https://raw.githubusercontent.com/yang-jk/shuangren-yingxing-release/main/ShuangrenYingxing-<版本>.apk`
- `https://cdn.jsdelivr.net/gh/yang-jk/shuangren-yingxing-release@main/ShuangrenYingxing-<版本>.apk`
- `https://raw.githubusercontent.com/yang-jk/shuangren-yingxing-release/main/ShuangrenYingxing-<版本>.apk`
