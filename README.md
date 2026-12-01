# ShaktrisClient

An SDL2 Tetris client with a plugin-based game-mode system. It loads `.tetris` mode plugins so different game implementations can share the same client, menus, input, rendering, and audio infrastructure.

## Build

Use CMake 3.16+, a C++20 compiler and standard library, and development packages providing SDL2, SDL2_image, SDL2_ttf, and SDL2_mixer CMake targets.

```sh
git clone https://github.com/shakkar23/ShaktrisClient.git
cd ShaktrisClient
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

The default options are `PLATFORM_NAME=SDL2` and `EXECUTABLE_TYPE=Simple`. CMake builds the `Client` executable, the shared `Registry` library, and plugins found under `ShakTris/Plugins/ExternalPlugins/`.

## Run

With a single-configuration generator:

```sh
cd build/bin
./Client
```

On Windows use `Client.exe`. Multi-configuration generators may add configuration subdirectories; retain the relative placement of assets and plugins when running.

CMake copies `Asset/` to `build/bin/` and directs mode plugins to `build/bin/plugins/`. Keep the runtime assets, registry library, SDL runtime libraries, and mode plugins available to the client. On Windows, the loader searches for `plugins/` beside the executable. On Linux, it searches `bin/plugins/` under XDG data directories rather than beside the executable; install the plugins there or adjust `getPath()` in `ShakTris/Plugins/PluginManager.cpp` for a local build.

## Mode plugins

The client uses dynamically loaded `.tetris` files for modes. The included `Tetris_example` and `test` plugin directories show the build layout. Add a directory with a `CMakeLists.txt` under `ShakTris/Plugins/ExternalPlugins/` and follow those examples; `plugin-helper.cmake` discovers directories when CMake configures.

## Layout

| Location | Purpose |
| --- | --- |
| `Platform/SDL2/` | SDL2 engine, menus, rendering, and audio |
| `Platform/Util/` | Binary/build helpers |
| `ShakTris/Input/` | Shared input handling |
| `ShakTris/Plugins/` | Plugin interfaces, registry, loader, and examples |
| `Asset/` | Runtime artwork, fonts, and other assets |

## Credits

Thanks to nightmareci for the SDL2 compilation structure, especially AddBinary and ExecutableTypeSimple, and to NonJohns and Grrawesomeness for the artwork.
