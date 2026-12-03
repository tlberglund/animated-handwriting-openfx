## 1. Glyph set loading

- [x] 1.1 Add a `kerning` map to `GlyphSet` in `src/glyph_model.h` and verify the project builds
- [x] 1.2 Parse the optional top-level `kerning` object in `src/glyph_loader.cpp`, skipping non-object rows and non-numeric values; verify with a scratch harness that `animated-handwriting/demo/hand.json` loads 110 pairs (V→A = −0.140)
- [x] 1.3 Replace `assets/tim-hand.json` with the v3 export and verify the loader reports 129 glyphs and 110 pairs, and that the built bundle's `Resources/tim-hand.json` matches byte-for-byte

## 2. Layout

- [x] 2.1 Add a `kerningEnabled` argument to `renderHandwriting` (`src/renderer.h`, `src/renderer.cpp`) and verify the project builds
- [x] 2.2 Track the previous glyph key per line in `renderHandwriting`, reset it on spaces and missing glyphs, and fold `kerning[prev][key]` into the previous glyph's advance; verify by code review against `prepareLayout` in `animated-handwriting/playback/src/layout.ts`

## 3. Parameter and docs

- [x] 3.1 Define the `kerning` boolean parameter (label "Kerning", default true) next to Tracking in `src/handwriting_plugin.cpp`, read it at render time, and pass it to `renderHandwriting`; verify the bundle builds
- [x] 3.2 Add a Kerning row to the HandwritingFX parameter table in `README.md` and note that glyph sets may carry an optional kerning table; verify the table renders correctly in a Markdown preview

## 4. Integration check

- [x] 4.1 Install the bundle, render "To VAV 1171" in Resolve with Kerning on and off, and verify kerned pairs tighten when on, nothing changes across the spaces, and centered text stays centered

## Workflow follow-up

- Archive the change with `/opsx:archive` once the Resolve check passes.
