## ADDED Requirements

### Requirement: CMake build succeeds on Windows with MSVC and MinGW
The CMake project SHALL configure and build successfully on Windows using Visual Studio 2019 or later (MSVC) and using MinGW-w64 GCC 11 or later. The macOS `CMAKE_OSX_ARCHITECTURES` setting SHALL be conditioned to apply only on Apple platforms and SHALL NOT cause errors or warnings on Windows.

#### Scenario: MSVC clean build succeeds
- **WHEN** the developer runs `cmake -B build` and `cmake --build build --target bundle` on Windows with a Visual Studio generator
- **THEN** all source files compile without errors and the bundle target completes

#### Scenario: MinGW clean build succeeds
- **WHEN** the developer runs `cmake -B build -G "MinGW Makefiles"` and `cmake --build build --target bundle` on Windows
- **THEN** all source files compile without errors and the bundle target completes

### Requirement: Bundle uses the Win64 layout
On Windows, the `bundle` CMake target SHALL produce `HandwritingFX.ofx.bundle/Contents/Win64/HandwritingFX.ofx`. The bundled default glyph set SHALL be placed at `HandwritingFX.ofx.bundle/Contents/Resources/tim-hand.json`, matching the macOS layout for the Resources directory.

#### Scenario: Bundle target creates correct Windows structure
- **WHEN** the developer runs `cmake --build build --target bundle` on Windows
- **THEN** the output contains `HandwritingFX.ofx.bundle/Contents/Win64/HandwritingFX.ofx` and `HandwritingFX.ofx.bundle/Contents/Resources/tim-hand.json`

#### Scenario: Bundle is discoverable by DaVinci Resolve on Windows
- **WHEN** the bundle is copied to `C:\Program Files\Common Files\OFX\Plugins\` and DaVinci Resolve is launched
- **THEN** both plugins appear in the OpenFX effects list without errors

### Requirement: OFX entry points are exported on Windows
On Windows with MSVC, the OFX entry points (`OfxGetNumberOfPlugins`, `OfxGetPlugin`) SHALL be declared with `__declspec(dllexport)` so they appear as exported symbols in the compiled DLL. On Windows with MinGW, the existing `__attribute__((visibility("default")))` syntax SHALL be used.

#### Scenario: Entry points visible in compiled binary on Windows
- **WHEN** the compiled `HandwritingFX.ofx` is inspected with `dumpbin /EXPORTS` (MSVC) or `nm -g` (MinGW)
- **THEN** `OfxGetNumberOfPlugins` and `OfxGetPlugin` appear as exported symbols

### Requirement: Bundled glyph set is locatable at runtime on Windows
On Windows, the plugin SHALL locate the bundled `tim-hand.json` at runtime by calling `GetModuleFileNameA` to obtain the path of the loaded DLL, then navigating from `Contents\Win64\` up to `Contents\Resources\tim-hand.json`. The `DllMain` entry point SHALL capture the `HMODULE` needed for this lookup.

#### Scenario: Default glyph set loads when no glyphSet path is specified
- **WHEN** a `HandwritingFX` instance is created on Windows with the `glyphSet` parameter empty
- **THEN** the plugin loads glyphs from the bundled `tim-hand.json` and renders text normally
