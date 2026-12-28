# Minimal OpenGL 3.3 Core (Background Color) — Semi-Static Qt 6 in VSCodium (Ubuntu 22.04 WSL)

A minimal Qt 6 desktop window hosting a `QOpenGLWidget` configured for **OpenGL 3.3 Core** that clears the background to a solid slate-blue color.

Built on **Ubuntu 22.04 WSL** with a **semi-static** toolchain:
- **Static:** Qt 6.12.1 (including `WaylandClient`), `libgcc`, `libstdc++`
- **Dynamic:** `glibc` (2.35 baseline for forward compatibility) and system OpenGL/windowing libraries
- **Tools:** Clang, LLD, Ninja, CMake Presets, VSCodium (`Open Remote - SSH`), `clangd`, CodeLLDB

## Tutorial

Step-by-step guide (EN / RU):
`https://ivan-enzhaev.github.io/tutorials/tools/clang/ubuntu/opengl-clear-color-qt6-semistatic-clang-ubuntu-vscodium`

## Build & Run

1. Open the project in VSCodium connected via **Open Remote - SSH** (`ubuntu-wsl`).
2. Select the **Linux Clang Debug** or **Linux Clang Release** configure preset.
3. Build with `F7` and run with **▷** (debug with `F5`).

Outputs:
- Debug: `dist/linux/debug/app`
- Release (stripped): `dist/linux/release/app`

### WSLg SSH Note

If running over **Open Remote - SSH** prints `could not connect to display`, add this guarded block once to `~/.bashrc` inside Ubuntu 22.04 WSL and reopen the `CMake/Launch` terminal tab:

```bash
if [ -d /mnt/wslg/runtime-dir ]; then
    export DISPLAY=:0
    export WAYLAND_DISPLAY=wayland-0
    export XDG_RUNTIME_DIR=/mnt/wslg/runtime-dir
fi
```
