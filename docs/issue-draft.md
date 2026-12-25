# Upstream Issue Draft (English)

> 提交地址：https://github.com/AntiDajjal/m0-mod-menu/issues/new
> 提交前建议先在 issue 中补充本仓库 HANDOVER.md 的链接（如仓库为 public）。

---

**Title:** [Feature/Compatibility] GameInput API input passthrough on GDK ports (GTA VI) + VODKA 0.9.2 heap corruption report

**Body:**

Two reports from a VODKA 0.9.2 test rig (RTX 4060 Laptop 8GB, GTA VI build 1.0.2.1, M0 v3.0.0 commit 4f939b3):

## 1. GameInput API input passthrough (GDK ports)

On GTA VI (GDK build), `install_input_iat_hooks()` arms successfully — proxy log confirms `GetAsyncKeyState=true GetRawInputData=true XInputGetState=true` — and a local patch that returns `0` for every VK from the hooked `GetAsyncKeyState`/`GetKeyState`/`GetRawInputData` while the trainer menu is open still leaves the in-game character responding to keyboard and gamepad.

Diagnosis: the title reads input through the **Microsoft.GameInput API (xgameruntime.dll)** (`IGameInput::GetCurrentInput` / `GetNextRead`), which Win32 IAT hooks cannot intercept.

Feature request: GameInput-layer isolation, e.g. hooking `GameInputCreate` (xgameruntime.dll) to return a wrapping `IGameInput` that neutralizes `GameInputKbdMouseState` / `GameInputGamepadState` while the menu is open. Note that M0's own hotkey/menu input reads the real Win32 exports directly (`raw_key_down()` in src/lib.rs), so a GameInput-wide suppress while `menu_open` would not break trainer operation.

A working local patch for the Win32/XInput layer (partial suppression only) is available; happy to send a PR if useful as a starting point.

## 2. dxgi.dll beside vodka.exe heap-corrupts on VODKA 0.9.2

Following the README's VODKA install (dxgi.dll beside vodka.exe), the "Prepare Shaders" phase crashes with `0xC0000374` (STATUS_HEAP_CORRUPTION). Stack (from launcher.log):

```
#16 DINPUT.DLL+0x1a814
#17 DINPUT.DLL+0x18ea7
#18 winmm.dll+0xdc2c
#20 dxgi.dll+0x975b3
#25 KERNEL32.DLL+0x1259d
```

Workaround verified: renaming the same dll to `M0ModMenu.dll` into `<Vodka>\mods\` (native mod loader) loads cleanly in "Coexistence Full Mode" and the trainer works. Suggest updating the README's VODKA section to recommend the mods-dir path only for VODKA 0.9.2.

Happy to provide full logs on request.
