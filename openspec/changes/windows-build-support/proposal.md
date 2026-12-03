## Why

The plugin currently builds and runs only on macOS. DaVinci Resolve has a large Windows user base, and making the bundle installable on Windows expands the audience without any functional changes to the plugins themselves.

## What Changes

- Replace the POSIX `dlfcn.h`/`dladdr()` bundle-path lookup in `glyph_loader.cpp` with a platform-conditional implementation using `GetModuleFileNameA` and a `DllMain` entry point on Windows
- Replace the GCC/Clang `__attribute__((visibility("default")))` export syntax in `bundle.cpp` with a platform-conditional macro that emits `__declspec(dllexport)` on MSVC/Windows
- Update `CMakeLists.txt` to condition the macOS universal-binary architecture setting, add a Windows bundle packaging target that places the `.ofx` into `Contents/Win64/`, and handle the `.dll`→`.ofx` rename
- Confirm the build succeeds with both MSVC (Visual Studio) and MinGW/GCC toolchains

## Capabilities

### New Capabilities
- `windows-build`: The CMake build system and platform-portability layer needed to produce an installable `HandwritingFX.ofx.bundle` on Windows

### Modified Capabilities
- `openfx-build-scaffold`: The build scaffold now targets two platforms (macOS and Windows) and must produce correct platform-specific bundle layouts on each

## Impact

- `src/glyph_loader.cpp` — replaces `dlfcn.h` with Win32 API on Windows
- `src/bundle.cpp` — export macro becomes platform-conditional
- `CMakeLists.txt` — platform-conditional architecture flags and bundle packaging
- No changes to `renderer.cpp`, `*_plugin.cpp`, `diagram_loader.cpp`, or any headers
- Adds a build-time dependency on the Win32 SDK when targeting Windows (already present in any standard Windows C++ toolchain)
