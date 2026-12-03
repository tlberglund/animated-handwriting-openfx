## 1. Export macro in bundle.cpp

- [ ] 1.1 Replace the two `__attribute__((visibility("default")))` declarations in `src/bundle.cpp` with a platform-conditional macro: `__declspec(dllexport)` when `_WIN32 && _MSC_VER` is defined, `__attribute__((visibility("default")))` otherwise (covering GCC/Clang on macOS and MinGW on Windows)
- [ ] 1.2 Confirm macOS build still passes: `cmake --build build --target bundle`

## 2. Windows bundle-path lookup in glyph_loader.cpp

- [ ] 2.1 Add `#ifdef _WIN32` section to `src/glyph_loader.cpp` that captures the `HMODULE` in a `DllMain` entry point (guarded so it only compiles on Windows)
- [ ] 2.2 Replace the `dladdr`/`dlfcn.h` block in `getBundledGlyphSetPath()` with a platform conditional: on Windows call `GetModuleFileNameA` with the captured module handle and search for `\Win64\` (backslash) in the resulting path; on POSIX keep the existing `dladdr` + `/MacOS/` logic
- [ ] 2.3 Confirm macOS build still passes: `cmake --build build --target bundle`

## 3. CMakeLists.txt platform support

- [ ] 3.1 Wrap the `set(CMAKE_OSX_ARCHITECTURES "arm64;x86_64" ...)` call in `if(APPLE)` so it does not trigger on Windows
- [ ] 3.2 Add a Windows branch to the `bundle` custom target that: creates `Contents/Win64/`, copies the compiled DLL (renamed to `.ofx`) there, and copies `tim-hand.json` to `Contents/Resources/` — matching the macOS Resources step
- [ ] 3.3 Wrap the existing macOS-specific bundle steps (`Contents/MacOS/`, `Info.plist` copy) in `if(APPLE)` so they don't run on Windows
- [ ] 3.4 Confirm macOS build still passes: `cmake --build build --target bundle`

## 4. Build and verify on Windows

- [ ] 4.1 On a Windows machine, configure with Visual Studio generator: `cmake -B build` — confirm configure succeeds with no errors
- [ ] 4.2 Build: `cmake --build build --target bundle` — confirm all six source files compile and the bundle target completes
- [ ] 4.3 Inspect exports: `dumpbin /EXPORTS build\HandwritingFX.dll` — confirm `OfxGetNumberOfPlugins` and `OfxGetPlugin` are listed
- [ ] 4.4 Verify bundle structure: confirm `HandwritingFX.ofx.bundle\Contents\Win64\HandwritingFX.ofx` and `Contents\Resources\tim-hand.json` exist
- [ ] 4.5 Install to `C:\Program Files\Common Files\OFX\Plugins\`, restart Resolve — confirm both plugins appear in Effects Library
- [ ] 4.6 Drop `HandwritingFX` on timeline, confirm text renders with bundled glyph set (no glyphSet path set)
- [ ] 4.7 Optional: repeat 4.1–4.4 with MinGW-w64 generator (`cmake -B build -G "MinGW Makefiles"`)
