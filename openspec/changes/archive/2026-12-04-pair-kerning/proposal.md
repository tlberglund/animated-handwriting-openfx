## Why

Glyph sets exported in format v3 by the capture tool (`animated-handwriting` v0.4.0) carry a pair kerning table, and the bundled `tim-hand.json` is now a v3 export with 110 kerning pairs. Without kerning support the plugin spaces every pair uniformly, so pairs like "To", "VA", and "1 1" look loose or crowded compared to the same text rendered by the playback library.

## What Changes

- The glyph set loader reads the optional top-level `kerning` object, where `kerning[left][right]` is a spacing delta in cap-height units. Glyph sets without the object load as before.
- Text layout adds `kerning[left][right]` to the advance between two glyphs that are adjacent in the text. Kerning never applies across a space or across a character with no glyph. Ligature keys (e.g. `th`) are looked up by their glyph key, matching the playback library.
- Line widths include kerning, so anchoring and line alignment stay consistent.
- New boolean parameter `kerning` ("Kerning"), default on, lets the operator disable the table and fall back to uniform spacing.
- The bundled `tim-hand.json` is updated to the v3 export with kerning.

## Capabilities

### New Capabilities

### Modified Capabilities
- `handwriting-animation`: glyph set loading now reads the optional `kerning` table
- `text-rendering`: glyph pen-advance now includes the pair kerning delta for adjacent glyphs
- `plugin-parameters`: adds the `kerning` boolean parameter

## Impact

- `src/glyph_model.h`: `GlyphSet` gains a `kerning` map
- `src/glyph_loader.cpp`: parses the `kerning` object
- `src/renderer.cpp` / `src/renderer.h`: `renderHandwriting` takes a `kerningEnabled` flag and applies kerning during line resolution
- `src/handwriting_plugin.cpp`: defines and reads the `kerning` parameter
- `assets/tim-hand.json`: replaced with the v3 export
- No new dependencies. Existing projects get kerning on by default, so saved text with kerned pairs will shift slightly when re-rendered.
