---
name: gouache-grain
description: A fused illustration style 「颗粒水粉」 — hand-painted gouache with oil-pastel edges, film grain over everything, and lens blur on repeated forms, on a cream / one-cool / one-warm palette. Use whenever the user asks for an illustration, cover, poster, wallpaper, pattern, spot illustration, slide image or any generated picture "in this style", 「呢种风格」, 「颗粒水粉」, 「埃塞俄比亚嗰种」, 「Villa Nadar 嗰种」, 「油画棒嗰种」, or asks for images with a warm hand-made feel. Covers making images only, not UI.
---

# 颗粒水粉 gouache-grain

Three sources fused into one picture (the author keeps local crops in `references/sources/`; they are other artists' work and are not distributed, see README credits):

- **A** gouache pattern (`a-*`): one subject repeated to fill the frame, opaque strokes, limited palette.
- **B** grainy blur branding (`b-*`): soft focus, motion blur, film grain, sage paper.
- **C** oil pastel doodle (`c-*`): broken crayon edges, small objects on empty cream.

`references/samples/` holds one render per density that passed every check — look at them before your first render to know what passing looks like.

The fusion is a **painting photographed with a shallow lens on grainy film**: paint and edges from A+C, grain and blur from B, density chosen per use. Walk the steps in order every time.

## 1. Density — from where the image will be used

```
Is the brief a collection of different things? (a cuisine, a meal, a city, "different stuff on one table")
├── Yes → 枱面 Spread
└── No → Will text or UI sit on or beside the image?
    ├── Yes → 疏 Sparse (spot illustration, empty state, card, sticker, doc header)
    └── No
        ├── Does the viewer scan the whole surface? (wallpaper, pattern, packaging, cover)
        │   └── Yes → 满 Full
        └── One focal point? (poster, slide cover, album art, hero)
            └── Yes → 中 Mid
```

Why: a full pattern fights any text laid over it; a sparse doodle can't carry a full-bleed wall. Spread exists because the author asked for "一张枱上面有唔同嘅嘢" instead of one dish repeated: a collection is about variety, so repeating one item would lose the point.

## 2. Subject and composition

| | 满 Full | 枱面 Spread | 中 Mid | 疏 Sparse |
|---|---|---|---|---|
| Repeats | 9–20 of ONE subject type | 6–12 DIFFERENT items, each once or twice, plus small table things (chopsticks, cups, spoons) | 3–7, one clearly nearest and largest | 3–7 small objects, max 2 types |
| Coverage | edge to edge, subjects cropped by the frame | edge to edge on one table, items cropped by the frame | subject cluster ~60% of frame | objects ≤ 35% of canvas, rest is empty paper |
| Viewpoint | top-down or steep overhead (45–70°) | steep overhead, about 60°: teapots and steamers show a little of their sides | looking down 30–45°, so no horizon shows | straight-on or top-down, floating, no ground |
| Lens (step 4) | edge falloff | edge falloff | background blur | none |

- Full, Spread and Mid: one ground plane only (table, water, road, field, floor). Sparse: bare paper, no ground. Never sky, horizon, sun, or distant scenery. Why: none of the nine sources shows a horizon (A paints only the ground, B is haze, C is bare paper). Tested: "runners on a harbour" got sky, sun, hills and a town all three times, and the picture turned into a travel postcard.
- Every repeat differs (angle, contents, fill level, pose, a missing piece). Never two identical copies. Why: A reads as hand-painted because no two bowls match; identical copies read as a digital tile.
- Full, Spread and Mid: arrange as a staggered, overlapping scatter with sizes varying about ±15%. Never aligned rows and columns. Why: a grid reads as a repeat tile; the sources look like a crowded tabletop or a crowd seen from above.
- People are painted like objects: a face is a flat skin shape with 2–4 strokes for features, no eye detail, no lip or cheek shading. The nearest figure is at most 50% of frame height. Why: the model drifts in two directions — toward 儿童绘本 (big eyes, rosy cheeks, which the author rejected) and toward a realistic retro-poster portrait. Both break the "many painted things" look. Tested: until the height limit was in the prompt sentence itself, the model drew a close-up runner with a detailed face at ~90% height, twice.

## 3. Palette — paper + ONE cool + ONE warm + ink

Measured from the sources. Pick the subject's real color first; it becomes the cool or the warm, and the other one goes on the ground or container.

| Role | Pick exactly one | Hex |
|---|---|---|
| Paper | warm cream | `#E8DFD0` (lighter for Sparse: `#F4F0E8`) |
| Cool | dusty blue / sage / grey teal / deep green | `#A1B8CD` / `#88A27A` / `#7DA19B` / `#476150` |
| Warm | vermilion / honey orange / rose terracotta | `#C43A12` / `#F09A28` / `#B0504C` |
| Ink | dark brown, for darks and small details | `#6E3A24` (deepest allowed `#2A1E14`) |

- Full and Mid: dominant color 50–60% of area, second 20–30%, paper 10–25%.
- Sparse: paper ≥ 65%.
- Spread: the food keeps its natural colors (bright greens, golds, pinks), painted in the same muted, chalky gouache. Plates, cups, the table and the ground still use only paper + one cool + one warm + ink. Why: the author compared two versions of the same Guangzhou table — food forced into the palette and laid out flat like a map, versus natural food colors seen at an angle — and chose the natural-color, angled one (`references/samples/spread-guangzhou-table.jpg`).
- Deep green `#476150` may join any cool as a shadow tone; it does not count as a second cool.
- Ink brown may fill large areas when the subject itself is brown (wood, bamboo, bread, skin, soil); it still is not an extra hue. Tested: bamboo steamers took ~40% brown and still read as the family.
- Never: pure black, pure white areas, neon, purple, a second warm, a gradient across the canvas. White appears only as highlight strokes, ≤ 2% of area. Why: every source holds to one cool against one warm on cream; a third hue is the fastest way to lose the family resemblance.

## 4. Material — three layers, all required

1. **Paper and grain**: paper tooth plus fine film grain over the entire image, blurred zones included. Why: the grain is what makes painted (A) and photographed (B) zones read as one picture. Grain only on the sharp parts looks like two images pasted together.
2. **Paint**: opaque gouache, flat fills, visible directional brush strokes. Shapes are separated by color, never by outlines. Edges are dry and broken like oil pastel (C), never crisp vector edges.
3. **Lens**:
   - Full → the middle ~60% is sharp; subjects touching the frame edge dissolve into soft blur.
   - Mid → the nearest subject is sharp; the repeats behind it are heavily blurred, with slight motion blur in one direction.
   - Sparse → no blur, grain only. Why: blur needs repeated forms to read as depth; on a few isolated objects it reads as a rendering mistake.

Light is flat and diffuse. Highlights are 2–5 short white dry-brush strokes on glossy surfaces (glass, egg, sauce, water). Shadows are flat darker shapes (A's boat reflections), never soft gradients.

## 5. Text — never inside the image

Generate with no letters at all. If the piece needs words, set them afterwards in layout: a soft serif, sentence case, cream or ink color, cap height ≤ 4% of image height, placed in a corner or on a margin line, never large and centered. Why: image models garble letters, and B's type is small and quiet.

## 6. Prompt — fill this template, change nothing else

Image prompts go in English. Name each color in words AND hex; models follow words more than hex.

```
A hand-painted gouache illustration of {subject}, {density: "repeated edge to edge, 9 to 20 of them, every one slightly different" | Spread "a table crowded with different dishes: {list 6 to 12 items}, each appearing once or twice, with chopsticks, cups and spoons between them, filling the frame edge to edge" | "3 to 7 of them, one clearly nearest, the nearest shown whole and under half the image height, with open ground around it" | "3 to 7 small objects floating on mostly empty paper, covering at most a third of the canvas"}.
Viewpoint: {viewpoint from step 2; Spread: "steep overhead view, about 60 degrees, so teapots and steamers show a little of their sides"}.
Palette strictly limited to: warm cream paper ({paper hex}), {cool name} ({hex}), {warm name} ({hex}), dark brown ({ink hex}). {Full, Mid, Sparse: "No black, no pure white areas, no other hues." | Spread: "Plates, cups, the table and the ground use only these colors; the food keeps its natural colors, painted muted and chalky. No black, no pure white areas."}
Opaque gouache with visible directional brush strokes and flat color fills. No outlines, not even on glass: transparent things are shown by color shifts and white highlight strokes. Edges dry and broken like oil pastel.
{arrangement, Full, Spread and Mid only: "Staggered overlapping arrangement, sizes vary slightly, never in rows or a grid."}
{ground: Full, Spread and Mid "One ground plane only, seen from above: no sky, no horizon, no sun, no distant scenery." | Sparse "Bare paper background: no ground, no scenery."}
Fine film grain and paper texture over the whole image, including blurred areas.
{lens: Full and Spread "Shallow depth of field: the center is sharp, everything touching the frame edge dissolves into soft blur." | "The nearest one is sharp; those behind are heavily blurred with slight motion blur in one direction." | "Everything in focus, no blur."}
Flat diffuse light. Highlights are a few short white dry-brush strokes. Shadows are flat darker shapes, no soft gradients.
{people only: "Figures painted like objects: faces are flat shapes with two to four strokes for features, no detailed eyes, no realistic portrait. Adult proportions. Not a children's book, not cute."}
No text, no letters, no logos, no border.
Aspect ratio {ratio}.
```

## 7. Render

If you have an image generation tool yourself (for example, running inside Codex), call it directly with the prompt from step 6 and save the result. Otherwise run:

```bash
cd <output dir> && codex exec --skip-git-repo-check -s workspace-write -c model_reasoning_effort=low - <<'EOF'
Use the image generation tool to create the image below and save it as <name>.png in the current directory.
<prompt from step 6>
EOF
```

Run it in the background (1–2 min). Several variants can run in parallel, each in its own directory.

Never pass `references/sources/*` to `-i`. Why: the generator copies subject and composition from a reference, not just style, and you get the curry bowls back. Open `references/samples/` (and `references/sources/` if you have it) yourself if you need to recalibrate your eye.

## 8. Check — open the image and fail it on any of these

1. More than one cool family or more than one warm family visible (Spread: judge plates, cups, table and ground only; the food is exempt).
2. Outlines around shapes, including a drawn rim on glass.
3. Smooth vector or airbrushed fills; no brush direction visible at 100% zoom.
4. Grain missing in the blurred zones, or missing altogether.
5. Full: two repeats identical. Spread: fewer than 6 different items, or one item more than twice. Mid: nearest figure over half the frame height. Sparse: objects cover more than 35%, or any blur.
6. Faces that are cute (picture-book) or realistic (portrait shading, detailed eyes); objects with faces; Full or Mid repeats lined up in a grid.
7. Any letters or logos.
8. Sky, horizon, sun or distant scenery visible.

On a fail, repeat the failing sentence of the prompt more forcefully and regenerate; leave the passing sentences alone. Max 3 rounds, then show the user the best attempt and name which check it still fails.
