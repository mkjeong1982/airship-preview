# ART52 world map

`world.png` is a 1050×1850 device-pixel sky chart. It has no baked labels,
pins, or routes. Code can place names and draw routes at runtime using the
following center coordinates in **world.png device pixels**, measured from
the top-left. Scale coordinates by the same factor as the image, without
separate X/Y rounding, when displaying at another size.

| Pin | Island | Center x,y | Map role |
| ---: | --- | ---: | --- |
| 1 | Luminare mainland | 522,317 | largest city, top |
| 2 | unknown northeast | 913,431 | cloud-veiled expansion |
| 3 | green floating island | 258,710 | forest / wind trees |
| 4 | cloud canyon | 789,761 | split rocks / cloud silk |
| 5 | red volcano | 272,1109 | fire / mana stone |
| 6 | unknown east | 864,1160 | cloud-veiled expansion |
| 7 | home workshop island | 567,1530 | small island, lower center |
| 8 | unknown southwest | 162,1525 | cloud-veiled expansion |

`fog.png` is a 300×170 reusable cloud cover, center `(150,85)`. Place its
center over a locked island's pin and scale only as needed to cover that
island. The map itself already suggests distant unknown places with clouds;
the separate cover supplies the actual lock state.

Both textures together cost **7,974,000 bytes (7.974 MB)** at conservative
RGBA8 GPU allocation: 7,770,000 for world and 204,000 for fog. Load them
when the world-map window opens and release them when it closes; do not add
them to the boot atlas. The build pipeline can make a lossless WebP sibling
for network transfer, while decoded GPU memory follows these dimensions.

`asset_prompts/ART52/world-pins-360.png` is the annotated 360px-wide
verification image. Pin numbers in that proof are annotations only.
