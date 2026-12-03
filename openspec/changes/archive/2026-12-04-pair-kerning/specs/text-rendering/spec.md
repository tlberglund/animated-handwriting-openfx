## ADDED Requirements

### Requirement: Pair kerning adjusts the advance between adjacent glyphs
When `kerning` is enabled and the glyph set has a kerning table, the plugin SHALL add `kerning[left][right]` (cap-height units) to the pen-advance between two glyphs adjacent within a line, giving an advance of `left.width + kerning[left][right] + tracking`. Pairs absent from the table SHALL get no delta. Line widths used for anchoring and alignment SHALL include the kerning deltas.

#### Scenario: Kerned pair is tightened
- **WHEN** the glyph set has `kerning.T.o = -0.185`, `kerning` is enabled, and the text is "To"
- **THEN** "o" starts 0.185 cap-heights further left than it would without kerning

#### Scenario: No kerning across a space
- **WHEN** the text is "T o"
- **THEN** the gap between "T" and "o" is the space advance plus tracking only, with no kerning delta

#### Scenario: No kerning across a missing glyph
- **WHEN** a character with no glyph sits between two glyphs that form a kerned pair
- **THEN** no kerning delta is applied between those two glyphs

#### Scenario: Ligatures kern by their glyph key
- **WHEN** a ligature glyph such as `th` is followed by another glyph and the table has an entry under `kerning["th"]` for that glyph
- **THEN** that delta is applied between the ligature and the following glyph

#### Scenario: Kerning does not cross line breaks
- **WHEN** a line ends with "T" and the next line begins with "o"
- **THEN** no kerning delta is applied, and neither line's width changes

#### Scenario: Kerning disabled restores uniform spacing
- **WHEN** `kerning` is disabled
- **THEN** glyph positions are identical to a render with a glyph set that has no kerning table

#### Scenario: Centered text accounts for kerning
- **WHEN** `hAnchor` is Center and the text contains a kerned pair
- **THEN** the kerned line is centered on `posX_px` using its kerned width
