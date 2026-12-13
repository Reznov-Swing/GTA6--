# 网易云电台 for GTA VI（VIctory / larp 系分支）

作者：**Swing**（基于 c4k3ss/GTA-VI-Spotify-Radio，MIT）

把**网易云音乐**当作游戏里的一个真实电台：电台轮盘里多一个"网易云音乐"台，
声音走游戏自己的音频管线（车载喇叭、距离衰减、游戏音量），轮盘图标显示**实时专辑封面**，
`[` / `]` 切歌。

> **非官方**、非商业、社区自制 Mod。与 Rockstar Games、Take-Two Interactive、网易、
> Spotify 均无关联，未获其赞助或认可。详见 `NOTICE.md` 与文末"合规与免责"。

## 功能

- 轮盘新增"网易云音乐"电台（克隆现有电台，原版电台不受影响）
- 声音从车里出来，随车距衰减、跟随游戏音量，走游戏自己的混音
- 轮盘图标显示当前歌曲封面（`album_art = true`，可关）
- 轮盘显示歌曲名、歌手
- `[` 上一首、`]` 下一首（全局，无需聚焦游戏窗口；低级键盘钩子计数，不漏按）
- 游戏内角色随歌曲节拍起舞
- **退出游戏（正常退出或强杀）自动暂停网易云**，并还原其音量

## 系统与前置

- Windows 10 22H2 / Windows 11（仅在 Win10 22H2 实机验证）
- 一个 `.asi` 加载器（Kerosene 自带的 ViceHook，或任意 larp 系加载器）
- 网易云音乐**桌面版**（非网页版），游戏中保持运行
- 你自己的游戏副本（本 Mod 不含任何游戏文件）

## 下载

- 电台本体（v0.2.0）：https://github.com/Reznov-Swing/GTA6--/releases/tag/v0.2.0
- 圣诞礼物打包版（含前置与说明，送人用）：https://github.com/Reznov-Swing/GTA6--/releases/tag/christmas-gift-2026

## 安装

1. 关掉游戏
2. 把 `vi_radio.asi`、`icon_rgba.bin`、`vi_radio.toml` 放进运行时的 `mods` 文件夹
   （例如 `vodka\mods\`、`larp\mods\`）
3. 启动网易云音乐并开始播放
4. 进游戏 → 上车 → 电台轮盘选"网易云音乐"

## 设置（`vi_radio.toml`）

```toml
album_art = true        # 轮盘图标用实时封面；false 则用 icon_rgba.bin
pause_on_start = false  # 游戏启动前网易云在播时，不打断
```

## 从源码构建

```bash
git clone https://github.com/c4k3ss/GTA-VI-Spotify-Radio
cd GTA-VI-Spotify-Radio
git apply patches/all.patch
cd asi
cargo build --release
# 产物: asi/target/release/vi_radio.dll → 改名为 vi_radio.asi
```

工具链：Rust stable + MSVC（Visual Studio Build Tools，Desktop development with C++）。

## 相对上游的改动

见 `CHANGES.md`；`patches/all.patch` 可一键 `git apply`，`patches/` 里另有逐文件 diff。

## 已知问题

- 轮盘歌手行的字体不含日文假名：日语歌手的假名部分不显示（中文/英文正常）
- 多歌手只显示第一个（媒体会话只提供一位）
- 网易云切歌后封面有 0.2–0.5 秒延迟
- 运行时需要网易云桌面版在播；不支持网页版

## 许可

本项目以 **MIT** 发布（`LICENSE`）。它是 **c4k3ss/GTA-VI-Spotify-Radio**
（MIT，Copyright (c) 2026 c4k3ss）的衍生作品，必须保留其许可证与署名
（`LICENSE-UPSTREAM-MIT.txt`）。第三方组件见 `NOTICE.md`。

## 合规与免责

- 本项目**不包含**任何游戏文件、游戏代码、游戏资源、音频、存档，也不绕过任何 DRM
  或授权机制；它只在你已有的运行时与游戏副本上，新增一个由播放器提供的电台。
- 使用本项目需要你**自己合法拥有**的游戏副本；本项目不提供、不引导获取游戏。
- 本项目不联网、不上传任何数据；它只读取本机 Windows 媒体会话信息与音量。
- 按"现状"提供，不提供任何明示或暗示的担保；安装与使用风险由使用者自行承担。
