## Context

`renderHandwriting` lays out each line in two passes: it resolves the line's text into `ResolvedGlyph { capture, width }` entries (ligatures first, then single characters, with spaces and missing glyphs as capture-less 0.35 advances), then sums `width + tracking` for the line width and walks the same list to place glyphs. The kerning format and its semantics come from the playback library's `prepareLayout` (`animated-handwriting/playback/src/layout.ts`), which this plugin should match so a phrase spaces the same in the web player and in Resolve.

## Goals / Non-Goals

**Goals:**
- Match the playback library's kerning semantics: delta added between glyphs adjacent within a word, reset on spaces and missing glyphs, keyed by glyph key (ligature strings included).
- Keep line width, anchoring, alignment, and animation sequencing consistent with the kerned positions.

**Non-Goals:**
- Class-based kerning, automatic kerning from glyph outlines, or editing the table in the plugin.
- Kerning in the diagram plugin (diagrams have no glyph pairs).

## Decisions

**Fold the delta into the previous glyph's advance.** When a glyph is resolved and the previous glyph in the same word is known, `kerning[prev][key]` is added to the previous entry's `width`. Because both the line-width sum and the placement walk already use `width`, kerning flows through anchoring, alignment, and `penX` with no other changes. Alternative considered: a separate `kern` field on `ResolvedGlyph` applied before each glyph. It is equivalent but touches both loops; folding keeps the change in the resolution step.

**Track the previous key per line, reset on space and missing glyph.** `prevKey` is declared inside the per-line loop, so kerning never crosses a `\n`. Spaces and characters without a glyph clear it, matching `prepareLayout`.

**Store the table as `std::map<std::string, std::map<std::string, float>>` on `GlyphSet`.** It mirrors the JSON shape, lookups are two `find` calls, and the table is small (about 110 pairs). An unordered map or a concatenated-key map would also work but buys nothing at this size.

**Kerning on by default, with a boolean parameter to turn it off.** This matches the playback library's `kerning: true` default and gives an escape hatch if a pair looks wrong in a particular shot. It is not animatable in practice, but it uses the standard `paramGetValueAtTime` read like `animate`.

**Format version is not checked.** The loader keys off the presence of `kerning`, not `version`, so a v2 file with a hand-added table works and a v3 file without one behaves like v2.

## Risks / Trade-offs

- [Existing timelines re-render with kerning on, so kerned pairs shift slightly] → Expected and desired. Operators can uncheck Kerning to restore the previous spacing exactly.
- [Kerning and tracking stack, so large negative tracking plus negative kerning can overlap glyphs] → Same as the playback library, where kerning stacks on `letterGap`; operators adjust tracking.
- [Malformed `kerning` entries in a hand-edited file] → Non-object rows and non-numeric values are skipped rather than failing the whole load.
