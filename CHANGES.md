# 改动记录（相对 c4k3ss/GTA-VI-Spotify-Radio）

维护者：Swing

基线：https://github.com/c4k3ss/GTA-VI-Spotify-Radio （main，MIT）
对应文件差异见 `patches/`。

## 1. 目标播放器改为网易云音乐

- 新增 `src/target.rs`：`EXE = "cloudmusic.exe"`、`NAME = "网易云音乐"`、
  `aumid_matches()` 匹配 `cloudmusic` / `netease` / `网易`
- `src/inject.rs`、`src/beat.rs`：进程名比较改用 `target::EXE`（按进程树找根进程）
- `src/link.rs`：媒体会话匹配由 `contains("spotify")` 改为 `target::aumid_matches()`
- `src/lib.rs`：电台名由 `"Spotify"` 改为 `target::NAME`

## 2. 中文界面下的站名

- `src/setup.rs`：站名文本对象匹配从"必须是英文 The Vault/Spotify"放宽为
  "同 key 的非空字符串"（中文版是"藏金阁"），并在写字符串指针前校验
  文本对象 vtable 必须落在游戏代码区（防写坏内存导致驱动崩溃）

## 3. 新增 `[` / `]` 切歌

- 新增 `src/hotkeys.rs`：低级键盘钩子（WH_KEYBOARD_LL）计数每一次按键，
  通过通道交给专用线程，直接对媒体会话调用 `TrySkipNextAsync` /
  `TrySkipPreviousAsync`（fire-and-forget，不阻塞）
- `src/lib.rs`：启动时 `hotkeys::start()`
- `src/link.rs`：`Link::skip()`（按键独立于 link 轮询，会话消失时重新查找）

## 4. 稳定性修复（0xC0000005）

- `src/icon.rs`：
  - `vi_icon_install` 使用 wheel UI 行前检查 `row != 0` 且可读（原代码直接读 `row+8`）
  - `our_row()` 对表指针/条目数量/条目可读性做检查
  - `tls_ready()` 读 TLS 索引与地址前做可读性检查
- `src/setup.rs`：见上，vtable 校验

## 5. 封面更快

- `src/icon.rs`：`ART_EVERY` 250ms → 80ms
- `src/lib.rs`：`keep()` 循环 100ms → 50ms
- `src/art.rs`：新歌封面抓取时间表 0/400/800/1200… → 0/150/350/600/900/1300…

## 6. 其它

- `src/update.rs`：关闭自更新（避免被上游 Spotify 版覆盖），`start()` 直接返回
- `Cargo.toml`：`windows` 增加 `Win32_UI_Input_KeyboardAndMouse`、
  `Win32_UI_WindowsAndMessaging` 特性

## 7. 退出游戏时暂停播放器（v0.2.0）

- src/inject.rs：退出守卫（rundll32 独立进程，游戏被强杀也会运行）在游戏进程结束后
  查找媒体会话并 TryPause，同时仍还原被调低的音量
- 说明：该暂停是无条件的——游戏退出即暂停当前播放器歌曲

## 8. 回退 v0.3 的无效改动

- src/icon.rs：移除换封面时通知 UI 重建的尝试（实测游戏轮盘只在重开/移动选择时重画图标）
- 删除不再使用的 link::skip()、hotkeys::poll()、NAME_KEY/NAME_OBJ/NAME_BUF、ALT_ICON_KEY

## 9. 修复节拍分析的 NaN panic（v0.3.1）

- src/beat.rs：两处 partial_cmp(...).unwrap() 改为 	otal_cmp；
  遇到 NaN 时不再 panic（之前会以 0xc0000409 结束整个游戏进程）
