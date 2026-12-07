# ART52 technology tree frames

All node PNGs are 96×96 device pixels with center `(48,48)` and a transparent
central opening for an existing ship or part icon. `node-frame.png` is the
default open state, identical to `node-frame-open.png`.

| File | State |
| --- | --- |
| `node-frame-open.png` | available/unlocked warm brass |
| `node-frame-locked.png` | unlit dark bronze |
| `node-frame-ready.png` | cyan-lit brass, purchase possible |

`link.png` is a two-frame 192×96 sheet, each frame 96×96. Frame 0 holds the
horizontal brass conduit centered at y=48; frame 1 holds the vertical
conduit centered at x=48. Repeat or extend the straight section between
node centers, drawing links behind nodes. There are no arrowheads, labels,
or node contents baked into these textures.

All alpha values are 0 or 255. Loading every node file, including the open
alias, plus the link sheet costs **221,184 RGBA8 bytes (0.221 MB)**, below the
0.3 MB limit. `asset_prompts/ART52/tech-nodes-links-390.png` compares the
three states with existing part icons placed in their openings.
