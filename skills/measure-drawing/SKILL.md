---
name: measure-drawing
description: Measure, count, calibrate or correct measurements on a drawing in Meysure. Use when the user asks to measure or count something on a plan, set a page's scale, or change saved measurements, or asks how many or how much of something that is not measured yet.
---

# Measure a drawing

Never give a count or size by eye as the answer. Decide what the user wants first:

- **"Count the doors", "measure this room":** add measurements to the drawing, then report the saved values.
- **"How many did I measure?", "total area?":** read saved measurements only, and add nothing.
- **"How many doors are there?":** report the saved count. If there is none, say so and offer to measure.

When asked to count or measure, the job is not done until the measurements are saved on the drawing. If you cannot add them, say why instead of giving a number. If the tools to add them are missing or return `WRITE_DISABLED`, ask the user to allow **Edit measurements** when connecting Claude and turn it on in Meysure's **MCP** menu.

1. **Look first.** Find the page and what is already measured on it. Ask only if the page or what to include is unclear.
2. **Calibrate if needed.** Counts need no scale. Otherwise call `calibrate_page` without points first, before asking the user about gridlines or distances. If it fails or the scale is wrong, use one clearly printed dimension, such as the spacing between two gridlines. If you cannot read one, ask the user which gridlines to use and the distance between them. Never guess. If the scale is uncertain, ask the user to check it.
3. **Zoom in.** Take points from cropped previews, not the full page.
4. **Propose in batches.** Ask the user to keep the Meysure tab in view, since reviews expire after 45 seconds. For many changes, mention once that **Auto**, beside the MCP button, skips edit reviews. Match existing names, groups and colors.
5. **Check.** Preview again with `includeMeasurements: true` and fix anything missed, repeated or off, even with Auto on.
6. **Report** the saved values, and anything skipped or assumed.

If a change is declined, ask before trying again. Delete only what the user asked to delete or a mistake you just added.
