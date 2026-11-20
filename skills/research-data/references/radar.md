# Radar profile

Extra rules when the output is a radar: items placed on rings or by distance
from the center, sliced by category, with bubble size and a secondary mark.
These rules add to the main skill; where they set a tighter limit, they win.

## Size and balance

- 30 to 190 items. Under 30, the radar looks empty. Over about 150, labels collide.
- 4 to 8 categories, one slice each. For technology radars a good default is hardware, software, applications, ethics and security.
- No category under 10% or over 40% of the items.
- Each category has a color and a position. The position sets the order of the slices.

## Fields and visuals

On most radars the position of a field decides how it is drawn:

| Position | Visual | Good fit |
|---|---|---|
| 1st | distance from the center | the field with the most spread and a clear direction: readiness, time to effect |
| 2nd | bubble size | magnitude: impact, severity |
| 3rd | bar or secondary mark | an amount: investment, intensity, confidence |

- Set each field's domain explicitly. A domain derived from the data moves when the data moves.
- The first field uses at least 4 distinct values. Fewer, and the radar collapses into rings.
- Many radar tools draw a missing value as the lowest value without a warning. Do not publish an item with a null on any drawn field.
- `references/scales.md` has the default readiness, impact and investment scales.

## Texts

- Titles: 1 to 4 words, under 30 characters. Radars draw titles in full, and long titles crowd the chart.
- The intro explains each visual: "Distance from the center shows readiness. Items near the center are closest to everyday use." Then what the scale means, low to high.
- Some radar intro renderers show only headings, lists and bold. Keep links out of the intro.

## Images

- One image per item, or none for all. A radar with images for half the items looks broken.
- No text, logos or interface screenshots in images. No placeholders stored as images.
- Abstract items (ethics, governance) need an image too. They are the ones most often missing.
- For generated images, store the model and the prompt with the file.

## Gate additions

- [ ] 30 to 190 items; 4 to 8 categories; each category 10% to 40%.
- [ ] Every category has a color and a position.
- [ ] No null on a drawn field; first field uses at least 4 values; domains set.
- [ ] Titles under 30 characters.
- [ ] Intro explains each visual.
- [ ] Images complete, or none.
