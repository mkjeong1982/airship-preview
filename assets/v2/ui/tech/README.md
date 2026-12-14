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

## ART125 설계실 배경

`tech-bg.png`는 내장 이미지 생성 **1회**로 만든 비행선 설계실 배경이다. `kit-v3/header.png`는 화풍 참고로만 사용했다. 생성 원본은 `asset_prompts/ART125/source-generated.png`(907×1733)이며, 최종본은 그림을 다시 그리지 않고 **732×1400 RGB**로 한 번 축소했다. 글자·숫자·노드 그림은 배경에 없다. 중앙 청사진을 낮은 대비로 두고 제도 도구·등불은 가장자리에만 배치했다.

| 항목 | 수치 |
| --- | ---: |
| PNG 파일 | 1,301,610B |
| WebP 파이프라인 산출물(무손실·git 제외) | 1,023,690B |
| RGBA GPU 비용 | 4,099,200B(약 3.91MiB) |
| 중앙 배경 평균 밝기 | 57.74 / 255 |

노드 대비는 중앙 `(100,300,632,1080)`의 회색조 평균 밝기 **57.74**와 기존 노드 테의 금색 픽셀 평균을 비교했다. 테 픽셀 조건은 알파 ≥192, `R>1.05G`, `G>1.1B`, `R≥100`, `G≥65`이며 밝기는 `0.2126R+0.7152G+0.0722B`다.

| 기존 노드 테 | 테 평균 밝기 | 배경과 차이 | ≥30 |
| --- | ---: | ---: | --- |
| open | 140.11 | **82.37** | 통과 |
| ready | 133.93 | **76.19** | 통과 |
| locked | 105.68 | **47.94** | 통과 |

`tasks/review-art125.png`(400×765)는 이 배경 위에 기존 `node-frame*.png`, 아이콘, 게임 글꼴을 얹은 가독성 확인본이다. 이 그림은 창을 열 때만 GPU에 올리고 닫을 때 해제해야 한다. 게임 코드 배선은 UIR-C 작업 범위다.
