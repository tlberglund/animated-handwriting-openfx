## Context

The plugin bundle is currently macOS-only. Three specific points prevent it from building on Windows:

1. `glyph_loader.cpp` uses `<dlfcn.h>` and `dladdr()` — POSIX APIs absent on Windows — to locate the `.dylib` at runtime and navigate to `../Resources/tim-hand.json`
2. `bundle.cpp` uses `__attribute__((visibility("default")))` — a GCC/Clang extension — to mark the OFX entry points as exported symbols
3. `CMakeLists.txt` hardcodes macOS-isms: `CMAKE_OSX_ARCHITECTURES`, and a bundle packaging target that copies the binary into `Contents/MacOS/`

Everything else — the renderer, both plugins, the diagram loader, all headers — is standard C++17 with no platform-specific code.

## Goals / Non-Goals

**Goals:**
- Build successfully on Windows with Visual Studio 2019+ (MSVC) and with MinGW-w64 GCC
- Produce a correctly structured `HandwritingFX.ofx.bundle/Contents/Win64/HandwritingFX.ofx` that DaVinci Resolve discovers and loads
- Bundled default glyph set (`tim-hand.json`) remains functional on Windows
- macOS build is completely unchanged

**Non-Goals:**
- Linux support
- Cross-compilation from macOS to Windows
- CI/CD pipeline for Windows builds
- Code-signing the Windows `.ofx`

## Decisions

### 1. DllMain + GetModuleFileNameA for bundle-path discovery on Windows

`dladdr()` answers "where on disk is the shared object that contains this function?" Windows has no direct equivalent, but `GetModuleFileNameA(hModule, ...)` does the same thing when called with the `HMODULE` received by `DllMain`. The approach:

- Add a `DllMain` in `glyph_loader.cpp` (guarded by `#ifdef _WIN32`) that captures the module handle into a static variable
- Replace the `dladdr` block with a `GetModuleFileNameA` call using that handle
- Replace the `/MacOS/` search with `/Win64/` in the path navigation

**Alternative considered:** Hardcode the path or look it up in the registry. Rejected — `DllMain`/`GetModuleFileNameA` is the idiomatic Win32 approach and requires no installer or user configuration.

**Alternative considered:** Make the bundled default opt-out on Windows (skip the lookup entirely). This would work but degrades the out-of-box experience unnecessarily.

### 2. Export macro over a .def file

A `__declspec(dllexport)` macro is the simplest way to make symbols visible in MSVC. A `.def` file would also work but adds a separate file to maintain. A `cmake_windows_export_all_symbols` CMake option would export everything, which is broader than needed.

The macro in `bundle.cpp`:

```cpp
#if defined(_WIN32) && defined(_MSC_VER)
  #define OFX_EXPORT extern "C" __declspec(dllexport)
#else
  #define OFX_EXPORT extern "C" __attribute__((visibility("default")))
#endif
```

This covers MSVC on Windows and GCC/Clang everywhere else (including MinGW on Windows, which accepts the GCC attribute).

### 3. Single CMakeLists.txt with platform conditionals

One file with `if(WIN32)` / `if(APPLE)` branches is cleaner than separate CMake files or toolchain files. The bundle target becomes a small platform-conditional block.

On Windows, CMake produces `HandwritingFX.dll`; the bundle target renames/copies it to `Contents/Win64/HandwritingFX.ofx`.

### 4. Support both MSVC and MinGW

Targeting both toolchains costs nothing — the only MSVC-specific piece is the `__declspec` macro, and the `#if defined(_WIN32) && defined(_MSC_VER)` guard handles it. MinGW users get the GCC path through `bundle.cpp` and the Win32 API path through `glyph_loader.cpp` (which compiles fine with MinGW's `<windows.h>`).

## Risks / Trade-offs

**Windows path separators in the bundle-path string** → `GetModuleFileNameA` returns backslash-separated paths on Windows; the `rfind("/Win64/")` will fail. Mitigation: also check `rfind("\\Win64\\")` or normalize backslashes to forward slashes before the search. The CMake bundle target can use forward slashes (CMake normalizes them), but the runtime path returned by the Win32 API will use backslashes.

**MSVC runtime library mismatch** → If Resolve is built with `/MD` (dynamic CRT) and the plugin uses `/MT` (static CRT), there can be heap allocation mismatches. Mitigation: use CMake's default `/MD` (dynamic CRT) which matches Resolve's expected ABI. Do not override `CMAKE_MSVC_RUNTIME_LIBRARY`.

**Testing requires a Windows machine** → There's no practical way to verify the plugin loads in Resolve without a real Windows environment. Cross-building to confirm compilation is achievable but not sufficient.

## Open Questions

- Does the user have a Windows machine or VM available for testing?
- Should the `bundle` CMake target on Windows also copy `tim-hand.json` into `Contents/Resources/` (same as macOS)? Almost certainly yes — same logic applies.
