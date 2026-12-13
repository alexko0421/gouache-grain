---
name: gouache-grain
description: A hand-painted gouache illustration style 「颗粒水粉」 with three named modes — 小插画 (spot illustration, like the double-skin milk), 杂志 (magazine table spread, like the dim sum table) and 海报 (poster with figures and motion blur, like the office workers in Zhujiang New Town). Oil-pastel edges, film grain, cream paper with one cool and one warm. Use whenever the user asks for an illustration, cover, poster, spot illustration, slide image or any generated picture "in this style", 「呢种风格」, 「颗粒水粉」, 「小插画」, 「杂志」, 「海报」, 「双皮奶嗰种」, 「饮茶枱嗰种」, or asks for images with a warm hand-made feel. Covers making images only, not UI.
---

# 颗粒水粉 gouache-grain

Three modes. Each mode is one sample image and the exact prompt that made it. The user's request changes only the subject; it never changes the look.

| Mode | Sample | Looks like |
|---|---|---|
| **小插画** (default) | `references/samples/sparse-double-skin-milk.jpg` | 1–7 small things on mostly empty paper, oil-pastel edges, textured strokes on every surface, no blur |
| **杂志** | `references/samples/spread-guangzhou-table.jpg` | a table crowded with different dishes, about 60° from above, food in its natural colors, edges dissolving into blur |
| **海报** | `references/samples/poster-cbd-walkers.jpg` | 3–7 figures on one ground plane passing a corner of a building, the nearest sharp, the rest in motion blur, long flat shadows |

Why modes: the author likes all three looks, but when one skill blended them and picked the look from "where the image is used", a new request kept landing in the wrong look (a street scene turned into a retro poster). Each mode now has a fixed prompt, so the look stays put.

## 1. Pick the mode

- The user names a mode (小插画 / 杂志 / 海报, or 双皮奶 / 饮茶枱 / 珠江新城返工嗰种) → use it.
- No mode named → 小插画. Say in one line which mode you used, so the user can ask for another.
- Never mix modes in one image.

## 2. Fill the slots, change nothing else

Copy the mode's template from step 3 word for word. Replace only the `{slots}`.

Never add words about look, color or angle that the template does not have: no "pale", "pastel", "light", "simplified", "naive", "angled", "detailed". If the user asks for a different look, tell them which mode gives it, or ask. Why: tested, every added look word moved the image out of the style — "pale tints" washed the colors out, "simplified naive shapes" turned textured surfaces into flat blocks, and the author rejected both.

Pick one cool and one warm for the `{cool}` and `{warm}` slots. Put the subject's own color in one of them and the container or ground in the other.

| Cool | Hex | Warm | Hex |
|---|---|---|---|
| dusty blue | `#A1B8CD` | vermilion | `#C43A12` |
| sage green | `#88A27A` | honey orange | `#F09A28` |
| grey teal | `#7DA19B` | rose terracotta | `#B0504C` |

## 3. Templates

Prompts go in English.

### 小插画

`{viewpoint}`: food and objects → `top-down, objects floating with no ground`; buildings and stalls → `straight-on from the front, floating with no ground`.

Size: about half the canvas. Why: the limit was a third, and the author kept preferring renders that broke it — 东山, and a wonton noodle bowl at about half the canvas where the shrimp shows through the skin and the broth reads as liquid. At a third, the same bowl was too far away to see the broth; the bigger bowl looked richer and more comfortable.

In `{subject}`, name 2–4 parts that have their own surface texture: a material (red brick, carved stone, bamboo, woven rattan, wooden shutters) or a small piece (an iron gate, a bicycle, a spoon, a basket). Never describe the subject only by its outline ("a tall twisted tower", "white sail canopies"). Why: tested on five Guangzhou landmarks with the same template, the one whose subject named red brick, an iron gate, a balcony and a bicycle (东山) came out full of detail and was the author's favorite; the ones named only by shape (Canton Tower, Haixinsha) came out thin. Name materials and parts, never look words.

```
A hand-painted gouache illustration of {subject: what and how many, e.g. "two small porcelain bowls of Cantonese double-skin milk pudding, one topped with red beans, and a porcelain spoon"}, 3 to 7 objects floating on empty paper, covering about half of the canvas.
Viewpoint: {viewpoint}.
Palette strictly limited to: warm cream paper (#F4F0E8), {cool name} ({cool hex}), {warm name} ({warm hex}), dark brown (#6E3A24). No black, no pure white areas, no other hues.
Opaque gouache with visible directional brush strokes and flat color fills. No outlines, not even on glass: transparent things are shown by color shifts and white highlight strokes. Edges dry and broken like oil pastel.
Bare paper background: no ground, no scenery.
Fine film grain and paper texture over the whole image, including blurred areas.
Everything in focus, no blur.
Flat diffuse light. Highlights are a few short white dry-brush strokes. Shadows are flat darker shapes, no soft gradients.
{people only: "Figures painted like objects: faces are flat shapes with two to four strokes for features, no detailed eyes, no realistic portrait. Adult proportions. Not a children's book, not cute."}
No text, no letters, no logos, no border.
Aspect ratio {4:3 unless the user asks otherwise}.
```

### 杂志

```
A hand-painted gouache illustration of {scene, e.g. "a Guangzhou morning breakfast table"}, a table crowded with different dishes: {6 to 12 items}, each appearing once or twice, with chopsticks, cups and spoons between them, filling the frame edge to edge.
Viewpoint: steep overhead view, about 60 degrees, so teapots and steamers show a little of their sides.
Palette strictly limited to: warm cream paper (#E8DFD0), {cool name} ({cool hex}), {warm name} ({warm hex}), dark brown (#6E3A24). Plates, cups, the table and the ground use only these colors; the food keeps its natural colors, painted muted and chalky. No black, no pure white areas.
Opaque gouache with visible directional brush strokes and flat color fills. No outlines, not even on glass: transparent things are shown by color shifts and white highlight strokes. Edges dry and broken like oil pastel.
Staggered overlapping arrangement, sizes vary slightly, never in rows or a grid.
One ground plane only, seen from above: no sky, no horizon, no sun, no distant scenery.
Fine film grain and paper texture over the whole image, including blurred areas.
Shallow depth of field: the center is sharp, everything touching the frame edge dissolves into soft blur.
Flat diffuse light. Highlights are a few short white dry-brush strokes. Shadows are flat darker shapes, no soft gradients.
No text, no letters, no logos, no border.
Aspect ratio {4:5 unless the user asks otherwise}.
```

Filling `{6 to 12 items}`: at most 3 items carry pattern or ornament (patterned porcelain, embroidery, carving, beads, fur). Every other item has a plain surface: food, bamboo, plain clay, wood, cloth, paper. Split the big items between the cool and the warm, so neither one covers more than about half the picture. Why: the dim sum table looked calm because buns, dumplings and steamers are plain and the pattern sits only on the plates. The Guangzhou culture table used ten ornate items, nearly all red, and the author found it beautiful but too busy (乱). The 小插画 rule about naming textured parts does not apply here: on a crowded table, detail on every item turns into noise.

For a non-food theme (local culture, a hobby, a city), paint one moment, not a collection:
- One hero: the single strongest symbol of the theme. Plus 1 or 2 companions that would really sit next to it at that same moment (lion dance head → its drum and sticks, scraps of red firecracker paper). Never add a symbol from another occasion just because it also says the theme.
- Replace "a table crowded with different dishes: {6 to 12 items}, each appearing once or twice, with chopsticks, cups and spoons between them, filling the frame edge to edge." with "one moment on a table: {hero} as the clear main subject in the middle distance, with {companions}, one of them overlapping the near edge of the frame; about a third of the table is left bare." Replace "plates, cups, the table" with "the table and the ground", "the food" with "the objects", and "teapots and steamers" with the hero.
- Why: tested with ten, eight and five Guangzhou symbols (lion head, kapok, Guangcai plate, fan, lychees). Each round was less crowded, but the author still found it strange and airless: things from different occasions placed side by side, all the same distance from the eye, no bare table. Restraint is choosing one story; the near companion and the bare table give the layering and the air.

### 海报

```
A hand-painted gouache illustration of {figures and place, e.g. "office workers walking across the granite paving of Huacheng Square in Zhujiang New Town, Guangzhou, past the edge of the dark faceted Guangzhou Opera House"}, 3 to 7 of them, one clearly nearest, the nearest shown whole and under half the image height, with open ground around it.
Viewpoint: looking down at 30 to 45 degrees, so no horizon shows.
Palette strictly limited to: warm cream paper (#E8DFD0), {cool name} ({cool hex}), {warm name} ({warm hex}), dark brown (#6E3A24). No black, no pure white areas, no other hues.
Opaque gouache with visible directional brush strokes and flat color fills. No outlines, not even on glass: transparent things are shown by color shifts and white highlight strokes. Edges dry and broken like oil pastel.
Staggered overlapping arrangement, sizes vary slightly, never in rows or a grid.
One ground plane only, seen from above: no sky, no horizon, no sun, no distant scenery.
Fine film grain and paper texture over the whole image, including blurred areas.
The nearest one is sharp; those behind are heavily blurred with slight motion blur in one direction.
Flat diffuse light. Highlights are a few short white dry-brush strokes. Shadows are flat darker shapes, no soft gradients.
Figures painted like objects: faces are flat shapes with two to four strokes for features, no detailed eyes, no realistic portrait. Adult proportions. Not a children's book, not cute.
No text, no letters, no logos, no border.
Aspect ratio {4:5 unless the user asks otherwise}.
```

In `{figures and place}`, name one large building or object the figures walk past, so a corner of it cuts into the frame (e.g. "office workers walking across Huacheng Square, past the edge of the Guangzhou Opera House"). Why: a render of men with birdcages on a bare pavement was called ugly — tiny figures adrift on a wide empty floor with nothing to hold the picture. The same template with the Opera House corner cutting in, and the figures passing it, was liked and became the sample.

The no-horizon and height sentences are required. Why: tested, without "no sky, no horizon" the runners got sky, sun, hills and a town three times and turned into a travel postcard; without the height limit in the sentence itself, the nearest runner filled ~90% of the frame twice.

## 4. Render

If you have an image generation tool yourself (for example inside Codex), call it with the filled prompt and save the result. Otherwise:

```bash
cd <output dir> && codex exec --skip-git-repo-check -s workspace-write -c model_reasoning_effort=low - <<'EOF'
Use the image generation tool to create the image below and save it as <name>.png in the current directory.
<filled prompt>
EOF
```

Run in the background (1–2 min); variants in parallel, one directory each. Never pass `references/sources/*` to `-i`: the generator copies subject and composition, not just style.

## 5. Check — put it next to the mode's sample

Fail it if it does not look like the same hand as the sample: stroke size, surface texture, color strength, amount of empty paper (小插画) or crowding (杂志). Also fail on:

1. Outlines, including a drawn rim on glass or porcelain.
2. Smooth vector or airbrushed fills; no brush direction visible.
3. Grain missing.
4. More than one cool or one warm family (杂志: judge plates, table and ground only; food is exempt).
5. 小插画: objects over about half the canvas, so the free paper margin is gone, or any blur. 杂志 food table: fewer than 6 different items. 杂志 non-food: more than 3 items, or items from different moments. 海报: nearest figure over half the frame height, no blur behind, or no building or large object cutting into the frame.
6. Cute picture-book faces or realistic portraits.
7. Letters, logos, sky, horizon or distant scenery.

On a fail, repeat only the failing sentence of the template more forcefully and regenerate. Max 3 rounds, then show the user the best attempt and name the check it still fails.

## 6. Text

Never inside the image. If words are needed, set them afterwards in layout: a small soft serif, cream or ink, in a corner.
