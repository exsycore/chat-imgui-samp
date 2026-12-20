# chatimgui — SA-MP ImGui Chat Replacement

A lightweight `.asi` plugin that replaces the default SA-MP chat box with a modern [Dear ImGui](https://github.com/ocornut/imgui) overlay. It reads chat entries from SA-MP memory, converts Thai (TIS-620) text to UTF-8, and renders them with colors and outline.

## Features

- **Modern chat UI** — ImGui-based overlay with transparent background and text outline for readability
- **Thai text support** — TIS-620 to UTF-8 conversion for Thai characters
- **Color tags** — `{RRGGBB}` and named color tags (`{RED}`, `{WHITE}`, ...) inline in messages
- **Custom input box** — Press `T` or `F6` to open, `Enter` to send, `Escape` to close
- **Commands** — Type `/q` or `/quit` to quit, `/timestamp` to toggle timestamps
- **Input history** — Press Up/Down arrows to recall previous messages and commands
- **Language badge** — Shows the current keyboard input language next to the input box
- **Fade system** — Configurable fade-in, hold, and fade-out with minimum alpha
- **Scroll history** — Mouse wheel, `PageUp`/`PageDown` (5 lines) to scroll chat; chat fades back in while scrolling
- **Shift lock while typing** — Keyboard input is locked to ImGui while the input box is open
- **Device reset handling** — ImGui device objects are rebuilt on DirectX 9 reset
- **Deferred init** — Waits for `samp.dll` to load before installing hooks (up to 30 seconds)
- **Logging** — Writes `chatimgui.log` in the game working directory

## Requirements

- **Windows** (x86/32-bit SA-MP client)
- **CMake 3.20+**
- **Visual Studio 2022 or newer** (C++20)
- **DirectX 9** (part of the Windows SDK)

## Supported SA-MP versions

- `0.3.7-R1` (entry point `0x31DF13`)
- `0.3.7-R3-1` (entry point `0xCC4D0`)

## Project structure

```
chatimgui/
├── source/
│   ├── dllmain.cpp   — DX9 Present/Reset hooks, MinHook setup, WndProc hook, deferred init
│   ├── gui.cpp       — ImGui chat rendering, input box, fade system, history, language badge
│   ├── gui.h         — Chat manager class, color helpers, fade state machine
├── libs/
│   ├── imgui/        — Dear ImGui (submodule)
│   ├── minhook/      — MinHook (submodule)
│   ├── samp-api/     — SA-MP reverse-engineered API (submodule)
│   └── tis620.h      — Thai TIS-620 <-> UTF-8 conversion
├── CMakeLists.txt
└── README.md
```

## Build

```bash
# Clone with submodules
git clone --recursive https://github.com/exsycore/chatimgui.git
cd chatimgui

# Configure (Visual Studio, Win32)
cmake -B build -G "Visual Studio 17 2022" -A Win32

# Build Release
cmake --build build --config Release
```

The output is `bin/Release/chatimgui.asi`.

## Installation

1. Copy `chatimgui.asi` to your GTA:SA / SA-MP directory (next to `samp.exe`)
2. Launch SA-MP — the default chat is replaced automatically
3. If it does not load, check `chatimgui.log` in the game working directory

## How it works

The plugin hooks three things:

1. **`IDirect3DDevice9::Present`** — Initializes ImGui and renders the chat overlay every frame
2. **`IDirect3DDevice9::Reset`** — Handles device lost/reset for ImGui
3. **`WndProc`** and SA-MP input handlers — Intercepts keyboard input (`T` to open chat, `Escape` to close, Up/Down for history, PageUp/PageDown for scroll)

It reads chat entries directly from SA-MP's `CChat` memory via the `samp-api` reverse-engineered structs, converts TIS-620 text to UTF-8, and renders them with ImGui.

## Configuration

All settings are in `source/gui.h`:

| Setting | Default | Description |
|---------|---------|-------------|
| `fontSize` | 21 | Chat font size |
| `widthPct` | 55 | Chat width as % of screen |
| `heightPct` | 28 | Chat height as % of screen |
| `fade.holdSeconds` | 2.0 | Seconds to show before fading |
| `fade.fadeInSpeed` | 6.0 | Fade-in speed (alpha/sec) |
| `fade.fadeOutSpeed` | 2.0 | Fade-out speed (alpha/sec) |
| `MAX_LINES` | 100 | Maximum chat lines kept in memory |

## Dependencies

| Library | Purpose | Link |
|---------|---------|------|
| [Dear ImGui](https://github.com/ocornut/imgui) | Immediate-mode GUI | Compiled in |
| [MinHook](https://github.com/TsudaKageworking/minhook) | x86 function hooking | Static lib |
| [samp-api](https://github.com/BlastHackNet/SAMP-API) | SA-MP memory structures | Static lib |

## License

MIT License. See [LICENSE](LICENSE) for details.