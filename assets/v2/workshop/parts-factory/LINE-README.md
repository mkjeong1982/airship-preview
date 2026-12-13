# ART93 — 공통 지붕 없는 부품 작업대 4단계

`line-s1`~`line-s4`는 **같은 크기·같은 테이블 구조**의 열린 작업대다. 지붕·벽·건물 외형이 없고, S1 나무 공구 → S2 바이스·작은 화로 → S3 황동 기계 팔 → S4 증기 장치·계기 순으로 도구가 늘어난다. 글자는 없다.

- 단계당 PNG/WebP 시트 **800×120 기기 px**, 프레임 **200×120** 네 개: `0=쉼`, `1=일함 A`, `2=일함 B`, `3=완성`.
- 모든 단계·프레임의 발선 **(100,118)**. 같은 단계의 3개 라인 모두 **같은 `line-sN`**을 쓰고 `scale=1/3`으로 표시하면 각 66.7×40 논리 px다. 시간 바는 열린 작업대 바로 위.
- PNG 알파 0/255, WebP와 픽셀 일치. 4단계 전체 GPU **1,536,000B**, 현재 단계 한 장은 **384,000B**. 부팅 일괄 업로드 금지.

ART93 제작 당시에는 첫 칸이 옛 공장 건물을 쓰고 추가 칸의 배율도 달랐다. 이후 코드에서 3개 칸 모두 `line-sN`을 같은 배율로 쓰도록 연결했다. `src/ui/layout.ts`의 `LINE.fw/fh/foot/frames` 값은 시트와 같다.

[S2 실제 섬 확인본](../../../../../asset_prompts/ART93/lines-s2-game-proof-390.png) · [S4 실제 섬 확인본](../../../../../asset_prompts/ART93/lines-s4-game-proof-390.png): WebKit iPhone DPR3 390px 캡처, 기존 라인 그림을 임시 숨기고 3개에 같은 새 시트를 임시 장착했다. 기존 글자 겹침을 그대로 보여준다. 재생성: `python3 asset_prompts/ART93/build_uniform_lines.py`; 원화: `asset_prompts/ART93/source/line-workbenches-four-tiers.png`(built-in imagegen, ART85는 재질 참조만).

## ART109 — 사이버펑크 조립 기계

ART93 원본 시트의 나무 발판·발선(100,118)은 유지하고, 작업대 상부와 몸통을 건메탈로 다시 칠했다. s1 소형 유압 팔 1개, s2 긴 팔·상태판, s3 정교한 팔·큰 모니터, s4 팔 2개·대형 모니터로 단계 차이를 준다. 0 쉼은 약한 등, 1·2 일함은 팔 위치·용접 불꽃이 바뀌고, 3 완성은 초록 완료등이 켜진다. 기존 나무 울타리 `lines/lot-fence.png`와 섬 데크는 변경하지 않았다.

각 `line-s1`~`line-s4`는 **800×120 기기 px**, 가로 **4×(200×120)**, 발선 **(100,118)**, 알파 0/255. 각 프레임의 불투명 영역 경계도 ART93 원본과 같다. PNG 한 장 GPU **384,000B**, 네 장 **1,536,000B**로 이전과 변화 0. 재현: `python3 asset_prompts/ART109/build.py`(보존된 ART93 원본은 `asset_prompts/ART109/source/`), 이어서 `python3 scripts/webp.py`. ART93 생성기를 다시 실행하면 ART109 빌드를 마지막에 다시 실행한다.

실제 게임 화면 확인본은 `tasks/review-art109.png`: WebKit iPhone 13 DPR3 원본 크롭, 위부터 공장 단계 1·3·4, 각 행 왼쪽 쉼·오른쪽 일함. 실제 `Workshop` 씬이 단계별 시트를 로드하며 캡처 기록은 `asset_prompts/ART109/capture-meta.json`에 있다.
