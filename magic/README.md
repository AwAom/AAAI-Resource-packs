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

## Verdant Mage armor (model prototype, 0.5.0, Java only)
Base = vanilla netherite armor, no plugin code and no stat changes yet. Edit `tools/gen_mage_armor.py` and rerun it
(optional argument = approximate preview PNG; it is not the game renderer). The hood is an item model shown on the
head, so the helmet's `equippable` has no asset_id. Cape = the `wings` layer of equipment `aaai:verdant_mage`
(`aaai:verdant_mage_nocape` leaves it out); not yet confirmed in game. Bedrock (pack 0.5.0): `tools/mage_armor_bedrock.py`, run by the same generator, writes attachables, hood
geometry, a 3-segment cape of our own (animation `aaai.verdant_mage.cape`, no elytra) and the 4 Geyser mapping
entries. Owner approved the Bedrock look in game (2026-11-29).
Method for new sets: `docs/design/ARMOR-MODEL-PLAYBOOK.md`.
Test give: `/minecraft:give @s netherite_helmet[item_model="aaai:verdant_mage_helmet",equippable={slot:"head"}]`;
other pieces: `netherite_<part>[item_model="aaai:verdant_mage_<part>",equippable={slot:"<slot>",asset_id:"aaai:verdant_mage"}]`.
