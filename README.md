# Edna Engine

Edna Engine is a C++20/Vulkan rendering engine and sandbox for real-time raytracing and compute-based rendering experiments. It loads YAML-defined scenes and configurations, renders through a configurable renderer stack, and provides an ImGui-based interface for inspecting and tweaking runs.

## Feature Overview

- **Vulkan-based renderer** built on Vulkan 1.3 with a modular renderer stack.
- **Hardware raytracing support** (raytracing renderer/pipeline integration, optional per run mode).
- **Multiple run modes** via CLI:
  - default/offline rendering mode
  - `--ref` reference rendering
  - `--benchmark` benchmark run 
  - `--compute` compute-only renderer stack (no scene/raytracing required)
- **Scene system** with YAML scene/config loading, scene graph nodes/components, camera and light setup, and material/mesh assignment.
- **Resource management** for meshes/textures/materials.
- **Configurable rendering options** through YAML config files (e.g. scene selection, recursion depth, material/render settings).
- **ImGui UI** for runtime controls/inspection (options, hierarchy/inspector windows).
- **Shader build pipeline** integrated into Meson (GLSL -> SPIR-V headers/sources generated during build.

## Build and Run

### Dependencies

#### Nix
A development shell is provided:

```bash
nix develop
```

#### Linux (manual)
Install system dependencies (package names may vary by distro). At minimum you will need:

- C++20 compiler toolchain
- Meson + Ninja
- Python 3
- CMake (used for glslang fallback when `glslangValidator` is not installed)
- Vulkan SDK/runtime components (Vulkan headers/loader, validation layers/tools as needed)
- `glslangValidator` (or let Meson build glslang via the provided subproject fallback)
- `glfw3` (>= 3.4)
- `glm`
- `assimp`
- `yaml-cpp`
- OpenMP
- `pkg-config`

The project also uses dependencies that Meson can resolve/fallback for (e.g. `imgui`, `stb`, `glm`, `glfw`, logging dependency) depending on your setup.

Example (Ubuntu/Debian, partial list):

```bash
sudo apt install \
  build-essential meson ninja-build cmake python3 pkg-config \
  libvulkan-dev vulkan-tools vulkan-validationlayers-dev glslang-tools \
  libglfw3-dev libglm-dev libassimp-dev libyaml-cpp-dev libomp-dev
```

### Build

```bash
meson setup build
meson compile -C build
```

This produces the `Edna-Engine` executable in the build directory.

### Run

Run the engine with a resources directory and a config file:

```bash
./build/Edna-Engine --resources ./resources --config ./resources/configs/config.yaml
```
> show CLI help with the `--help` flag
