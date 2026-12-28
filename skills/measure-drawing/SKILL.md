---
name: measure-drawing
description: Measure, count, calibrate or correct measurements on a drawing in Meysure. Use when the user asks to measure or count something on a plan, set a page's scale, or change saved measurements.
---

# Measure a drawing

1. **Look first.** Find the page and what is already measured on it. Ask only if the page or what to include is unclear.
2. **Calibrate if needed.** Counts need no scale. Otherwise try `calibrate_page` without points first. If it fails, use one printed dimension, never a guess. If the scale is uncertain, ask the user to check it.
3. **Zoom in.** Take points from cropped previews, not the full page.
4. **Propose in batches.** Ask the user to keep the Meysure tab in view, since reviews expire after 45 seconds. For many changes, mention once that **Auto**, beside the MCP button, skips edit reviews. Match existing names, groups and colors.
5. **Check.** Preview again with `includeMeasurements: true` and fix anything missed, repeated or off, even with Auto on.
6. **Report** the saved values, and anything skipped or assumed.

If a change is declined, ask before trying again. Delete only what the user asked to delete or a mistake you just added.
