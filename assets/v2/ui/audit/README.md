# ART87 첫 상 5묶음 — 코드 배선 안내

`md_docs/art/TEMP-ART-LIST.md`의 H03/H04/H05/H06/H10을 대체하는 새 그림이다. PNG+무손실 WebP, 텍스트 없음, 알파 0/255. 기본 밝은 양피지는 현재 코드의 어두운 글자색(`#3A2416` 등)을 그대로 읽게 한다. 제작: `python3 asset_prompts/ART87/build_first_five.py`.

| ID | 파일 키(`v2/ui/audit/`) | 소스 px | 코드 자리·권장 조립 |
|---|---|---:|---|
| H03 | `goal-block` | 540×60 | `workshopHud.ts:343` 목표 막힘 줄. 현재 논리 약 180×20에 1/3배. 9-slice 모서리 좌/우 30px·상/하 18px, 가운데만 늘림. |
| H04 | `bubble-world`, `bubble-world-tail` | 330×90, 42×33 | `speechBubble.ts:23-30`. 말풍선은 최대 논리 110px 폭에 1/3배, 9-slice 좌/우 24px·상/하 18px. 꼬리는 현재 `tailX` 위치에 따로 이동(1/3배). |
| H05 | `bubble-bell`, `bubble-bell-tail` | 360×120, 42×33 | `bellBlock.ts:38-41`. 판 크기를 현재 `bw×bh`에 맞춰 9-slice 좌/우 36px·상/하 24px, 꼬리 기준은 현재 `ty`. 그림과 글자는 별도 객체. |
| H06 | `bubble-client` | 360×120 | `craftView.ts:296-300`. 고객 말 상자 `w×h`, 9-slice 좌/우 36px·상/하 24px. 현재 코드에는 꼬리가 없으므로 추가하지 않는다. |
| H10 | `scroll-rail`, `scroll-thumb` | 12×96, 12×72 | `uiKit.ts:83-88`. 1/3배로 논리 폭 4px. 높이 가변 9-slice 좌/우 3px·상/하 12px. `scrollThumb()`이 계산한 y/h를 그대로 사용. |

소스 전체 RGBA GPU **613,152B**(8장 모두 업로드 때). 실제 화면에서는 공방에 필요한 판만 적재하고 팝업이 닫히면 해제한다. [확인본](../../../../../asset_prompts/ART87/first-five-game-proof-390.png)은 WebKit iPhone DPR3의 실제 S2 공방 장면에 임시 장착한 390px 캡처다. **프로덕션 코드 연결은 CODE 작업**이다. UI21 진행 바와 터미널/타워 코드는 건드리지 않는다.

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
