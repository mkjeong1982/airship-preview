# ART50 — rain gear and ground impacts

Runtime files are RGBA PNGs with binary alpha. Each umbrella is one 48×48
overlay image. It uses the same 48×48 frame origin and `(24,47)` foot line as
the original terminal people. The right-facing umbrella grip is at local
`(27,26)`; for a given walking or idle frame, draw the overlay at the person's
frame top-left plus `(hand.x - 27, hand.y - 26)`.

| Person | Frame 0 | Frame 1 | Frame 2 | Frame 3 | Frame 4 | Frame 5 |
| --- | --- | --- | --- | --- | --- | --- |
| traveler · umbrella-a | 33,26 | 31,26 | 34,26 | 32,27 | 31,27 | 32,27 |
| merchant · umbrella-b | 33,28 | 31,29 | 33,28 | 31,29 | 31,29 | 31,29 |
| child · umbrella-c | 33,28 | 31,28 | 33,28 | 31,28 | 31,28 | 31,28 |

These are right-hand pixel coordinates within each original 48×48 frame.
Frames 0–3 walk; frames 4–5 idle. To face left, flip **both** the person frame
and umbrella image horizontally around their common frame center, and negate
the umbrella's per-frame X offset. Keep the Y offset unchanged. The child uses
the same umbrella size, so the canopy reads a little larger on that character.

`raincoat-walker.png` is a 288×48 six-frame alternative person sheet: frames
0–3 walk and 4–5 idle. All frames meet the original y=47 foot line; flip the
whole frame for leftward motion.

`splash.png` is four 24×18 frames, from raindrop impact to a fading ripple.
`snow-land.png` is three 24×18 frames, from snowflake contact to a fading
trace. Their ground line is y=17. Reuse these small sprites for each impact;
standing water and snow accumulation are left to code as specified by the
brief.

GPU allocation at RGBA8 is **95,040 bytes (0.095 MB)** for all six PNGs,
below the 0.25 MB limit. These assets are prepared for integration; ART50 does
not alter the existing person sheets or scene code.
