# Yam and Jam illustration record

Level 1, one new story. Built-in ImageGen generated the four pieces in an isolated art worktree.

Approved story lines:

1. I had a yam.
2. I had jam.
3. I had jam on a yam!

The cover depicts the third line. The comprehension question asks “What was on the yam?” Its answers are Butter, Jam, and Honey. The correct index is 1. The narrator is unnamed, and the illustrations show only the food.

## Visual calibration

Inspected the StorySlider app assets `story_pip_the_pig.jpg`, `story_the_dig.jpg`, `level_1_card.jpg`, and `level_2_card.jpg` side by side at large size and thumbnail size. Used these for line weight, palette, spacing, and card scale. Inspected food treatments in `Stories/The Hot Ham/` and `Stories/Jam on the Pan/`. The object-only generation used written style guidance to avoid bringing the anchors' characters into the art. The targeted revision used the first version of each corresponding asset as its sole reference.

The first pass had near-white backgrounds and hotter warm colors. The second pass corrected the palette and generated transparent fields for white-background export. The final export rendered each cutout onto a 600 × 600 white RGB PNG canvas, retaining its contact shadow and leaving a fully white perimeter.

## Accepted masters

| Asset | Depiction | White field | No scenic backdrop | Tight focal cluster | Minimal cues | Card scale | Calm palette |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `story_yam_and_jam.png` | The two yam pieces share one contact area. The exposed flesh identifies the cooked yam and the berry dollop shows the final story beat. | PASS | PASS | PASS | PASS | PASS | PASS |
| `comp_yam_and_jam_0.png` | A cream-colored square pat reads as butter on the yam slice. | PASS | PASS | PASS | PASS | PASS | PASS |
| `comp_yam_and_jam_1.png` | An opaque berry-colored mound reads as jam on the yam slice. | PASS | PASS | PASS | PASS | PASS | PASS |
| `comp_yam_and_jam_2.png` | A smooth amber ribbon reads as honey on the yam slice. | PASS | PASS | PASS | PASS | PASS | PASS |

All four edges of each final PNG were verified as exact RGB white. The three answer slices use the same framing, soft contact shadow, restrained palette, and scale. The toppings differ in silhouette and color.

## Exact generation prompts

### Cover

Initial output `exec-a38355a9-d069-4078-8e38-d3e591f50875.png`:

```text
Square image for a StorySlider Level 1 early-reader iOS card. Pure flat #FFFFFF fills the field to all four edges; no text, labels, borders, frames, panels, decorative marks, or scenery. Render a single isolated, tightly composed food vignette in clean digital storybook line art, rounded silhouette, softened dark-brown fine contours, low-contrast cel shading, one subtle contact shadow, calm dusty warm tones, matte finish. Keep the entire cluster centered in about 66–75% of the frame width, with generous white margins above and below. No other props, people, faces, anthropomorphism, table, room, plates, jars, spoons, or leaves. Avoid photo texture, 3D, heavy black outlines, neon, and shiny highlights. Cover art for the reading story Yam and Jam (title is context, omit text). Show the ending as one inviting object vignette: one cooked yam cut into two thick pieces with recognizable muted apricot-orange flesh and dusty reddish-brown skin, the larger foreground half topped with a distinct, modest dollop of dark dusty red berry jam, the plain intact cut end of the rear piece visible immediately behind it. The two pieces touch or overlap and are clearly from one yam, pointed ends and subtly tapered tuber shape. Show the jam as textured soft fruit preserve resting over exposed flesh, with a clearly separated mauve-berry hue. A crop-free, gentle high three-quarter view makes both ingredients unmistakable. No butter and no honey.
```

Targeted revision `exec-00ce479f-584f-4bb6-afd7-7cdb228d7a32.png`, accepted as `story_yam_and_jam.png`:

```text
EDIT the attached existing StorySlider art asset, using it as the only edit target. Preserve the current exact food objects, topping shape, angle, arrangement, size, crop, and the gentle contact shadow. Replace the near-white backdrop with truly transparent alpha, edge-to-edge outside the food and tight contact shadow; the final PNG will be placed on a pure white application background. Color-correct the art for the calm early-reader palette: pull back the overwhelming vivid orange and reds by about 20%, make the cooked yam flesh a muted warm apricot, darken and desaturate the reddish skin slightly toward dusty russet, and maintain softened thin dark contours and restrained cel shading. Maintain recognizable differences among the foods at thumbnail size. No new props, background pixels, typography, or embellishments; no changed composition. Square, centered.
```

### Butter

Initial output `exec-2532c988-1962-4490-a384-57930786cd3b.png`:

```text
Square image for a StorySlider Level 1 early-reader iOS card. Pure flat #FFFFFF fills the field to all four edges; no text, labels, borders, frames, panels, decorative marks, or scenery. Render a single isolated, tightly composed food vignette in clean digital storybook line art, rounded silhouette, softened dark-brown fine contours, low-contrast cel shading, one subtle contact shadow, calm dusty warm tones, matte finish. Keep the entire cluster centered in about 66–75% of the frame width, with generous white margins above and below. No other props, people, faces, anthropomorphism, table, room, plates, jars, spoons, or leaves. Avoid photo texture, 3D, heavy black outlines, neon, and shiny highlights. For this answer card use one thick oval cross-cut slice of cooked yam, seen in gentle three-quarter top view, long axis horizontal, dusty red-brown skin with pale muted apricot-orange cooked flesh. The slice's flat oval top is wide and distinct, tapered softly at the sides. Use only one topping, on the center of the yam and supported by the flesh. Keep slice and topping similarly legible at a small card thumbnail size. Topping is one clearly cut, soft pale cream-yellow square pat of butter, corners rounded, standing out from the peach-colored yam. The butter keeps a recognizable block shape. No drizzles and no other food.
```

Targeted revision `exec-ff281dc9-884f-4329-8e95-ca76480e1a1b.png`, accepted as `comp_yam_and_jam_0.png`:

```text
EDIT the attached existing StorySlider art asset, using it as the only edit target. Preserve the current exact food objects, topping shape, angle, arrangement, size, crop, and the gentle contact shadow. Replace the near-white backdrop with truly transparent alpha, edge-to-edge outside the food and tight contact shadow; the final PNG will be placed on a pure white application background. Color-correct the art for the calm early-reader palette: pull back the overwhelming vivid orange and reds by about 20%, make the cooked yam flesh a muted warm apricot, darken and desaturate the reddish skin slightly toward dusty russet, and maintain softened thin dark contours and restrained cel shading. Maintain recognizable differences among the foods at thumbnail size. No new props, background pixels, typography, or embellishments; no changed composition. Square, centered. In particular change the vivid lemon-yellow butter to recognizably pale cream butter.
```

### Jam

Initial output `exec-439af36b-9cd0-4651-8b95-a64a426e484d.png`:

```text
Square image for a StorySlider Level 1 early-reader iOS card. Pure flat #FFFFFF fills the field to all four edges; no text, labels, borders, frames, panels, decorative marks, or scenery. Render a single isolated, tightly composed food vignette in clean digital storybook line art, rounded silhouette, softened dark-brown fine contours, low-contrast cel shading, one subtle contact shadow, calm dusty warm tones, matte finish. Keep the entire cluster centered in about 66–75% of the frame width, with generous white margins above and below. No other props, people, faces, anthropomorphism, table, room, plates, jars, spoons, or leaves. Avoid photo texture, 3D, heavy black outlines, neon, and shiny highlights. For this answer card use one thick oval cross-cut slice of cooked yam, seen in gentle three-quarter top view, long axis horizontal, dusty red-brown skin with pale muted apricot-orange cooked flesh. The slice's flat oval top is wide and distinct, tapered softly at the sides. Use only one topping, on the center of the yam and supported by the flesh. Keep slice and topping similarly legible at a small card thumbnail size. Topping is one mounded teaspoon-sized dollop of dusty raspberry-red jam, with a few subtle berry preserve highlights and calm berry shades. The jam is opaque and visibly lumpy like soft fruit spread, contrasting with smooth orange yam. No other food or topping.
```

Targeted revision `exec-2aafcc07-106a-402c-a0ed-f684df95d426.png`, accepted as `comp_yam_and_jam_1.png`:

```text
EDIT the attached existing StorySlider art asset, using it as the only edit target. Preserve the current exact food objects, topping shape, angle, arrangement, size, crop, and the gentle contact shadow. Replace the near-white backdrop with truly transparent alpha, edge-to-edge outside the food and tight contact shadow; the final PNG will be placed on a pure white application background. Color-correct the art for the calm early-reader palette: pull back the overwhelming vivid orange and reds by about 20%, make the cooked yam flesh a muted warm apricot, darken and desaturate the reddish skin slightly toward dusty russet, and maintain softened thin dark contours and restrained cel shading. Maintain recognizable differences among the foods at thumbnail size. No new props, background pixels, typography, or embellishments; no changed composition. Square, centered.
```

### Honey

Initial output `exec-1ec9ab47-0be3-4a51-ace2-11476843bfb6.png`:

```text
Square image for a StorySlider Level 1 early-reader iOS card. Pure flat #FFFFFF fills the field to all four edges; no text, labels, borders, frames, panels, decorative marks, or scenery. Render a single isolated, tightly composed food vignette in clean digital storybook line art, rounded silhouette, softened dark-brown fine contours, low-contrast cel shading, one subtle contact shadow, calm dusty warm tones, matte finish. Keep the entire cluster centered in about 66–75% of the frame width, with generous white margins above and below. No other props, people, faces, anthropomorphism, table, room, plates, jars, spoons, or leaves. Avoid photo texture, 3D, heavy black outlines, neon, and shiny highlights. For this answer card use one thick oval cross-cut slice of cooked yam, seen in gentle three-quarter top view, long axis horizontal, dusty red-brown skin with pale muted apricot-orange cooked flesh. The slice's flat oval top is wide and distinct, tapered softly at the sides. Use only one topping, on the center of the yam and supported by the flesh. Keep slice and topping similarly legible at a small card thumbnail size. Topping is a small smooth drizzle of warm muted golden amber honey, one continuous loose S-shaped ribbon across the top and a subtle end droplet. Make the honey read as golden liquid, translucent and smoothly flowing, with soft light edges. No other food or topping.
```

Targeted revision `exec-3fb6000b-5308-481a-ac4a-219a59ce68a0.png`, accepted as `comp_yam_and_jam_2.png`:

```text
EDIT the attached existing StorySlider art asset, using it as the only edit target. Preserve the current exact food objects, topping shape, angle, arrangement, size, crop, and the gentle contact shadow. Replace the near-white backdrop with truly transparent alpha, edge-to-edge outside the food and tight contact shadow; the final PNG will be placed on a pure white application background. Color-correct the art for the calm early-reader palette: pull back the overwhelming vivid orange and reds by about 20%, make the cooked yam flesh a muted warm apricot, darken and desaturate the reddish skin slightly toward dusty russet, and maintain softened thin dark contours and restrained cel shading. Maintain recognizable differences among the foods at thumbnail size. No new props, background pixels, typography, or embellishments; no changed composition. Square, centered. Make the ribbon golden amber and slightly deeper than the muted apricot yam flesh so that the honey is easy to distinguish.
```
