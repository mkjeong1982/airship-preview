# 글꼴 라이선스

게임에 들어가는 글꼴은 모두 **SIL Open Font License 1.1** 이다. 실제 파일은 `src/ui/fonts/*.woff2`
(게임에서 쓰는 글자만 남긴 서브셋 — `scripts/subset-fonts.py`), 빌드 때 번들에 포함된다.

| 파일 | 원본 | 저작권 | 비고 |
|---|---|---|---|
| `body-400.woff2`, `body-700.woff2` | Pretendard 1.3.9 (Regular·Bold) — https://github.com/orioncactus/pretendard | Copyright (c) 2021, Kil Hyung-jin, with Reserved Font Name **Pretendard** | 서브셋(수정본)이므로 OFL 의 예약 이름 규정에 따라 글꼴 내부 이름을 **"Airship Body"** 로 바꿈 |
| `galmuri11-400.woff2`, `galmuri11-700.woff2` | Galmuri11 2.40.3 (Regular·Bold) — https://github.com/quiple/galmuri | Copyright (c) 2019–2025 Lee Minseo | 예약 이름 없음, 서브셋 |
| `noto-naskh-arabic-400.woff2`, `noto-naskh-arabic-700.woff2` | Noto Naskh Arabic — https://github.com/notofonts/arabic | Copyright 2022 The Noto Project Authors | 대장장이 키우기의 서브셋 파일 재사용 |

## SIL Open Font License, Version 1.1 (요지)

- 글꼴을 게임·앱에 포함(번들)해 배포·판매하는 것은 허용된다. 글꼴 파일 **단독 판매는 금지**.
- 수정본(서브셋 포함)은 원본의 **예약 이름(Reserved Font Name)** 을 쓸 수 없다 → Pretendard 서브셋은 "Airship Body".
- 수정본도 같은 OFL 로 배포하며, 저작권 표기와 라이선스를 함께 둔다(이 파일).

전문: https://openfontlicense.org/open-font-license-official-text/
