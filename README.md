# M0 测试端口（Test Rig）

GTA VI PC 兼容层（larp / VODKA / LarpCity）生态下 **M0 Mod Menu** 的测试与反馈端口。

**分工**：本仓库承载测试端的交接材料（环境报告、补丁、日志、待办）；主力开发在各自环境中进行。

## 快速导航

| 文件 | 内容 |
| --- | --- |
| [HANDOVER.md](HANDOVER.md) | ⭐ 详细交接文档：环境清单、GameInput 架构发现、崩溃取证、补丁说明、构建/部署指南 |
| `patches/` | 输入隔离补丁（`git am` 可直接应用） |
| `binaries/` | 本机构建的已补丁 DLL + SHA256 |
| `logs/` | 测试证据日志（节选） |
| `docs/issue-draft.md` | 上游 issue 英文草稿 |

## 当前状态速览

- ✅ F4 菜单打开时的输入屏蔽补丁（Win32/XInput 层）：已实现、已构建、已部署（`patches/0001-*.patch`）
- ✅ GameInput / SDL3 / WndProc / Sony HID 全层输入隔离补丁（`patches/0002-*.patch`）
- ✅ **r3 增强构建（回应 `TEST-20261225` 反馈）**：`patches/0003-*.patch`、`binaries/M0ModMenu.dll.v3.0.0-input-isolation-r3.dll`（提前 Standalone 挂载时机、支持 PE `/DELAYLOAD` 延迟导入表、全进程非系统/输入模块 IAT 扫描、`LdrRegisterDllNotification` 动态补挂、`GetRawInputBuffer` 拦截、`kernelbase.dll` & `gameinputredist.dll` 匹配，以及导入表/已加载输入模块/HWND 完整诊断日志），待测试端实机验证并回传日志
- ⚠️ dxgi.dll 贴身模式在 VODKA 0.9.2 上堆损坏崩溃（0xC0000374）——请使用 mods 目录加载模式（详见 HANDOVER.md §2.2）

## 分工与协作流程

1. 测试端：验证补丁 → 反馈现象与日志 → 更新本仓库
2. 主力开发：基于 HANDOVER.md 的发现与补丁继续开发
3. 结论合并：验证通过的功能提 PR 回上游 AntiDajjal/m0-mod-menu（GPL-3.0）
