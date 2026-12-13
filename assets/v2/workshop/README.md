# Workshop asset notes

## ART108 — 역명 LED 간판 테

`station-sign-framed.png`는 가로 시트 500×48px(낮·밤 각 250×48px)이다. `station-sign-plain.png`의 각 244×42px 프레임을 기존 위치 `(3,3)`에 두고, 바깥 3px과 점판 바깥쪽 1px에 얇은 철·황동 테를 더했다. 네 모서리에 작은 꺾쇠와 리벳 하나씩, 위·아래 가운데 작은 볼트판을 넣었다. 밤 프레임의 안쪽에는 한 픽셀씩 네온 반사가 있다. LED 점판(프레임별 x=9..240, y=8..37)은 원본과 픽셀 단위로 같다. 글자는 코드가 그린다.

원본 재현: `python3 asset_prompts/ART108/build.py` → `python3 scripts/webp.py`. 기존 `scripts/sign-plain.py`는 단순 테도 다시 생성하므로 이를 실행한 뒤에는 ART108 빌드를 다시 실행한다. PNG가 원본이며 `.webp`는 빌드 산출물이다. 테는 레벨 4 화면의 배율 1.1에서 약 4.4 기기 px, 날씨판의 5px보다 얇다. 알파는 0/255(각 프레임 모서리 4점만 투명)다. 실제 낮·밤 화면 크롭: `tasks/review-art108.png`.

## ART113 — 섬 주문 게시판

`order-board.png`는 **576×192 기기 px**, 가로 3프레임(각 192×192)으로 Lv1 작은 지붕 없는 게시판/주문서 2장, Lv2 지붕·등/3장, Lv3 큰 황동·네온 테/4장이다. 세 프레임 모두 바닥 접점은 **각 프레임 좌상단 기준 (96,188)**. 글자 없이 종이마다 작은 장식 무늬만 있으며 알파는 0/255이다. 시트 GPU는 **442,368B**; 화면에는 현재 레벨의 한 프레임만 표시한다. 제품 섬 배치는 TASK-FIX-TRADE-BOARD-SITE에서 연결한다.

원화 한 장과 재현 스크립트는 `asset_prompts/ART113/source/order-board-master.png`, `asset_prompts/ART113/build.py`에 있다. 확인본 `tasks/review-art113.png`는 실제 공방 게임 화면의 섬 바닥에 검증용으로만 게시판을 배치한 낮·밤 크롭이다.

## ART110 — 조립 크레인 기계식 집게

`crane-hook.png`는 **180×130 기기 px**, 가로 2프레임(각 **90×130**). 프레임 0은 집게 벌림, 1은 오므림이며 두 상태의 상단 줄 연결 고리 점은 프레임 좌상단 기준 **(45,6)**으로 같다. 투명 배경, 알파 0/255, GPU **93,600B**. 원화와 재현 스크립트는 `asset_prompts/ART110/source/crane-claw-master.png`, `asset_prompts/ART110/build.py`에 있다. `.webp`는 빌드 산출물이다.

`tasks/review-art110.png`는 WebKit iPhone 13 DPR3의 실제 공방 낮·밤 화면에서 검증용으로 각각 프레임 0·1을 표시한 크롭이다. **현재 코드의 `crane-hook.png` 배치는 왼쪽 터미널 크레인**이고, 사용자 캡처의 오른쪽 조립 도크 S자 갈고리는 섬 배경에 들어 있다. 코드 작업 `TASK-FIX-CRANE-MOTION`에서 2프레임 자르기·상태 전환과 함께 오른쪽 갈고리 위치 및 배경 중복을 확인해야 한다. 현재 코드는 기본 단일 그림으로 로드하므로 이 시트를 그대로 읽으면 2프레임 전체를 표시한다.
