## MODIFIED Requirements

### Requirement: Bundle packaging target produces installable artifact
The build system SHALL provide a CMake target (`bundle`) that assembles the `.ofx.bundle` directory with the correct platform-specific bundle layout. On macOS, the binary SHALL be placed in `Contents/MacOS/`. On Windows, the binary SHALL be placed in `Contents/Win64/`. On both platforms, `Contents/Resources/tim-hand.json` SHALL be present.

#### Scenario: Bundle target creates correct macOS structure
- **WHEN** the developer runs `cmake --build build --target bundle` on macOS
- **THEN** the output contains `HandwritingFX.ofx.bundle/Contents/MacOS/HandwritingFX.ofx` and `HandwritingFX.ofx.bundle/Contents/Info.plist`

#### Scenario: Bundle target creates correct Windows structure
- **WHEN** the developer runs `cmake --build build --target bundle` on Windows
- **THEN** the output contains `HandwritingFX.ofx.bundle/Contents/Win64/HandwritingFX.ofx`

#### Scenario: Bundle is discoverable by DaVinci Resolve on macOS
- **WHEN** the bundle is copied to `/Library/OFX/Plugins/` and DaVinci Resolve is launched
- **THEN** the plugin appears in the OpenFX effect list without errors in the Resolve log

#### Scenario: Bundle is discoverable by DaVinci Resolve on Windows
- **WHEN** the bundle is copied to `C:\Program Files\Common Files\OFX\Plugins\` and DaVinci Resolve is launched
- **THEN** the plugin appears in the OpenFX effect list without errors
