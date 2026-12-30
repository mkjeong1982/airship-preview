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

## Split map artwork

`world-bg.png` is the sky and parchment chart with all eight islands removed.
The map island PNGs below contain the original `world.png` pixels with
transparent exterior. The older `isle-mainland.png`, `isle-fog*.png`, and
`isle-home-s*.png` files are rectangular card art, not map island cutouts.
To reproduce their original positions exactly, place each image's top-left at
the crop origin shown here; the pin center is a gameplay coordinate and is
not necessarily the center of its tight crop.

| File | Pin center x,y | Crop origin x,y | Canvas px | RGBA8 GPU bytes |
| --- | ---: | ---: | ---: | ---: |
| `world-bg.png` | — | 0,0 | 1050×1850 | 7,770,000 |
| `map-mainland.png` | 522,317 | 121,12 | 713×534 | 1,522,968 |
| `map-fogNE.png` | 913,431 | 764,333 | 258×236 | 243,552 |
| `map-green.png` | 258,710 | 15,501 | 478×388 | 741,856 |
| `map-canyon.png` | 789,761 | 514,565 | 529×394 | 833,704 |
| `map-volcano.png` | 272,1109 | 42,888 | 456×384 | 700,416 |
| `map-fogE.png` | 864,1160 | 699,1005 | 290×308 | 357,280 |
| `map-home.png` | 567,1530 | 360,1299 | 454×401 | 728,216 |
| `map-fogSW.png` | 162,1525 | 49,1380 | 234×229 | 214,344 |

The background and all eight map islands total **13,112,336 decoded RGBA8
bytes** when the map window displays every island. `fog.png` adds 204,000
bytes if loaded at the same time, for 13,316,336 bytes total. Load the map
pieces only with the map view and release them when it closes. The build
pipeline generates lossless `.webp` siblings for transfer; decoded GPU sizes
follow the canvas dimensions above.
