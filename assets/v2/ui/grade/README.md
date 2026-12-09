# ART76 — 배 전투·수송 등급 배지

- `badge-combat.png` / `badge-cargo.png` (+WebP): 120×120 바탕. 전투는 둥근 붉은 구리 방패와 교차 대포, 수송은 청록 황동 메달과 화물 상자. 중앙 원반은 등급 글자를 코드에서 얹도록 비워 두었다.
- `grade-frame-S.png` / `-A.png` / `-B.png` / `-C.png` (+WebP): 120×120 투명 테두리. S 금+청록 네온 반짝, A 은, B 동, C 철. 중앙은 투명하다.
- 겹침 순서: **바탕 → 같은 크기의 등급 테두리 → 중앙 등급 글자**. 문자 기준점은 `(60,60)`. 권장 글자색은 연한 크림색 `#FFF2D1`과 짙은 윤곽선이다.
- `public/data/shipRatings.json`의 `order`는 현재 `C,B,A,S`다. 브리프의 D는 데이터에 없으므로 D 테두리는 만들지 않았다. 데이터 목록이 늘면 그때 같은 규격으로 추가한다.
- [조합 확인본](../../../../../asset_prompts/ART76/grade-badges-proof-390.png): 390×238, 전투·수송 × 실제 데이터 등급 4종. 글자는 확인본에만 있다.
- GPU 원본 RGBA 합계: **345,600 B (0.330 MiB)**, 6장 × 120 × 120 × 4. PNG와 WebP 중 한 형식만 올리는 기준이다.

제작: `python3 asset_prompts/ART76/build_grade_badges.py`. 런타임 UI 위치와 등급 설명 팝업은 `TASK-UI15-GRADE-BADGE.md` 코드 작업에서 연결한다.
