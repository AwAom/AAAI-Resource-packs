# AAAI Magic Combat pack - where to point a new spell

Tomes use one look per element: `assets/aaai/models/item/tome_<element>.json` (texture `assets/aaai/textures/item/tome_<element>.png`),
elements: earth, water, fire, wind, light, dark, forbidden.

Each spell keeps its own item definition `assets/aaai/items/magic_book_<spell>.json` (item_model key `aaai:magic_book_<spell>`, no CMD).
To add a spell: copy `magic_book_fire_ball.json` to `magic_book_<spell>.json` and set `"model"` to `aaai:item/tome_<element>` of its element.
No new texture or model is needed. Bedrock: add a `minecraft:book` entry in `resourcepack-bedrock/geyser/aaai_magic.json`
(`model: aaai:magic_book_<spell>`, `bedrock_options.icon: aaai.tome_<element>`); the textures are already in `item_texture.json`.

## Ground magic circle (prototype, 0.4.0)
- Java: `aaai:magic_circle_outer` / `aaai:magic_circle_inner` (item_model on paper): flat two-sided 16x16 quad at y=8; an
  ItemDisplay with transform NONE and scale S shows a circle S blocks wide centred on the entity.
- Bedrock: `aaai:magic_circle_bedrock` (paper) in the head slot of an invisible normal-size armor stand at the caster's feet.
  `attachables/magic_circle.json` draws both layers (4 blocks, outer 12 s / inner 8 s per turn). Java definition of this id is empty.
- Art: `resourcepack-src/magic-circle/` (`tools/gen_magic_circle.py`). After changing art or colour run `tools/bake_magic_circle.py`
  (colours in `COLOURS`; Bedrock height / diameter are `HEIGHT_PX` / `DIAMETER_PX`, which it writes into the geometry).
