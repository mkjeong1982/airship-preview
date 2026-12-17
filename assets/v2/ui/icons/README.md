# v2 아이콘

기본 PNG는 144×144 기기 px, 투명 알파 0/255, 동일 비율 축소만 사용한다. 작은 자리에서는 20·24·32 논리px(60·72·96 기기px)로 균등 축소한다. 글자·숫자는 그림에 포함되지 않는다.

ART97 예외: `time.png`와 `help.png`는 **96×96** 기기 px이다(이전 48×48).
시간 그림은 ART33 고해상도 원화에서 다시 만들었다. 도움 그림은 게임 전체 공용
원형 `[?]` 정보 단추로, HUD 골드 `[+]` 단추의 황동 테를 그대로 쓰고 중앙만
물음표로 바꿨다. 눌림 프레임은 없으며 코드는 위치·알파를 조정한다. 상점 시간
표시는 32 논리px, 주문 도움말은 28 논리px 자리이므로 화면 배치 변경은 없다.
두 장 GPU 합계는 기존 18,432B에서 73,728B로 증가한다.

| 파일 | 뜻 |
| --- | --- |
| `craft.png` | 망치+톱니, 제작 |
| `order.png` | 봉랍 두루마리, 주문 |
| `explore.png` | 망원경+나침반, 탐험 |
| `collect.png` | 부품 상자+위쪽 화살표, 받기 |
| `gold.png` | 금화 |
| `crystal.png` | 보라·청록 단일 마석 |
| `settings.png` | 설정 톱니 |
| `workshop.png` | 공방 지붕 |
| `level.png` | 파란 보석이 든 톱니 배지 |
| `hull.png` | ART8 정찰정 선체 레이어 |
| `engine.png` | ART8 정찰정 엔진·프로펠러 레이어 |
| `lift.png` | ART8 정찰정 기낭 레이어 |
| `ship.png` | ART8 정찰정 전체 측면 |
| `claim.png` | 반짝이는 별 상자 |
| `ad.png` | 황동 원판+재생 삼각형 |
| `plus.png` | 황동 원형 + 배지 |
| `dispatch.png` | 나침반과 바깥으로 나가는 화살표, 파견 |
| `crew.png` | 모자 쓴 선원, 선원 관리 |
| `sell.png` | 금화 주머니, 판매 |
| `variant-standard.png` | 톱니와 렌치, 기본 변형 |
| `variant-combat.png` | 교차한 대포와 칼, 전투 변형 |
| `variant-cargo.png` | 밧줄로 묶은 나무 상자, 수송 변형 |
| `stat-attack.png` | 포탄, 공격력 |
| `stat-defense.png` | 리벳 방패, 방어력 |
| `stat-cargo.png` | 상자 더미, 적재량 |
| `stat-speed.png` | 프로펠러와 바람 선, 속도 |
| `mat-windwood.png` | 초록 바람결 나무 토막, 바람나무 |
| `mat-cloudsilk.png` | 구름 무늬가 있는 하늘색 비단 두루마리, 구름비단 |
| `mat-embercore.png` | 안쪽 불씨가 빛나는 붉은 돌 핵, 화염핵 |
| `mat-wood.png` | 밧줄로 묶은 통나무 3개의 단면·나이테, 기본 목재 |
| `mat-metal.png` | 은회색 주괴 더미, 기본 금속 |
| `mat-mana.png` | 푸른 단일 결정, 기본 마력석 |
| `mat-food.png` | 빵·소시지·사과가 든 상자, 식량 |
| `mat-cloudore.png` | 하늘색 거친 광석, 구름 광석 |
| `mat-skyapple.png` | 붉은 사과와 초록 잎, 하늘 사과 |
| `mat-shinyfeather.png` | 은빛·하늘빛 깃털, 반짝 깃털 |
| `morale-happy.png` | 웃는 선원 얼굴, 신남 |
| `morale-ok.png` | 담담한 선원 얼굴, 보통 |
| `morale-grumpy.png` | 찡그린 선원 얼굴과 김, 불만 |
| `morale-angry.png` | 빨간 선원 얼굴과 번개, 폭발 |

`hull`·`engine`·`lift`·`ship`은 실제 정찰정 그림에서 잘라 균등 축소한 것이라 부품과 배의 생김새가 같다. 전체 RGBA8 메모리는 3,068,928바이트(3.07MB, 2.93MiB)다. 기존 아이콘과 텍스트 대체 연결은 코드 작업이다. ART23·ART26·ART28 재현 스크립트와 20·24 논리px 확인본은 각각 `asset_prompts/ART23/`, `asset_prompts/ART26/`, `asset_prompts/ART28/`에 있다.

## ART82 — 기본 재료 가독성

기존 목재는 32 기기 px에서 사다리, 금속은 회색 덩어리처럼 보여 같은 144×144 캔버스에서 다시 그렸다. 목재는 큰 원형 단면 두 개와 나이테·밧줄, 금속은 직선 모서리·윗면 하이라이트·리벳이 있는 주괴 두 개다. 마력석·바람나무·구름비단·화염핵·식량은 32px에서 형태와 색으로 구분되어 유지했다. 두 파일의 RGBA8 GPU 비용은 각각 82,944B, 합계 **165,888B**로 이전과 같다. `asset_prompts/ART82/build_mat_icons.py`가 새 원본·WebP와 32px HUD 확인본 `asset_prompts/ART82/mat-icons-proof-400.png`를 만든다. ART28 스크립트로 전체를 재생성할 때는 ART82 스크립트를 마지막에 실행한다.

## ART139 — 기본·특산 재료 10종 화풍 통일

ART135 귀한 재료 승인본과 같은 조명·외곽선으로 기본 4종·특산 6종을 다시 제작했다. 144×144 캔버스는 유지하고 물건만 그려 등급 테를 붙이지 않았다. `asset_prompts/ART139/source/`의 확정 시트 2장과 `build.py`가 원본이며, 이전 ART82 그림보다 우선한다. 실제 기본·특산 재료 창과 제작 창의 확인본은 `tasks/review-art139.png`에 있다. 10종 RGBA8 GPU 비용은 829,440바이트다.

## ART107 — 방어전 명령

`cmd-{over,shieldHit,turretHit,charge}.png`는 각각 방어막 과충전, 방어막 집중 포격, 포탑 조준, 돌격 명령의 전용 아이콘이다. 96×96px 원본을 명령 버튼에서 32×32 논리 px로 표시한다. 4장 RGBA8 비용은 147,456B이며 모두 알파 0/255이다. 키·실제 화면 확인본은 `asset_prompts/ART107/README.md` 참고.

## ART121 — 수출 특산물·항로 안전·호위

`export-gear.png`는 **황동 톱니와 끈으로 묶은 나사·볼트**, `route-safe.png`는 **초록 방패·구름길 체크**, `route-caution.png`는 **노랑 방패·느낌표**, `route-danger.png`는 **빨강 방패·갈고리 칼**, `escort.png`는 **화물선 옆을 나는 작은 전투정**이다. 항로 안전 세 단계는 같은 방패 외형 위에 색과 내부 실루엣을 모두 달리했다. 기존 섬 기분 아이콘은 재사용한다.

다섯 PNG는 각각 **72×72 기기 px**이며 화면에서는 **24 또는 36 논리 px**로 표시한다. 모두 글자 없이 알파 0/255, 합계 PNG **30,149B**, 생성 WebP **21,078B**, RGBA8 GPU **103,680B**(각 20,736B)이다. `python3 asset_prompts/ART121/build.py`로 재현하고 `python3 scripts/webp.py`로 무손실 WebP를 만든다. `tasks/review-art121.png`는 게임 경제 창의 목재 패널 캡처를 낮·밤 밝기로 사용해 **24px·36px 두 줄**로 표시한 **390px 폭 확인본**이다. 코드 연결은 UX3-C·INBOUND 후속 작업에서 진행한다.
