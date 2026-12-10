# ART89 귀한 재료 UI 그림

`asset_prompts/ART89/build_rare_art.py`로 재현. `public/data/materials.json`의 `rares` 12종 ID가 소스 오브 트루스이며, 실행 시 12종/중복 없음 검사를 한다. PNG는 커밋하고 무손실 WebP는 생성 스크립트 및 `scripts/webp.py`가 만든다. 모든 그림은 알파 0/255, 글자 없음.

| 용도 | 키(이 폴더 기준) | 소스 크기 | 표시·재생 |
|---|---|---:|---|
| 귀한 재료 12종 | `materials/{rare.id}` | 144×144/종 | 도감 카드 42×42 논리 px 이내, 32px에서도 구분. 미획득은 실루엣 처리. |
| 귀함 테 ★~★★★★ | `frame-{green,blue,purple,gold}-{0,1}` | 144×144/프레임 | 고정 크기 아이콘 위에 같은 중심으로 겹침. 0↔1은 2프레임 반짝, 레벨 순서 초록·파랑·보라·금. 중앙은 투명. |
| 받기 상자 | `chest-{green,blue,purple,gold}` | 864×216(216×216×4) | 왼쪽부터 0 닫힘·1 뚜껑 들림·2 열림·3 보상 반짝. 각 셀 아래 중심 기준을 같은 곳에 둔다. 72×72 논리 px 이하로 표시. |

아이콘은 12종 동시 업로드 시 **995,328B**; 테 8프레임은 **663,552B**; 상자 4시트는 **2,985,984B**다. 실제 장면에서 보이는 것만 적재한다. [`rare-catalog-game-proof-390.png`](../../../../../asset_prompts/ART89/rare-catalog-game-proof-390.png)은 WebKit iPhone DPR3 실제 재료 도감의 빈 아이콘 칸에 임시 장착한 확인본이다. [`rare-contact-390.png`](../../../../../asset_prompts/ART89/rare-contact-390.png)은 12종 전체를 작은 크기로 비교한 목록이다. **프로덕션 코드 연결은 CODE 작업**이다.
