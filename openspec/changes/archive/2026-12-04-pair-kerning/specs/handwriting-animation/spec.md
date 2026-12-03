## ADDED Requirements

### Requirement: Plugin loads an optional pair kerning table
When the glyph set JSON contains a top-level `kerning` object, the plugin SHALL load it as a pair kerning table where `kerning[left][right]` is a numeric spacing delta in cap-height units. Keys SHALL use the same character or ligature strings as `glyphs`. Non-numeric entries SHALL be ignored. A glyph set without a `kerning` object SHALL load and render exactly as before.

#### Scenario: v3 glyph set with kerning loads its pairs
- **WHEN** the loaded glyph set contains `"kerning": {"V": {"A": -0.14}}`
- **THEN** the pair V→A has a kerning delta of −0.14 cap-heights

#### Scenario: Glyph set without kerning loads unchanged
- **WHEN** the loaded glyph set has no `kerning` field
- **THEN** the glyph set loads successfully and no pair receives a kerning delta
