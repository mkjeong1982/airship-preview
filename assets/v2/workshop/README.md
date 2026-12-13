# Workshop asset notes

## ART108 — 역명 LED 간판 테

`station-sign-framed.png`는 가로 시트 500×48px(낮·밤 각 250×48px)이다. `station-sign-plain.png`의 각 244×42px 프레임을 기존 위치 `(3,3)`에 두고, 바깥 3px과 점판 바깥쪽 1px에 얇은 철·황동 테를 더했다. 네 모서리에 작은 꺾쇠와 리벳 하나씩, 위·아래 가운데 작은 볼트판을 넣었다. 밤 프레임의 안쪽에는 한 픽셀씩 네온 반사가 있다. LED 점판(프레임별 x=9..240, y=8..37)은 원본과 픽셀 단위로 같다. 글자는 코드가 그린다.

원본 재현: `python3 asset_prompts/ART108/build.py` → `python3 scripts/webp.py`. 기존 `scripts/sign-plain.py`는 단순 테도 다시 생성하므로 이를 실행한 뒤에는 ART108 빌드를 다시 실행한다. PNG가 원본이며 `.webp`는 빌드 산출물이다. 테는 레벨 4 화면의 배율 1.1에서 약 4.4 기기 px, 날씨판의 5px보다 얇다. 알파는 0/255(각 프레임 모서리 4점만 투명)다. 실제 낮·밤 화면 크롭: `tasks/review-art108.png`.
