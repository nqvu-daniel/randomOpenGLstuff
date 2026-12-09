# OpenGL Learning Projects

A C++ playground for learning OpenGL and experimenting with rendering. The main project uses GLFW for the window, glad to load OpenGL, and Dear ImGui for controls. The source explores shaders, textures, and batched drawing.

## Build on Apple Silicon macOS

Install CMake and the Apple Command Line Tools, then run the CMake commands from the repository root.

```bash
cmake -S fastLearningOpengl -B build -DCMAKE_C_COMPILER=/usr/bin/clang -DCMAKE_CXX_COMPILER=/usr/bin/clang++
cmake --build build --parallel
```

These commands built an arm64 executable at `build/app`. The build copies the runtime assets into `build/res/`. The compiled app looks for GLFW at the Homebrew path `/opt/homebrew/opt/glfw/lib/libglfw.3.dylib`. Launching it on this setup requires Homebrew GLFW. The interactive window was not tested for this README.

The CMake project also includes a Linux configuration using X11 and GLFW. The Linux build was not rerun.

## Source and credits

- [`fastLearningOpengl/src/`](fastLearningOpengl/src) contains the C++ source and vendored libraries.
- [`fastLearningOpengl/res/`](fastLearningOpengl/res) contains shaders and textures.
- The project code is MIT-licensed, as stated in the original README. Third-party libraries keep their own licenses, including [GLFW](https://www.glfw.org/license.html) and [glad](https://github.com/Dav1dde/glad).

## Attribution

This repository was built while following The Cherno's OpenGL tutorial series; the commit history tracks the episodes. The tutorial's design (renderer, vertex array and buffer abstractions) is the learning reference, and the experiments built on top of it are my own. Vendored libraries (GLFW, glad, GLM, Dear ImGui, stb_image) keep their own licenses.
