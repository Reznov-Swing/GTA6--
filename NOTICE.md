# 第三方组件与许可 / Third-Party Notices

本项目由 **Swing** 维护，以 MIT 许可发布。它包含或依赖以下第三方作品：

## 1. 上游源码（必须保留）

**c4k3ss/GTA-VI-Spotify-Radio** — MIT License
Copyright (c) 2026 c4k3ss
https://github.com/c4k3ss/GTA-VI-Spotify-Radio

本项目的 `asi/` 源码是它的衍生作品（见 `patches/`），其 MIT 许可与版权声明
原文见 `LICENSE-UPSTREAM-MIT.txt`。分发本项目的任何形式（源码、补丁、编译产物）
都必须保留该许可证与版权声明。

## 2. Rust 依赖（编译时，不随二进制源码分发）

`asi/Cargo.toml` 声明的依赖均为宽松许可（MIT / Apache-2.0）：

- `windows`, `windows-core`, `windows-sys` — MIT OR Apache-2.0（Microsoft）
- `serde_json` — MIT OR Apache-2.0
- `sha2` — MIT OR Apache-2.0

完整版本与校验见 `asi/Cargo.lock`（在上游仓库中）。编译由 cargo 完成，
各依赖的许可证随 crates.io 包分发，不在此逐条复制。

## 3. 可选前置：ViceHook（本仓库不包含）

`.asi` 加载与脚本钩子由 **ViceHook** 提供（MIT，0.3.2，作者 0x000NULL 及
larp-support 分支贡献者）。本项目**不包含**其二进制；如果你随包分发，
请一并附上其 LICENSE 与 NOTICE。

## 4. 商标

"网易云音乐"、"NetEase Cloud Music" 为网易公司商标；"Spotify" 为 Spotify AB 商标；
"Grand Theft Auto"、"GTA"、"Rockstar" 为 Take-Two Interactive 的商标。
本项目中出现这些名称仅用于**描述性说明**（说明 Mod 控制哪个播放器、适配哪个游戏），
不表示任何关联、赞助或认可。

## 5. 不含游戏内容

本项目的任何文件都不包含游戏本体、游戏代码、游戏资源、音乐、语音或存档。
使用时需要用户自己合法拥有的游戏副本。
