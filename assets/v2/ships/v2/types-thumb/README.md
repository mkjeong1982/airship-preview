# GPU5 — 비행정 종류 축소판(카드용)

`../types/*.png`(ART63 + ART75 축·허브)를 가로 200px으로 줄인 것(LANCZOS, 알파 0/255 유지) — 조립 창·테크트리 종류 카드 전용(최대 표시 ≈ 172 기기 px). ART75에서 scout·freighter까지 추가해 9종을 같은 방식으로 만들었다.
큰 그림(격납고·상세)은 원본 그대로. 본체를 바꾸면 `python3 asset_prompts/ART75/build_type_props.py`로 축소판을 다시 만든다. 회전 날개는 본체·축소판에 그리지 않고 ART47 시트로 겹친다.
