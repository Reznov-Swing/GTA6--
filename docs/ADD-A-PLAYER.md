# 添加一个播放器（给 AI / 开发者的扩展指南）

这份文档写给"另一个 AI"或开发者：目标是在**不改变音频注入原理**的前提下，
让网易云电台 Mod 支持任意"Windows 媒体会话 + 进程音频"的播放器
（QQ 音乐、酷狗、酷我、汽水音乐、Spotify、Foobar2000……）。

---

## 0. 一句话架构

```
播放器进程 --WASAPI 进程回环--> 48kHz 立体声 --游戏 wave player 钩子--> 车载电台
       \--SMTC（Windows 媒体会话）--> 歌名 / 歌手 / 播放状态 / 切歌
```

- 音频：`src/beat.rs`（捕获，`PROCESS_LOOPBACK_MODE_INCLUDE_TARGET_PROCESS_TREE`）
  与 `src/inject.rs`（写入游戏 wave player）
- 媒体信息与播放控制：`src/link.rs`（`GlobalSystemMediaTransportControlsSession`，即 SMTC）
- 播放器识别：`src/target.rs`（进程名 + SMTC AppUserModelId 片段）

**所以适配一个新播放器，通常只需要"进程名 + 会话 id 片段"两样东西，不用改代码。**

---

## 1. 找到目标进程名

任务管理器 → 详细信息 → 播放器进程的"名称"列，例如：

| 播放器 | 常见进程名 |
|---|---|
| 网易云音乐 | `cloudmusic.exe` |
| QQ 音乐 | `QQMusic.exe` |
| 酷狗音乐 | `KuGou.exe` |
| 酷我音乐 | `KwMusic.exe` |
| 汽水音乐 | `SodaMusic.exe`（以实际为准） |
| Spotify | `Spotify.exe` |
| Foobar2000 | `foobar2000.exe` |

也可用 PowerShell：

```powershell
Get-Process | Where-Object { $_.MainWindowTitle } | Select-Object Id, ProcessName, MainWindowTitle
```

> 注意：有的播放器有多个进程（主进程 + 渲染/更新进程）。写**主进程**，
> 其余同名的会被 `beat.rs` 的"进程树根"逻辑自动合并。

## 2. 找到 SMTC 会话 id 片段

运行官方示例（Windows 10/11 自带 PowerShell 即可）：

```powershell
Add-Type -AssemblyName System.Runtime.WindowsRuntime
$mgr = [Windows.Media.Control.GlobalSystemMediaTransportControlsSessionManager,Windows.Media.Control,ContentType=WindowsRuntime]
```

更简单：**先播放一首歌**，然后运行本仓库的 `release/vi_radio.asi` 所在的游戏外工具，
或使用任意 SMTC 查看器（例如 PowerToys 的媒体控件、Windows 音量悬浮窗）。

务实做法：先用名字猜。

- `cloudmusic` / `netease`
- `qqmusic` / `tencent`
- `kugou` / `kugoumusic`
- `kuwo`
- `spotify`

片段匹配是**小写包含**，宁可短一点（如 `qqmusic`），可配多个用逗号分隔。

## 3. 配置（无需编译）

编辑 `mods\vi_radio.toml`：

```toml
player_exe   = "QQMusic.exe"
player_name  = "QQ音乐"
player_match = "qqmusic, tencent"
```

- `player_exe`：进程名（不含路径，大小写不敏感）
- `player_name`：电台轮盘显示的名字（UTF-8，中文可用）
- `player_match`：SMTC 会话 id 的小写片段，逗号分隔

重启游戏生效。日志 `mods\vi_radio.log` 开头会打印：

```
target: player QQ音乐 (QQMusic.exe), session id matches ["qqmusic", "tencent"]
```

## 4. 验证清单

1. 电台轮盘出现"QQ音乐"台，图标显示封面
2. 切到该台 → 车里有声音
3. 歌名/歌手随播放更新
4. `[` / `]` 切歌有效
5. 退出游戏 → 播放器暂停

失败时按日志定位：

| 日志 | 含义 | 处理 |
|---|---|---|
| `link: ... spotify=not running` | 没找到 SMTC 会话 | 检查 `player_match`；先手动播放一首 |
| `beat: Spotify is not running; waiting` | 没找到进程 | 检查 `player_exe` |
| `beat: capture error: ...` | 捕获失败 | 播放器是否独占输出？（见 §5） |
| 有会话、有进程，但无声 | 音频独占/被绕过 | 关闭播放器的 WASAPI 独占/ASIO |

## 5. 常见坑

- **独占模式**：播放器若使用 WASAPI 独占 / ASIO / 硬件加速直通，进程回环抓不到。
  在播放器设置里改回"共享模式 / DirectSound / 系统默认设备"。
- **UWP 应用**（部分商店版）：进程名是 `ApplicationFrameHost.exe`，
  SMTC id 形如 `Microsoft.ZuneMusic_8wekyb3d8bbwe!Microsoft.ZuneMusic`，
  用包名片段匹配（如 `zunemusic`）。
- **网页版**：浏览器播放不在独立进程，抓取会连带整个浏览器；不推荐，请用桌面客户端。
- **多设备**：捕获的是"目标进程的输出"，与系统默认设备无关；但游戏输出设备需有声音。
- **采样率**：统一 48kHz；系统默认设备若是 44.1kHz 会多一次重采样（不影响功能）。

## 6. 需要改代码的情况

只有在"一个进程里同时播放多个音源，需要分轨"等特殊场景，才需要动代码：

| 目标 | 文件 | 说明 |
|---|---|---|
| 改默认值 | `src/target.rs` | 默认进程名/名称/匹配片段 |
| 捕获为其他声道/采样率 | `src/beat.rs` | `WAVEFORMATEX`、`SR` |
| 换音频注入方式 | `src/inject.rs` | wave player vtable 钩子（游戏版本相关） |
| 媒体信息解析 | `src/link.rs` | SMTC 读取，或改读窗口标题 |
| 支持"无 SMTC"的播放器 | `src/link.rs` | 需自行实现窗口标题/进程内存读取 |

编译：

```bash
cd asi
cargo build --release
# 产物 target/release/vi_radio.dll → 改名 vi_radio.asi
```

要求：Rust stable + MSVC（Visual Studio Build Tools，Desktop development with C++）。
`Cargo.lock` 已锁版本，建议 `cargo build --release --locked`。

## 7. 给 AI 的硬性约束

1. **不要引入游戏文件、截图、音频样本**；只用公开的 Windows API。
2. **不要改 `src/game.rs` 里的游戏偏移**，除非你确认游戏版本（1.0.2.1）与运行时一致。
3. 所有对游戏内存/函数的写操作必须带**可读性/范围校验**（参考 `src/icon.rs` 的 `probe::readable` 用法），
   否则一次空指针就会让驱动层崩溃（0xC0000005 in `nvwgf2umx.dll`）。
4. 媒体会话匹配要**大小写不敏感、允许片段**，不要用全等。
5. 新增日志一律走 `crate::log`，方便用户回报。
6. 改动必须能通过：`cargo build --release --locked` 且 0 warning（链接器提示除外）。

---

## 8. 快速模板（复制粘贴给 AI）

```
任务：为 https://github.com/Reznov-Swing/GTA6-- 的网易云电台 Mod 增加 <播放器名> 支持。
1. 读 docs/ADD-A-PLAYER.md。
2. 确认 <播放器> 的主进程名与 SMTC 会话 id 片段。
3. 先只用 vi_radio.toml 的 player_exe/player_name/player_match 配置实现，不编译。
4. 若必须改代码，遵守 §7 的约束，并保持 target.rs 的默认值不变。
5. 给出验证步骤与期望日志。
```
