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

## ART97 9-slice

각 프레임의 직선 중앙을 균일한 픽셀 열/행으로 다시 만들었다. 프레임 0(가로)은
`left=24, right=32, top=38, bottom=38`(96×96 로컬 좌표), 프레임 1(세로)은
`left=38, right=38, top=28, bottom=28`이다. 가로의 x=24..63, 세로의
y=28..67만 늘린다. 양 끝 장식은 고정 크기다. 프레임 1의 원본 시트 위치는
x=96..191이다. 실제 표시 크기는 가로 링크 약 286×48 기기 px이다.
현재 지도 코드의 `setDisplaySize()`는 프레임 전체를 늘리므로 9-slice 연결은
별도 코드 작업이 필요하다. 두 프레임 시트 크기와 GPU 비용 73,728B는 같다.

All alpha values are 0 or 255. Loading every node file, including the open
alias, plus the link sheet costs **221,184 RGBA8 bytes (0.221 MB)**, below the
0.3 MB limit. `asset_prompts/ART52/tech-nodes-links-390.png` compares the
three states with existing part icons placed in their openings.
