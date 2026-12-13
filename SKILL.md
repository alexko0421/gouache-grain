---
name: gouache-grain
description: A hand-painted gouache illustration style 「颗粒水粉」 with three named modes — 小插画 (spot illustration, like the double-skin milk), 杂志 (magazine table spread, like the dim sum table) and 海报 (poster with figures and motion blur, like the office workers in Zhujiang New Town). Oil-pastel edges, film grain, muted natural colors on cream paper. Use whenever the user asks for an illustration, cover, poster, spot illustration, slide image or any generated picture "in this style", 「呢种风格」, 「颗粒水粉」, 「小插画」, 「杂志」, 「海报」, 「双皮奶嗰种」, 「饮茶枱嗰种」, or asks for images with a warm hand-made feel. Covers making images only, not UI.
---

# 颗粒水粉 gouache-grain

Three modes. Each is a sample image and the prompt that made it. A request changes only the subject.

| Mode | Sample | Looks like |
|---|---|---|
| **小插画** (default) | `references/samples/sparse-double-skin-milk.jpg` | a few things on empty paper, no blur |
| **杂志** | `references/samples/spread-guangzhou-table.jpg` | a crowded table at about 60°, edges dissolving into blur |
| **海报** | `references/samples/poster-cbd-walkers.jpg` | a few figures passing a building corner, the nearest sharp, the rest in motion blur |

The user names a mode, or its sample (双皮奶 / 饮茶枱 / 珠江新城返工嗰种) → use it. Otherwise 小插画; say in one line which mode you used. Never mix modes.

## Few rules, on purpose

Copy the template and fill only the `{slots}`. Add no rules and no look words ("pale", "simplified", "detailed"). Why: every rule added to fix one render made other renders worse — "pale" washed the colors out, and a strict four-color palette painted shrimp dumplings blue. When a render goes wrong, redraw it; don't add a rule.

## Templates

Prompts go in English.

### 小插画

```
A hand-painted gouache illustration of {subject, naming its materials and small parts, e.g. "a red-brick Dongshan villa with an iron gate, a wooden balcony and a bicycle by the door"}, 3 to 7 objects floating on empty paper, covering about half of the canvas.
Viewpoint: {top-down for food and objects | straight-on from the front for buildings}, floating with no ground.
Warm cream paper (#F4F0E8). Everything keeps its natural colors, painted muted and chalky. No black.
Opaque gouache with visible directional brush strokes and flat color fills. No outlines, not even on glass: transparent things are shown by color shifts and white highlight strokes. Edges dry and broken like oil pastel.
Bare paper background: no ground, no scenery.
Fine film grain and paper texture over the whole image.
Everything in focus, no blur.
Flat diffuse light. Highlights are a few short white dry-brush strokes. Shadows are flat darker shapes, no soft gradients.
No text, no letters, no logos, no border.
Aspect ratio 4:3.
```

### 杂志

```
A hand-painted gouache illustration of {scene, e.g. "a Guangzhou morning breakfast table"}, a table crowded with different dishes: {6 to 12 items}, each appearing once or twice, with chopsticks, cups and spoons between them, filling the frame edge to edge.
Viewpoint: steep overhead view, about 60 degrees, so teapots and steamers show a little of their sides.
Warm cream paper (#E8DFD0). Everything keeps its natural colors, painted muted and chalky. No black.
Opaque gouache with visible directional brush strokes and flat color fills. No outlines, not even on glass: transparent things are shown by color shifts and white highlight strokes. Edges dry and broken like oil pastel.
Staggered overlapping arrangement, sizes vary slightly, never in rows or a grid.
One ground plane only, seen from above: no sky, no horizon, no sun, no distant scenery.
Fine film grain and paper texture over the whole image, including blurred areas.
Shallow depth of field: the center is sharp, everything touching the frame edge dissolves into soft blur.
Flat diffuse light. Highlights are a few short white dry-brush strokes. Shadows are flat darker shapes, no soft gradients.
No text, no letters, no logos, no border.
Aspect ratio 4:5.
```

Not food (local culture, a hobby, a city): replace the crowded-table sentence with "one moment on a table: {one main thing} in the middle distance, with {1 or 2 things from that same moment}, one of them overlapping the near edge of the frame; about a third of the table is left bare." Why: a table of many symbols from different occasions looked crowded and strange; one moment gave it air and depth.

### 海报

```
A hand-painted gouache illustration of {figures and place, passing a large building or object so a corner of it cuts into the frame, e.g. "office workers walking across the granite paving of Huacheng Square in Zhujiang New Town, Guangzhou, past the edge of the dark faceted Guangzhou Opera House"}, 3 to 7 of them, one clearly nearest, the nearest shown whole and under half the image height, with open ground around it.
Viewpoint: looking down at 30 to 45 degrees, so no horizon shows.
Warm cream paper (#E8DFD0). Everything keeps its natural colors, painted muted and chalky. No black.
Opaque gouache with visible directional brush strokes and flat color fills. No outlines. Edges dry and broken like oil pastel.
Staggered overlapping arrangement, sizes vary slightly, never in rows or a grid.
One ground plane only, seen from above: no sky, no horizon, no sun, no distant scenery.
Fine film grain and paper texture over the whole image, including blurred areas.
The nearest one is sharp; those behind are heavily blurred with slight motion blur in one direction.
Flat diffuse light. Highlights are a few short white dry-brush strokes. Shadows are flat darker shapes, no soft gradients.
Figures painted like objects: faces are flat shapes with a pair of small simple eyes (two small dark dots or short strokes) and one or two strokes for brows and mouth; no big eyes, no eyelashes, no realistic portrait. Adult proportions. Not a children's book, not cute.
No text, no letters, no logos, no border.
Aspect ratio 4:5.
```

Faces get small eyes. Why: with no eyes at all the figures looked lifeless and strange (Alex, 12-12, juice poster); the size limit keeps them away from the picture-book look.

## Render

If you have an image generation tool yourself (for example inside Codex), call it with the filled prompt. Otherwise:

```bash
cd <output dir> && codex exec --skip-git-repo-check -s workspace-write -c model_reasoning_effort=low - <<'EOF'
Use the image generation tool to create the image below and save it as <name>.png in the current directory.
<filled prompt>
EOF
```

Run in the background (1–2 min), variants in parallel, one directory each. Never pass `references/sources/*` to `-i`: the generator copies their subject, not just the style.

The same prompt gives quite different pictures. Put each next to the mode's sample; redraw any that doesn't look like the same hand (stroke size, texture, grain). When it matters, draw 3 and let the user pick. Why: the author picked a render the checklist would have failed.

Never put words inside the image; set them afterwards in layout.
