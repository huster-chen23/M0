# TEST-20261225 · GameInput 钩子未挂载（GameInputCreate=false）→ 输入穿透依旧

| 项目 | 值 |
| --- | --- |
| 测试日期 | 2026-12-25 |
| 测试构建 | `M0ModMenu.dll.v3.0.0-gameinput-sdl3-isolation.dll`（commit d54c42b，SHA256 1FADCFA4…870D34，已校验） |
| 部署方式 | VODKA 0.9.2 `mods\` 目录原生加载（Coexistence Full Mode） |
| 会话 PID | 23608 |
| 结果 | ❌ 输入穿透依旧：F4 菜单打开时角色/载具仍响应键盘与手柄摇杆 |

## 复现步骤

1. 部署 d54c42b 构建至 `mods\M0ModMenu.dll`（SHA256 校验通过）
2. `vodka-launcher.exe` → 开始游戏（Series S 档、1080p）
3. 进游戏后按 F4 打开修改器菜单
4. 按 WASD / 推手柄摇杆 → **游戏内角色/载具仍然响应**

## 关键证据（M0_mod_menu.log，pid=23608 会话）

```
[pid=23608] [M0 Mod Menu] Input isolation IAT hooks: GetAsyncKeyState=true GetKeyState=false
  GetKeyboardState=false GetRawInputData=true SetWindowLongPtrW=true GetWindowLongPtrW=true
  XInputGetState=true XInputGetStateEx=false GetProcAddress=true CreateFileW=true ReadFile=true
  GetOverlappedResult=true GetOverlappedResultEx=true CloseHandle=true
  GameInputCreate=false SDL3Iat=0     ← 决定性证据
```

对照：同文件早前会话（pid=28084，旧 Win32 构建时代）曾出现
`Hooked SDL3!SDL_GetGamepadButton via GetProcAddress` —— SDL3 时机钩子在部分会话可挂载，本次未挂载（SDL3 加载晚于钩子安装窗口）。

完整日志：`reports/M0-mod-menu-log-full-20261225.txt`（含 11636 / 28084 / 23608 三个会话）

## 根因分析（测试端判断，供主力开发核对）

`install_input_iat_hooks()` 遍历 vodka.exe 导入表时的 DLL 名匹配集合只有：

```rust
let is_user32   = dll == "user32.dll";
let is_xinput   = dll == "xinput1_4.dll" || "xinput1_3.dll" || "xinput9_1_0.dll";
let is_kernel32 = dll == "kernel32.dll" || dll.starts_with("api-ms-win-core-*");
```

**没有 `xgameruntime.dll` 分支** → vodka.exe 从 xgameruntime.dll 导入的 `GameInputCreate` 不被匹配 → `GameInputCreate=false`（未挂载）→ GameInput 层完全裸奔 → 穿透依旧。

`SDL3Iat=0` 同理：SDL3.dll 不在匹配集合（且 vodka.exe 的 SDL3 依赖可能是动态加载，IAT 中无条目）。

另有佐证：`GetProcAddress=true` 已挂载，但 GameInputCreate 仍为 false —— 说明游戏在钩子安装窗口之后才解析该符号，或走的不是 IAT 而是运行期 GetProcAddress（该钩子逻辑未能捕获本次解析）。

## 修复建议

1. `install_input_iat_hooks()` 增加 `is_xgameruntime = dll == "xgameruntime.dll"` 匹配分支，对 `GameInputCreate` 打补丁
2. 钩子安装完成后**dump vodka.exe 完整导入表 DLL 名单**进日志（一行命令的事），以后此类"该挂没挂"问题可一眼定位
3. SDL3：若 vodka.exe 动态加载 SDL3.dll，考虑 `LdrRegisterDllNotification`（源码 ada_mfg.rs 已有该机制）监听 DLL 加载事件后补挂钩子
4. 若 GameInputCreate 是运行期 GetProcAddress 解析：核对 hook_get_proc_address 是否覆盖"xgameruntime.dll 域"的解析请求

## 测试端环境

VODKA 0.9.2（91e3fde5）· mods 目录加载 · RTX 4060 Laptop 8GB · GTA VI build 1.0.2.1 · Series S 档 1080p
