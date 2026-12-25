# M0 修改器 · 测试端口交接文档（HANDOVER）

> 交接日期：2026-12-25
> 交接方向：测试端（本机） → 主力开发
> 补丁基线：m0-mod-menu v3.0.0（上游 commit 4f939b3）
> 本地补丁分支：`feature/input-isolation`（commit 71bb6dd）
> 补丁文件：`patches/0001-feat-input-full-input-isolation-while-trainer-menu-i.patch`

---

## 0. 一句话摘要

在 VODKA 0.9.2（mods 目录加载模式）下完成了「F4 菜单打开时屏蔽全部游戏输入」的补丁开发与部署；同时确认了一个**关键架构发现**：GTA VI GDK 版的游戏本体通过 **GameInput API（xgameruntime.dll）** 读取输入，Win32 IAT 层的输入钩子（GetAsyncKeyState / GetRawInputData / XInputGetState）**对游戏本体输入无效**——这是本功能「彻底修复」必须攻克的下一层。

---

## 1. 测试环境清单

| 项目 | 值 |
| --- | --- |
| 机器 | 戴尔 G16 7630 游戏本 |
| CPU | Intel i7-13650HX |
| GPU | NVIDIA RTX 4060 Laptop（8 GB，7956 MiB，驱动 596.36） |
| 内存 | 16 GB DDR5 4800（2×8） |
| 系统 | Windows 11 x64 |
| 游戏 | GTA VI PC 版，build 1.0.2.1 |
| 兼容层主力 | **VODKA 0.9.2**（build 91e3fde5-20261223170129，mods 目录加载模式） |
| 兼容层备用 | LarpCity v1.3.1-rc.3（`Larp\` 目录）、larp-amd 4.6.1（已弃用，AMD 专用分支在 N 卡上有黑色渲染块） |
| 修改器 | M0 Mod Menu v3.0.0（上游 commit 4f939b3） |
| 显示 | 2560×1600 面板，游戏内运行 1920×1080 |

工具链（本机已配置完毕，可直接构建）：

- Rust stable-x86_64-pc-windows-msvc **1.101.0**（rustup，已满足上游要求的 1.88+）
- MSVC：`E:\computer\visualstudio`（VS + VC.Tools.x86.x64 组件已装）
- git：MinGit（凭据管理器已含 GitHub 凭据）

---

## 2. 关键技术发现（主力开发重点阅读）

### 2.1 发现一：游戏本体输入走 GameInput API，Win32 钩子够不到 ⚠️核心

**现象**：M0 的 IAT 输入钩子全部成功挂载（见 §5 日志证据：`GetAsyncKeyState=true GetRawInputData=true XInputGetState=true`），补丁版屏蔽逻辑生效（`should_block_game_vk` 在菜单打开时对所有 VK 返回 true），但**游戏内的角色/载具依然响应键盘与摇杆**。

**结论**：GTA VI GDK 版在 PC 上读取输入走的是 **Microsoft.GameInput（xgameruntime.dll）**——即 `IGameInput` COM 接口族（`GameInputCreate` → `IGameInput::GetCurrentInput` 等），完全不经过 Win32 的 `GetAsyncKeyState` / `GetKeyState` / `GetKeyboardState` / `GetRawInputData` / `XInputGetState`。

**对主力开发的含义**：

- 现有 `proxy/src/lib.rs` 的 `install_input_iat_hooks()`（user32/xinput IAT 补丁）对「GDK 端口的游戏本体输入」**天然无效**，输入隔离的彻底实现必须在 **GameInput 层**做钩子：
  - 路线 A：IAT 钩 `xgameruntime.dll!GameInputCreate`，替换返回的 `IGameInput` 为包装对象（aggregation/wrapper），在 `GetCurrentInput`/`GetNextRead` 上按 `menu_open` 丢弃/中性化 `GameInputKbdMouseState` 与 `GameInputGamepadState`
  - 路线 B：直接 patch 游戏 DXGI/Vulkan 层读输入的调用点（风险高）
- M0 的 trainer UI 自身输入（热键、菜单导航）走的是真实 Win32 API 直连（`raw_key_down()` → `GetProcAddress(user32, "GetAsyncKeyState")` 取原始导出），**不受 GameInput 影响**，因此屏蔽层可以放心吞掉全部 GameInput 数据而不破坏修改器操作。

### 2.2 发现二：dxgi.dll 贴身模式在 VODKA 0.9.2 上堆损坏崩溃

**现象**：按上游 README 的 VODKA 安装方式（`dxgi.dll` 放 `vodka.exe` 旁边）启动「Prepare Shaders」阶段崩溃，退出码 `0xC0000374`（STATUS_HEAP_CORRUPTION）。

**崩溃栈**（launcher.log 摘录）：

```
#16 DINPUT.DLL+0x1a814
#17 DINPUT.DLL+0x18ea7
#18 winmm.dll+0xdc2c
#20 dxgi.dll+0x975b3   ← M0 的钩子层
#25 KERNEL32.DLL+0x1259d
```

**结论**：M0 v3.0.0 的 dxgi.dll（Booster 完整模式）与 VODKA 0.9.2 不兼容（M0 官方支持的 LarpCity 版本仅到 v1.2.6-rc.2）。**替代方案（已验证可行）**：把同一个 DLL 改名 `M0ModMenu.dll` 放进 VODKA 的 `mods\` 目录由 VODKA 原生模组加载器加载——README 称之为 crash-free 路径，实测在本机稳定（Complete Coexistence Full Mode）。

**建议**：上游 README 的 VODKA 章节应更新为「仅推荐 mods 目录加载」，dxgi.dll 贴身模式对 VODKA 0.9.2 标注不兼容。

### 2.3 发现三：larp-amd 分支在 N 卡上的黑色渲染块

larp-amd 4.6.1（AMD 专用分支）在 RTX 4060 上运行时出现黑色渲染失败区块（shader 翻译产物在 N 卡上不兼容的典型表现），已弃用并保留文件夹。N 卡用户应使用 LarpCity（NVIDIA 构建或官方主线）。

---

## 3. 本次补丁：菜单打开时的输入屏蔽（已实现）

### 3.1 改动内容（3 个文件，41 行）

| # | 文件 | 函数 | 改动 |
| --- | --- | --- | --- |
| 1 | `src/lib.rs` | `should_block_game_vk()` | 菜单打开（或关闭后 300 ms 防误触锁）→ 对**所有** VK 返回 true（原版只挡导航键+热键，WASD/空格等全部漏给游戏） |
| 2 | `src/lib.rs` | `xinput_suppress_mask()` | 菜单打开 → 手柄遮罩 `0x330F` → **`0xFFFF`**（全按键） |
| 3 | `proxy/src/lib.rs` | `hook_xinput_get_state()` / `hook_xinput_get_state_ex()` | 菜单打开 → 整个 `XInputGamepadRaw` 归零（按键+双摇杆+双扳机） |

### 3.2 设计要点（为什么这样做是安全的）

- **M0 自身输入不受影响**：菜单导航与热键通过 `raw_key_down()` / `resolve_real_get_async_key_state()` 读取**真实 Win32 导出**（GetProcAddress 直连 user32），绕开了 IAT 钩子；手柄轮询 `GamepadPoller` 同样走真实 `XInputGetState` 解析。屏蔽层只影响「游戏对输入的读取」。
- **作用范围**：仅当 `MENU_OPEN_MIRROR` 为 true（F4 菜单打开）或关闭后 300 ms 防误触锁定期内生效；菜单关闭后全部输入立即恢复正常。
- **手柄 HID 路径**：`mask_sony_hid_report_in_place()`（DualShock/DualSense 原始 HID 报文遮蔽）由 `xinput_suppress_mask()` 驱动，0xFFFF 后自动全遮；摇杆轴值在 HID 层未遮蔽（XInput 路径已归零覆盖主流场景）。

### 3.3 已知边界（诚实声明）

- 如 §2.1 所述，游戏本体（GameInput 层）的输入**不受本补丁影响**——本补丁解决的是「修改器菜单操作期间 Win32/XInput 层的输入泄漏」。游戏本体输入的彻底屏蔽需要 §2.1 的 GameInput 钩子开发。
- 键盘屏蔽对 GDK 游戏可能同样无效（若键盘也走 GameInput），待测试端确认。

---

## 4. 构建指南（在测试端已验证）

```powershell
# 1. 安装 Rust（若未装）。国内建议 TUNA 镜像 + 官方源，代理对 rust-lang 域名不稳定
curl.exe -L -o rustup-init.exe "https://static.rust-lang.org/rustup/dist/x86_64-pc-windows-msvc/rustup-init.exe"
.\rustup-init.exe -y --default-toolchain stable-x86_64-pc-windows-msvc

# 2. 获取源码（上游 v3.0.0）并应用补丁
git clone https://github.com/AntiDajjal/m0-mod-menu.git
cd m0-mod-menu
git am patches/0001-feat-input-full-input-isolation-while-trainer-menu-i.patch
#   或: git apply patches/0001-*.patch

# 3. 构建（约 1 分 07 秒，依赖走 crates.io；国内网络异常时设置 HTTPS_PROXY）
cargo build --release -p m0-dxgi-proxy

# 4. 产物
#   target\release\dxgi.dll  →  改名为 M0ModMenu.dll 放入 VODKA 的 mods\ 目录
#                              （同时用于 --inject 暂存模式）
```

部署产物（本机构建）：

```
binaries/M0ModMenu.dll.v3.0.0-input-isolation.patched.dll   6.32 MB
SHA256 见 binaries/SHA256SUMS.txt
```

---

## 5. 测试日志证据（节选，完整文件见 logs/）

### 5.1 IAT 钩子挂载成功（含本补丁生效的加载）

```
[pid=11636] VODKA Coexistence Full Mode active via mods\M0ModMenu.dll — [Insert] Booster + Visuals | [F4] Trainer
[pid=11636] [M0 Mod Menu] Input isolation IAT hooks: GetAsyncKeyState=true GetKeyState=false
  GetKeyboardState=false GetRawInputData=true SetWindowLongPtrW=true GetWindowLongPtrW=true
  XInputGetState=true XInputGetStateEx=false GetProcAddress=true CreateFileW=true ReadFile=true
  GetOverlappedResult=true GetOverlappedResultEx=true CloseHandle=true
[pid=11636] [M0 Mod Menu] SwapChain Present active — Press [Insert], [F4], or [LB + D-Pad Right].
```

（`GetKeyState=false`/`GetKeyboardState=false`/`XInputGetStateEx=false` 为 vodka.exe 的 IAT 中本就不存在这些导入，属正常。）

### 5.2 硬件识别（launcher.log）

```
GPU: NVIDIA GeForce RTX 4060 Laptop GPU | Arch: ada | VRAM (MiB): 7956 | Driver: 596.36
Memory: 16 GB, 2 modules, 4800 MT/s DDR5
```

### 5.3 待办验证项

- [ ] F4 菜单打开时 WASD/空格/摇杆是否完全中性化（Win32/XInput 层——本补丁目标，待测试端确认）
- [ ] GameInput 层的输入穿透（§2.1）——需要主力开发 GameInput 钩子后才能验证

---

## 6. 配置说明（测试端最终状态）

### launcher-config.json（VODKA 启动器）

```json
"console": "series-s"          ← 测试员习惯档位（显存友好）
"resolution": "1920x1080"
"modsDir": "<VODKA>\mods"      ← M0ModMenu.dll 在此
"prepareMode": "full"
"autoRuntimes": true
```

⚠️ 注意：**vodka-launcher.exe 运行期间不要直接编辑 launcher-config.json**——启动器退出时会用内存状态覆盖磁盘文件。改配置前先关闭启动器。

### M0Config.ini（修改器）

```ini
[UI]
input_hooks=1              ← 输入隔离总开关（保持 1）
language=zh-cn             ← 简体中文界面
auto_check_updates=1       ← 保留更新检查
auto_install_updates=0     ← 改为手动：防止官方更新覆盖测试补丁
mod_menu_only=0
mouse_nav=1
```

### VODKA 运行库（scripts\get-runtimes.ps1 已全部装齐）

D3D12 Agility 1.620.2 / DLSS 310.9.16 / Streamline 2.14.16 / MFG-Unlocker 1.7.3 / FidelityFX 2.4.0 / XeSS 3.0.2 / SDL3 3.4.20

---

## 7. 测试端待办与建议

1. **GameInput 钩子开发**（§2.1）——输入隔离的彻底解，建议主力开发优先排期
2. **上游 issue**：已拟好英文文本（见仓库 `docs/issue-draft.md`），提交到 AntiDajjal/m0-mod-menu 推动官方
3. **显存方案**：Series S 档（3977 MB 预算）+ 全细节纹理在 8 GB 卡上为当前最优组合；Series X 档（6236 MB 预算）在 8 GB 卡上会触发 VRAM 满载自动降级
4. **VRAM 警告**：F9 面板 VRAM 行 ~7 GB 时游戏会自动降级纹理——此为 Series X 档实测现象，S 档待复测

---

## 8. 产物清单与哈希

| 文件 | 说明 |
| --- | --- |
| `patches/0001-*.patch` | 输入隔离补丁（git am 可直接应用） |
| `binaries/M0ModMenu.dll.v3.0.0-input-isolation.patched.dll` | 本机构建的已补丁 DLL |
| `binaries/SHA256SUMS.txt` | 上述 DLL 哈希 |
| `logs/launcher-log-excerpt.txt` | IAT 挂载证据 |
| `logs/M0-mod-menu-log-session.txt` | 模组加载会话日志 |
| `docs/issue-draft.md` | 上游 issue 英文草稿 |

---

*交接人：测试端 · 2026-12-25*
