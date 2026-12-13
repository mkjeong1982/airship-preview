# Workshop asset notes

## ART108 — 역명 LED 간판 테

`station-sign-framed.png`는 가로 시트 500×48px(낮·밤 각 250×48px)이다. `station-sign-plain.png`의 각 244×42px 프레임을 기존 위치 `(3,3)`에 두고, 바깥 3px과 점판 바깥쪽 1px에 얇은 철·황동 테를 더했다. 네 모서리에 작은 꺾쇠와 리벳 하나씩, 위·아래 가운데 작은 볼트판을 넣었다. 밤 프레임의 안쪽에는 한 픽셀씩 네온 반사가 있다. LED 점판(프레임별 x=9..240, y=8..37)은 원본과 픽셀 단위로 같다. 글자는 코드가 그린다.

원본 재현: `python3 asset_prompts/ART108/build.py` → `python3 scripts/webp.py`. 기존 `scripts/sign-plain.py`는 단순 테도 다시 생성하므로 이를 실행한 뒤에는 ART108 빌드를 다시 실행한다. PNG가 원본이며 `.webp`는 빌드 산출물이다. 테는 레벨 4 화면의 배율 1.1에서 약 4.4 기기 px, 날씨판의 5px보다 얇다. 알파는 0/255(각 프레임 모서리 4점만 투명)다. 실제 낮·밤 화면 크롭: `tasks/review-art108.png`.

## ART113 — 섬 주문 게시판

`order-board.png`는 **576×192 기기 px**, 가로 3프레임(각 192×192)으로 Lv1 작은 지붕 없는 게시판/주문서 2장, Lv2 지붕·등/3장, Lv3 큰 황동·네온 테/4장이다. 세 프레임 모두 바닥 접점은 **각 프레임 좌상단 기준 (96,188)**. 글자 없이 종이마다 작은 장식 무늬만 있으며 알파는 0/255이다. 시트 GPU는 **442,368B**; 화면에는 현재 레벨의 한 프레임만 표시한다. 제품 섬 배치는 TASK-FIX-TRADE-BOARD-SITE에서 연결한다.

원화 한 장과 재현 스크립트는 `asset_prompts/ART113/source/order-board-master.png`, `asset_prompts/ART113/build.py`에 있다. 확인본 `tasks/review-art113.png`는 실제 공방 게임 화면의 섬 바닥에 검증용으로만 게시판을 배치한 낮·밤 크롭이다.
