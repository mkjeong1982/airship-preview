# ART101 무장 탭·WEAPON-INFO 그림 키

PNG를 원본으로 사용한다. WebP는 같은 그림의 무손실 배포본이다. 모두 RGBA 알파 0/255이며 글자는 그림에 없다. iPhone DPR 3의 실제 최대 표시 크기에 맞췄다.

| 파일 키 (`public/assets/v2/` 아래) | 수량·원본 px | 바꿀 자리(게임 논리 px) | 현재 연결 상태 |
| --- | ---: | --- | --- |
| `ui/icons/arm.png` | 1×144² | 제작 [무장] 탭 22, 무장 도움말 최대 48 | 기존 `icons.ts` 키를 교체해 연결됨. 비행선 상세 [무장] 탭은 현재 글자만 있으므로 코딩 워커가 아이콘을 추가해야 함. |
| `ui/weapons/{cannon,rocket,harpoon,plate,flak,torpedo}-{1,2,3}.png` | 18×168² | WEAPON-INFO 맨 위 무기 56, 제작 카드 52 | 기존 `weaponRel` 키를 같은 경로로 교체해 연결됨. ART92 승인 원화의 168px 출력. |
| `ui/weapon-info/recommend/{gunboat,destroyer,guard,frigate,freighter}.png` | 5×72² | WEAPON-INFO 잘 맞는 비행선 줄 24 | 코딩 워커 연결 필요. `weaponInfo.best`의 함종 키와 일치. guard·frigate는 같은 기존 호위함 그림을 각각 출력. destroyer는 기존 courier 함종 그림 사용. |
| `ui/weapon-info/stats/{attack,defense,effect,upgrade,time,gain}.png` | 6×48² | WEAPON-INFO 성능·다음 등급·제작 시간·전투력 줄 16 | 코딩 워커 연결 필요. 각각 `wiStats` 공격·방어·특수효과, `wiNext`, `wiCost`, `wiGain` 앞. |

`ui/icons/help.png` 공용 [?] 단추는 그대로 쓴다. 추천·성능 아이콘은 현재 WEAPON-INFO 창에 그림 자리가 없어서 실제 화면 확인본에는 연결된 무기 그림만 보인다. 코딩 워커가 본문 줄의 여백과 키를 연결하면 된다.

GPU RGBA8 증분은 기존 18×144² 무기 그림을 168²로 바꾼 539,136B + 추천 103,680B + 성능 55,296B = **698,112B(0.666MiB)**. 기존 `arm.png`는 144² 유지해 증분 0B. 추천·성능 그림은 WEAPON-INFO 진입 시 로드/닫을 때 해제해야 한다.
