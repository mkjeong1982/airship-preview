# ART93 — 공통 지붕 없는 부품 작업대 4단계

`line-s1`~`line-s4`는 **같은 크기·같은 테이블 구조**의 열린 작업대다. 지붕·벽·건물 외형이 없고, S1 나무 공구 → S2 바이스·작은 화로 → S3 황동 기계 팔 → S4 증기 장치·계기 순으로 도구가 늘어난다. 글자는 없다.

- 단계당 PNG/WebP 시트 **800×120 기기 px**, 프레임 **200×120** 네 개: `0=쉼`, `1=일함 A`, `2=일함 B`, `3=완성`.
- 모든 단계·프레임의 발선 **(100,118)**. 같은 단계의 3개 라인 모두 **같은 `line-sN`**을 쓰고 `scale=1/3`으로 표시하면 각 66.7×40 논리 px다. 시간 바는 열린 작업대 바로 위.
- PNG 알파 0/255, WebP와 픽셀 일치. 4단계 전체 GPU **1,536,000B**, 현재 단계 한 장은 **384,000B**. 부팅 일괄 업로드 금지.

**코드 배선 필요:** `src/scenes/workshopChips.ts`의 추가 라인 2·3은 이미 `LINE.rel(factoryTier(...))`를 쓰지만 크기가 서로 다르게 계산된다. 첫 라인은 `new Bench(... factoryTier(nb))`로 ART85 공장 **건물**을 계속 사용한다. 3개 모두 이 시트의 동일 단계·동일 배율을 쓰고, 첫 라인의 ART85 본채를 끄며 `line-sN` 프레임을 씬에 배선해야 한다. `src/ui/layout.ts`의 `LINE.fw/fh/foot/frames` 값은 그대로 맞는다. 첫 라인 위에 `선원 숙소` 글자가 겹치는 현재 배치도 코드에서 옮겨야 한다. ART 작업에서는 코드 좌표를 바꾸지 않았다.

[S2 실제 섬 확인본](../../../../../asset_prompts/ART93/lines-s2-game-proof-390.png) · [S4 실제 섬 확인본](../../../../../asset_prompts/ART93/lines-s4-game-proof-390.png): WebKit iPhone DPR3 390px 캡처, 기존 라인 그림을 임시 숨기고 3개에 같은 새 시트를 임시 장착했다. 기존 글자 겹침을 그대로 보여준다. 재생성: `python3 asset_prompts/ART93/build_uniform_lines.py`; 원화: `asset_prompts/ART93/source/line-workbenches-four-tiers.png`(built-in imagegen, ART85는 재질 참조만).
