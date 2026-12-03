## ADDED Requirements

### Requirement: Plugin exposes a kerning parameter
The plugin SHALL define a boolean parameter named `kerning`, labelled "Kerning", with a default of true. When true, the glyph set's pair kerning table (if any) is applied during layout; when false, glyphs are spaced uniformly using capture widths and `tracking` only.

#### Scenario: Kerning parameter appears in Resolve Inspector
- **WHEN** the HandwritingFX generator is added to a Resolve timeline and the Inspector panel is open
- **THEN** a checkbox labelled "Kerning" is visible

#### Scenario: Kerning defaults to true
- **WHEN** a new instance of the HandwritingFX generator is created
- **THEN** the `kerning` parameter value is true

#### Scenario: Kerning has no effect on a glyph set without a table
- **WHEN** the loaded glyph set has no `kerning` table
- **THEN** output is identical whether `kerning` is true or false
