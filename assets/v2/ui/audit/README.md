# ART87 첫 상 5묶음 — 코드 배선 안내

`md_docs/art/TEMP-ART-LIST.md`의 H03/H04/H05/H06/H10을 대체하는 새 그림이다. PNG+무손실 WebP, 텍스트 없음, 알파 0/255. 기본 밝은 양피지는 현재 코드의 어두운 글자색(`#3A2416` 등)을 그대로 읽게 한다. 제작: `python3 asset_prompts/ART87/build_first_five.py`.

| ID | 파일 키(`v2/ui/audit/`) | 소스 px | 코드 자리·권장 조립 |
|---|---|---:|---|
| H03 | `goal-block` | 540×60 | `workshopHud.ts:343` 목표 막힘 줄. 현재 논리 약 180×20에 1/3배. 9-slice 모서리 좌/우 30px·상/하 18px, 가운데만 늘림. |
| H04 | `bubble-world`, `bubble-world-tail` | 330×90, 42×33 | `speechBubble.ts:23-30`. 말풍선은 최대 논리 110px 폭에 1/3배, 9-slice 좌/우 24px·상/하 18px. 꼬리는 현재 `tailX` 위치에 따로 이동(1/3배). |
| H05 | `bubble-bell` | 360×120 | `bellBlock.ts`. 판 크기를 현재 `bw×bh`에 맞춰 9-slice 좌/우 36px·상/하 24px. 그림과 글자는 별도 객체. 꼬리(`bubble-bell-tail`)는 UX-BUBBLE-NO-TAIL(12/23)에서 삭제. |
| H06 | `bubble-client` | 360×120 | `craftView.ts:296-300`. 고객 말 상자 `w×h`, 9-slice 좌/우 36px·상/하 24px. 현재 코드에는 꼬리가 없으므로 추가하지 않는다. |
| H10 | `scroll-rail`, `scroll-thumb` | 12×96, 12×72 | `uiKit.ts:83-88`. 1/3배로 논리 폭 4px. 높이 가변 9-slice 좌/우 3px·상/하 12px. `scrollThumb()`이 계산한 y/h를 그대로 사용. |

소스 전체 RGBA GPU **613,152B**(8장 모두 업로드 때). 실제 화면에서는 공방에 필요한 판만 적재하고 팝업이 닫히면 해제한다. [확인본](../../../../../asset_prompts/ART87/first-five-game-proof-390.png)은 WebKit iPhone DPR3의 실제 S2 공방 장면에 임시 장착한 390px 캡처다. **프로덕션 코드 연결은 CODE 작업**이다. UI21 진행 바와 터미널/타워 코드는 건드리지 않는다.

### ART131 생각 말풍선 (사람 머리 위)

| 키 | 소스 크기 | 9조각 (좌·우·상·하) | contentInsets (좌·우·상·하) | 표시 배율·기준점 |
|---|---:|---:|---:|---|
| `thought-world` | 330×90 | 45·45·21·21px | 30·30·18·18px | 1/3배, 최대 논리 110×30px. 글자는 코드에서 얹음. |
| `thought-world-grumpy` | 330×90 | 45·45·21·21px | 30·30·18·18px | 동일. 불만 3단계용 회색 판. |
| `thought-dots` | 33×72 | 통그림 | 해당 없음 | 1/3배(논리 11×24px). 원점 `(0.5, 1)` = 가장 작은 동그라미 아래 끝. 판 아래와 사람 머리 사이에 놓음. |

위 판의 contentInsets는 소스 px 기준이다(표시 시 각각 1/3). 짧은 글자는 255×72, 긴 두 줄은 330×108 소스 px로 9조각 렌더링할 수 있다. 소스는 `asset_prompts/ART131/source-sheet.png` 한 번 생성 후 투명 처리·마젠타 가장자리 보정했다. 세 PNG 파일 합계 84,719B, GPU RGBA 합계 247,104B. 새 자산은 터미널 승객 생각 말풍선 배선 시에만 적재한다.

## 둘째 상 5묶음 (H07/H08/H09/H11/H13)

| ID | 파일 키(`v2/ui/audit/`) | 소스 px | 코드 자리·권장 조립 |
|---|---|---:|---|
| H07 | `level-glow` | 540×150 | `workshopHud.ts:269`; 레벨 판 위 투명 오버레이, 현재 판 크기에 맞춰 1/3배 또는 9-slice 모서리 30px. |
| H08 | `empty-slot-small`, `empty-slot-wide` | 132×132, 216×132 | `workshopPopups.ts:519,867`; 각각 44×44·72×44 논리 px에 1/3배. 내용 아이콘은 별도. |
| H09 | `part-preview-frame` | 300×204 | `workshopPopups.ts:919-925`; 100×68 논리 px 틀. 안쪽 픽셀 그리드는 기존 `ui/craft/parts` 그림으로 대체 배선. |
| H11 | `focus-ring` | 180×180 | `workshopTutorial.ts:275`; 실제 구멍 둘레 가변 9-slice, 모서리 30px. 가림막/입력 기능은 코드 유지. |
| H13 | `map-bubble` | 360×90 | `mapPopups.ts:326`; 배 말풍선 가변 9-slice 좌/우 24px·상/하 18px, 현재 흰 글자 유지. |

이 묶음 6장 GPU **1,011,744B**, 두 묶음 합계 **1,624,896B**. [둘째 확인본](../../../../../asset_prompts/ART87/second-five-game-proof-390.png)은 실제 S2 공방에서 임시 장착한 390px 캡처이며, 맵 말풍선은 동일 장면 위치 미리보기다. 프로덕션 연결은 아직 없다.

## H01 프롤로그 4컷

`public/assets/v2/prologue/01..04.png` 및 무손실 WebP. 각 컷 **1170×1332 기기 px**로 현재 `PrologueScene`의 390×444 논리 영역에 1/3배 표시한다. 코드 작업 시 `public/data/prologue.json`의 네 경로를 `v2/prologue/0N.png`로 바꾸고, `PrologueScene.loadPictures()`가 현재 컷만 GPU에 올리도록 수정한다. 이전 컷은 전환 후 내려야 한다. **1컷 6,233,760B**, 네 컷 동시 업로드면 24,935,040B이므로 기존 일괄 업로드 방식은 쓰지 않는다. 기존 대사·장면 흐름은 유지한다. [실제 게임 확인본](../../../../../asset_prompts/ART87/prologue-game-proof-montage-390.png)은 WebKit iPhone DPR3에서 임시 장착한 4컷의 390px 합본이다.

## 새 그림 없이 배선 가능한 상 항목

- H02 로딩 하늘: 기존 `SkyBackdrop`와 `skyFiles()`의 v2 텍스처를 시작 로딩 화면에 배선하면 된다.
- H12 배 상세 능력치: `v2/ui/icons/stat-attack.png`, `v2/ui/icons/stat-defense.png`가 이미 있으므로 이모지 대신 배선한다.

H02/H12는 코드 소유 영역이므로 이 ART 커밋에서는 수정하지 않았다. 중·하 우선순위는 `md_docs/art/TEMP-ART-LIST.md`의 후속 목록으로 남는다.

## 중 1~5묶음 (M01~M05)

생성: `python3 asset_prompts/ART87/build_medium_01_05.py`. 9장, PNG 원본·빌드 시 무손실 WebP, 글자 없음·알파 0/255. M05 용광로는 별도 삽화 원본을 축소했다. [실화면 배치 확인본](../../../../../asset_prompts/ART87/medium-01-05-game-proof-390.png)은 WebKit iPhone DPR3의 주점·장부·강화 화면 캡처를 기반으로 한 배선 전 합성 미리보기다. 강화 창의 그림은 비어 있는 실제 창에 배치했고, 나머지 판은 현재 창과 함께 재질 견본으로 표시했다.

| ID | 키 (`v2/ui/audit/`) | 소스 px | 권장 배선·9-slice 모서리(소스 px) |
|---|---|---:|---|
| M01 | `town-dialogue`, `town-dialogue-tail` | 360×114, 54×42 | `townPopups.ts:359-362` 고객 말 카드. 판 좌우 24·상하 18, 꼬리는 별도. 밝은 판이므로 대사 글자를 짙은 갈색으로. |
| M02 | `crew-farewell` | 330×75 | `townPopups.ts:645` 해고 확인 대사. 좌우 24·상하 15, 글자 짙은 갈색. |
| M03 | `town-neon-chip`, `town-quote` | 240×42, 330×90 | `townPopups.ts:146-147,431-448`. 칩 좌우 18·상하 13; 인용 카드 좌우 24·상하 18. 기존 흰 글자 유지. |
| M04 | `ledger-chart`, `ledger-row` | 330×75, 330×64 | `econPopup.ts:68-74,152`. 차트는 정적 격자만, 값·막대는 코드에서 그림 위에 계속 그림. 행 판 좌우 24·상하 18. |
| M05 | `forge-bay`, `forge-cradle` | 990×360, 390×150 | `enhancePopup.ts:53,189`. 용광로는 전체 배경, 받침은 투하 부품 아래. 9-slice 없음. 버튼/가변 수치와 별도로 둔다. |

9장 전체 동시 RGBA 상한은 **2,274,432B**지만 실제로는 해당 팝업에 쓰는 그림만 올린다. 화면을 닫을 때 내려야 한다. 프로덕션 코드 배선은 CODE 작업이다.

## 중 6~10묶음 (M06~M10)

생성: `python3 asset_prompts/ART87/build_medium_06_10.py`. [지도·섬 정보·격납고 실화면 확인본](../../../../../asset_prompts/ART87/medium-06-10-game-proof-390.png)은 WebKit iPhone DPR3 폭390 화면과 새 그림을 함께 놓은 배선 전 미리보기다. M08의 기존 지도 배는 ART67 `ui/map/ship-icons/{s,m,l}-{n,ne,e,se,s,sw,w,nw}.png` **24/24**가 있으므로 추가 그림이 필요 없다.

| ID | 키 (`v2/ui/audit/`) | 소스 px | 배선 위치·9-slice |
|---|---|---:|---|
| M06 | `map-underlay` | 360×400 | `mapPopups.ts:183` 지도 바깥 여백의 조용한 하늘. 지도 섬이 중복되지 않도록 섬 실루엣 없음. 화면 크기까지 전체 확대보다 9-slice 좌우 45·상하 45px 권장. |
| M07 | `map-route-cable`, `map-route-chip`, `map-pin` | 700×18, 120×48, 48×60 | `mapPopups.ts:186-274,520-616`. 항로 선은 동적 두 끝점 사이 거리·각도로 늘리고, 경로 상태별 색은 별도 코드 오버레이. 칩 9-slice 좌우 15·상하 15px; 핀은 고정 크기. 수치·문자는 코드 유지. |
| M08 | 새 파일 없음 | 기존 72×72×24장 | 지도 배는 ART67 8방향 시트(3크기)를 필수 적재하고 코드 원 대체가 보이지 않게 한다. |
| M09 | `isle-card-sky`, `isle-name-ribbon` | 330×250, 330×78 | `islePopup.ts:79,99`. 기존 섬 카드가 성공적으로 뜨면 하늘은 뒤에만 남고, 그림 실패 때 배경으로 사용. 이름띠 9-slice 좌우 24·상하 18px, 별도 코드 글자. |
| M10 | `hangar-berth-cargo`, `hangar-berth-scout`, `hangar-berth-combat` | 각 450×300 | `hangarPopups.ts:723-725` 빈 배 칸 판. 각 역할의 작은 바닥 문양만 다르며 배·상태·글자는 별도. 셋 중 필요한 유형만 업로드. 9-slice 없음. |

9장 전체 동시 RGBA 상한 **2,713,920B**. M06·M09 하늘은 기존 그림 뒤의 안전장치 성격이므로, 로딩 실패시의 단색 바탕까지 완전히 없애려면 CODE 배선이 필요하다. M10의 실제 격납고는 이미 ART15 내부 그림이 있으므로 빈 칸 판을 그 위에 적용할 때는 칸 크기에 맞춰 배경 충돌 없이 잘라야 한다.

## 중 11~15묶음 (M11~M15)

생성: `python3 asset_prompts/ART87/build_medium_11_15.py`. [배 선원·전투 보고·섬 공격 실화면 확인본](../../../../../asset_prompts/ART87/medium-11-15-game-proof-390.png)은 WebKit iPhone DPR3 폭390 화면과 새/기존 그림을 함께 표시한 배선 전 확인본이다.

| ID | 새 키 (`v2/ui/audit/`) 또는 재사용 | 소스 px | 배선·9-slice |
|---|---|---:|---|
| M11 | `crew-seat`, `crew-role-strip` | 300×180, 300×36 | `shipDetail.ts:269,284`. 좌석 판 좌우 24·상하 20px, 직책 띠 좌우 18·상하 10px. 초상·직책 글자는 현재대로 별도. |
| M12 | 새 파일 없음: `v2/ui/grade/grade-frame-{C,B,A,S}.png`, `badge-cargo.png`, `badge-combat.png`, `v2/ui/raid/star-{full,empty}.png` | 기존 파일 | `shipDetail.ts:228,273,285`의 문자 별은 ART88 별 그림을 30×30 기기 px 안으로 축소. 역할 배지는 ART76 그림 재사용. |
| M13 | 새 파일 없음: `v2/ui/raid/star-{full,empty}.png` | 144×144 | `CombatScene.ts:435-436`는 이미 ART88 결과 별로 배선됨. 적재 완료 전 문자 별은 짧은 로딩 안전장치. |
| M14 | `combat-class-frame` | 72×72 | `CombatScene.ts:204-205`의 어두운 원+황동 원 테를 대체하는 속 빈 황동 톱니 링. 기존 함종 그림 위/안에 1:1 배치, 9-slice 없음. |
| M15 | 새 파일 없음: M13 별 재사용 | 기존 파일 | `reportsPopup.ts:31,65-66` 문자 별을 ART88 별 그림으로 배선. 피해 막대는 UI21 전체 진행 바 적용 범위라 중복 제작하지 않음. |

새 3장 전체 RGBA **279,936B**. 실제 게임 선원 탭에는 칸이 2개 보이므로 작은 크기로 재사용한다. 코드에 새 키를 배선하지 않은 상태이며, M12/M15의 문자 별 교체도 CODE 작업이다.

## 중 16~20묶음 (M16~M20)

생성: `python3 asset_prompts/ART87/build_medium_16_20.py`. [대표·공방·레벨 목표·노선 실화면 확인본](../../../../../asset_prompts/ART87/medium-16-20-game-proof-390.png)은 WebKit iPhone DPR3 폭390에서 캡처했다. 목표 창의 M17 삽화만 기존 하늘색 실루엣 칸에 미리 배치했으며 프로덕션 코드는 그대로다.

| ID | 새 키 또는 확인한 기존 키 | 소스 px | 배선·상태 |
|---|---|---:|---|
| M16 | 새 파일 없음: `v2/chars/v2/reps/{green,lumina,canyon,volcano}-{chief,engineer}-{normal,smile,worry}.png` | 기존 24장 | `requestPopups.ts`·`islePopup.ts`가 `ensureReps`로 적재. 확인본에서 실제 섬 대표 초상 표시. |
| M17 | `v2/ui/audit/workshop-level-card` | 174×216 | `workshopPopups.ts` 다음 단계 목표의 밝은 하늘색 58×72 논리 칸을 대체. 1/3배, 9-slice 없음. 기존 단계 실루엣 대신 발전 삽화로 사용. |
| M18 | 새 파일 없음: ART85 본채·ART93 `workshop/parts-factory/line-s1..s4` | 라인 시트 800×120 | `workshopBench.ts`가 현재 단계 본채·라인 시트를 적재. 코드 화로·톱니·망치는 적재 실패 안전장치. |
| M19 | 새 파일 없음: ART93 라인 시트 | 800×120, 프레임당 200×120 | `workshopChips.ts:buildLines`가 추가 칸에 같은 단계 라인 시트의 프레임을 그림. 화면의 2·3번 칸을 확인. |
| M20 | 새 파일 없음: M04 `v2/ui/audit/ledger-row` 재사용 | 330×64 | `routePopup.ts`·`lanePopup.ts` 항로 장부 행에 9-slice 좌우 24·상하 18px. 내용 글자·진행 막대는 별도. |

M16의 실제 섬 ID는 `green`, `lumina`, `canyon`, `volcano`이다. 새 M17 그림 RGBA **150,336B**. M20 장부 행의 코드 배선과 M17 하늘색 판 교체만 CODE 작업으로 남고, M18/M19는 이미 코드가 시트를 사용한다.

## 중 21~22묶음 (M21~M22)

새 파일·9-slice 없음. M21 `shipTypeRel()`이 가리키는 9종의 대형 그림과 축소판 **각 9/9 존재**를 확인했다. `hangarPopups.ts:ensureArt`는 현재 보유한 함종만 GPU에 올리고, [실제 격납고 화면](../../../../../asset_prompts/ART87/medium-21-22-hangar-game-390.png)에서 쾌속정·포함·과수 화물선 3종이 각자 모습으로 표시된다(WebKit iPhone DPR3, 폭390, 콘솔 오류 0). M22 `ambientShips.ts`는 기존 종류의 배를 섬 앞뒤 연출에 의도적으로 재사용하며 새 그림/추가 GPU가 필요 없다. [섬 화면 확인본](../../../../../asset_prompts/ART87/medium-21-22-island-game-390.png). 적재 지연 때의 M21 정찰정 틴트 안전장치는 코드에 남아 있으므로, 항시 제거할지는 CODE 작업에서 판단한다.

## 하 우선 5묶음 (L10/L12/L01/L08/L09)

[섬·로드맵 실화면과 새 그림 확인본](../../../../../asset_prompts/ART87/low-visible-game-proof-390.png)은 WebKit iPhone DPR3 폭390에서 캡처한 게임 화면에 새 그림 견본을 붙인 배선 전 확인본이다. 콘솔 오류 0. 생성: `python3 asset_prompts/ART87/build_low_visible.py`.

| ID | 키·상태 | 소스 px | 배선·9-slice |
|---|---|---:|---|
| L10 | 새 `ropeway-cable`, `ropeway-pulley`; 기존 `workshop/smoke.png`·`workshop/smoke/puff-*` | 600×18, 36×36 | `WorkshopScene.ts:1018-1032`의 두 줄 로프를 로프 1장으로 대체해 두 끝점 거리·각도로 배치. 양 끝 도르래는 12×12 논리 px. 터미널 밑 구름 부분은 브리프대로 CODE 작업 중이라 수정·제작 제외. 기존 연기 시트 재사용. 9-slice 없음. |
| L12 | 새 `roadmap-cable` | 9×90 | `roadmapPopup.ts:150` 세로줄의 바탕. 가변 높이 9-slice 좌우 2·상하 12 소스 px; 가운데만 늘림. |
| L01 | 기존 `ui/v2/panel-wood`, `button`, `bar-top` | 기존 | `BaseScene.ts` 공통 팝업 판은 v2 파일 보유. 로딩 실패 크림판은 조건부 안전장치. 새 그림·9-slice 없음. |
| L08 | 기존 `sky/clouds-far`, `cloud-sea`, `stars`, `sun`, `moon` | 기존 | `skyBackdrop.ts` 하늘·구름·별 시트 재사용. 점/단색 바탕은 로딩 실패 또는 동적 밤 연출. 새 그림 없음. |
| L09 | 기존 `workshop/weather/rain`, `snow`, `splash` 및 `workshop/terminal/people/rain/splash`, `snow-land` | 기존 | 날씨 시트 적재 유지. 작은 직선/점은 시트 실패 안전장치. 새 그림 없음. |

새 3장 전체 RGBA **51,624B**. 로프·로드맵은 아직 코드에 연결되지 않았으므로 실제 화면에서는 원래 코드 선이 보인다. 그림은 대상 장면 진입 때만 적재하면 된다.

## 하 조건부 5묶음 (L02~L06)

새 그림·추가 GPU·9-slice 없음. [실제 섬·주점 화면과 기존 그림 확인본](../../../../../asset_prompts/ART87/low-conditional-02-06-game-proof-390.png)은 WebKit iPhone DPR3 폭390 캡처다. 이 다섯 코드는 그림 적재 실패 때만 대체 도형을 그린다.

| ID | 확인한 기존 키/경로 | 결과 |
|---|---|---|
| L02 | `ui/icons/*.png` v2, `src/ui/icons.ts` | `resBar.test.ts`의 전수 검사로 누락 0. v1 8종은 비상 경로만 남음. |
| L03 | `chars/v2/bell/{normal,smile,worry,...}.png` | `bellAlive.ts`가 표정별 파일을 적재·재그림. 실제 섬 벨 안내에서 그림 표시. |
| L04 | `ui/icons/mood-{joy,ok,sad,angry}.png` | 4/4 존재. `moodFace.ts`는 그림 우선. |
| L05 | `ui/claim/{claim-btn,claim-btn-pressed,claim-btn-sm,claim-glow}.png`, `ui/icons/hourglass*.png` | 받기 판 4/4 및 모래시계 시트 존재. `claimButton.ts`는 그림 우선. |
| L06 | `ui/grade/{badge-combat,badge-cargo,grade-frame-C,grade-frame-B,grade-frame-A,grade-frame-S}.png` | 6/6 존재. `gradeBadge.ts`는 그림 우선. |

## 하 마지막 3묶음 (L07/L11/L13)

새 그림·추가 GPU·9-slice 없음. [프롤로그·터미널 실화면 확인본](../../../../../asset_prompts/ART87/low-final-game-proof-390.png)은 WebKit iPhone DPR3 폭390 캡처이며 콘솔 오류 0이다.

| ID | 확인한 기존 키/경로 | 결과 |
|---|---|---|
| L07 | `v2/prologue/01..04.png` | 4/4 존재하며 `public/data/prologue.json`의 컷 경로가 모두 v2를 가리킴. `PrologueScene`은 현재 컷만 적재하고 이전 컷을 내린다. 하늘색 사각형은 파일 자체가 없을 때만 보이는 안전장치. |
| L11 | `workshop/terminal/people/{traveler,merchant,child,elder,porter-a,porter-b}.png` | ART32 보행 시트 6/6 존재. `terminalLife.ts`가 우선 적재·표시한다. 코드 도트는 그림 로딩 전 안전장치다. 현행 생성자는 fallback 캔버스 텍스처를 먼저 만들어 두므로, 불필요 GPU가 남는지는 CODE 성능 점검 대상이다. |
| L13 | `public/assets/fx/{sparkle,steam,hammer-hit,confetti,coin-pop,tap-finger}.png` | 효과 시트 6/6 존재. `ui/fx.ts`는 시트가 적재됐을 때 그림을 사용한다. `dockBuild.ts`의 일시적 3px 먼지·나사는 현재 동적 효과 유지. |
