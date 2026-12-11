# ART88 — 섬 공격/방어 그림

## 해적 섬·정찰

`islands/{fortress,wreck,neon}.png/.webp`는 960×600px 같은 시점의 정찰 그림이다. 순서대로 작은 바위 요새, 난파선 더미, 네온 해적 항구다. 정찰 화면에서 1/3배(320×200 논리 px)로 놓는다. 그림의 하늘색/석양 배경은 장면의 일부이므로 직사각형 불투명 그림이다. 한 섬만 열 때 GPU 업로드한다. **한 장 2,304,000B**.

방어 함대 5척 기준점은 세 그림에 공통이며 **섬 그림 좌상단 기준 기기 px**이다. 뒤 3척 `(255,690)`, `(480,680)`, `(705,690)`; 앞 2척 `(370,780)`, `(590,780)`. 섬 그림(높이 600px) 아래 공중에 배치하므로 y가 캔버스 밖이다. 배의 바닥 가운데 기준점을 이 좌표에 맞추고, 앞줄을 높은 depth로 그린다. 이 위치는 정찰 장면용 미리보기 기준이며 실제 섬 전경의 수치는 CODE 배치에서 조정한다.

`ui/raid/scout-panel.png/.webp`는 360×156px, 글자 없는 나무 판으로 전투력/비축량 오목한 칸 두 개와 함종 자리 5개가 있다. `[공격]`·`[다른 섬 찾기]`는 기존 `ui/v2/button.png`를 쓴다. 판의 글자와 수치는 코드가 얹는다.

## 전투함·무기·결과

`ships/v2/raid/{escort,destroyer,assault}-{1,2,3}.png/.webp`: 호위함(넓고 두꺼운 장갑), 구축함(길고 낮은 선체), 공격함(포탑 3개). 등급 1=나무, 2=황동, 3=강철. **모두 500×320px 같은 캔버스, 기준점 `(250,300)` 기기 px**, 함종마다 실루엣 고정. 한 장 GPU 640,000B. ART63 기존 배 원화를 바탕으로 새 장갑·용골·포탑과 3종 재질을 그렸다. 회전 프로펠러는 기존 ART75 시트를 별도 배치한다.

`ui/weapons/{torpedo,flak}-{1,2,3}.png/.webp`는 공중 어뢰·대공 기관포 아이콘이며 144×144px/장(나무·황동·강철). `ui/raid/{escort,destroyer,assault}.png/.webp`는 진형 칸용 144×144px 함종 실루엣. `ui/raid/{star-empty,star-full,loot-chest}.png/.webp`는 결과용 빈/찬 황동 별과 약탈 상자. 별은 결정형 별조각과 다른 금속 판 모양이다. 아이콘 한 장 GPU 82,944B, 판은 224,640B.

전체 새 그림 GPU는 **13,891,968B**(모든 섬·모든 등급을 한꺼번에 올릴 때). 정찰 장면에서는 현재 상대 섬 1장, 편성된 배 종류/등급만 로드하고 화면을 나갈 때 해제한다.

확인본: [섬 3종](../../../../asset_prompts/ART88/raid-islands-game-proof-390.png) · [정찰/결과 판](../../../../asset_prompts/ART88/raid-ui-game-proof-390.png) · [함종/무기](../../../../asset_prompts/ART88/raid-ships-game-proof-390.png). 모두 WebKit iPhone DPR3 실제 게임 장면에 그림을 임시 장착한 390px 캡처다. **프로덕션 RAID1/RAID2 코드 배선은 아직 없다.**

재생성: `python3 asset_prompts/ART88/build_raid_art.py`. 원화와 사용 프롬프트는 `asset_prompts/ART88/source/`, `asset_prompts/ART88/PROMPTS.md`에 있다.

## ART107 — 방어전 해적 섬 가장자리

`islands/siege-{small,large}.png`는 ART88의 요새·네온 항구 원화에서 배경을 제거한 투명 960×720px 전투용 그림이다. 상대 방어 함대 2척 이하/3척 이상에서 각각 한 장만 받고 화면을 나갈 때 해제한다. 한 장 RGBA8 비용은 2,764,800B. 실제 게임 화면과 재현 절차는 `asset_prompts/ART107/README.md`에 있다.
