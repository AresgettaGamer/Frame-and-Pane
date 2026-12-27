# Frame & Pane

**Frame & Pane** is a Minecraft Bedrock add-on for functional windows in **63 building materials**, with removable clear and colored glass panels.

## Releases

- **v2.0.0 — Compatibility:** keeps the 114 legacy vertical block identifiers from earlier releases. Use it for existing worlds that may still contain those blocks.
- **v2.0.1 — Optimized:** removes those 114 legacy identifiers and their legacy-only script paths. Use it for new worlds or after replacing legacy vertical windows with the current unified windows.

**Migration warning:** Do not use v2.0.1 in a world that still contains legacy vertical windows. Install v2.0.0 first, replace those old blocks, make a world backup, and then switch to v2.0.1. New players can install v2.0.1 directly.

## Features

- 240 block definitions in v2.0.0 and 126 in v2.0.1.
- Normal and four-section window designs with unified vertical layout support.
- Automatic horizontal pairing and synchronized vertical columns.
- Copper Wrench connection modes: automatic, connected without transformation, and independent for sectioned windows; normal windows switch between automatic and independent.
- Clear glass and all 16 stained-glass colors; panels can be installed, replaced and removed, with item returns in Survival.
- 63 frame materials, stonecutter recipes, water detection and finalized collision behavior.
- Seven language files: en_US, en_GB, es_MX, es_ES, fr_FR, de_DE and pt_BR.

## Requirements

Minecraft Bedrock Edition **1.26.70 or newer**. Activate both included packs. No other add-on is required.

## Build and validate

```bash
python tools/validate.py
python tools/build.py
```

The build script creates both v2.0.0 and v2.0.1 packages.

## Credits and license

Created by **AresgettaYT**. Inspired by the window concept of [Aesthetic Windows](https://github.com/Alminoris/AestheticWindows), created by Alminoris and released under CC0 1.0 Universal. Frame & Pane is an independent Bedrock implementation. Licensed under MIT; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
