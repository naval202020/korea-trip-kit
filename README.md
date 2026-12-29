# Korea Trip Kit — MVP 2종 (EN / JA PWA)

외국인 한국 여행객을 위한 무료 미니 웹툴 PWA. 프레임워크·빌드 의존성 없는 순수 정적 HTML/CSS/JS 한 파일씩으로, GitHub Pages에 그대로 올리면 바로 배포된다.

1. **즉시 면세 계산기 (Tax Refund / 免税還付計算)** — 2026년 공식 기준과 Global Tax Free 공개 환급요율표(80구간) 기반 예상 환급액·실부담액·구간 판정, 이번 여행 누적 즉시환급 사용액(`localStorage`)과 남은 체류 한도 실시간 계산.
2. **한글 보여주기 카드 (Show Korean Cards / 見せる韓国語カード)** — 택시·식당/카페·쇼핑/면세·호텔/도움 4개 카테고리 × 10장 = 40장(한글 + 의미 + 영어 로마자 / 일본어 가타카나 읽기), **커스텀 택시 목적지 카드**, 풀스크린 고대비 모달(초특대 한글 + 큰 닫기 버튼), 즐겨찾기(`localStorage`).

## 현재 배포 상태 (2026-12-29)

- GitHub 공개 저장소: https://github.com/naval202020/korea-trip-kit
- 라이브 URL (GitHub Pages, `main` / root): https://naval202020.github.io/korea-trip-kit/
- **`trip.moajoo.com` 커스텀 도메인 연결 완료**(`CNAME` 커밋, 2026-12-29 https 200 확인). `canonical`·`hreflang`·`og:url`·`sitemap.xml`·`robots.txt`의 URL은 `https://trip.moajoo.com/` 기준이다.
- 저장소에는 배포 파일만 올라간다(`tests/`, `preview-*.png`는 `.gitignore`로 제외).

## 구성

```
korea-trip-kit/ (저장소 루트)
├── .nojekyll                # GitHub Pages Jekyll 처리 생략
├── .gitignore               # tests/, preview-*.png 제외
├── index.html               # 언어 선택 허브 (EN/日本語 자동 안내 배너 + 카드, 브라우저 언어 감지)
├── en/index.html            # 영어권 메인 앱 (탭: Tax Refund | Korean Cards)
├── ja/index.html            # 일본어 메인 앱 (탭: 免税計算 | 見せる韓国語カード)
├── manifest.json            # 루트 PWA 매니페스트
├── en/manifest.json         # EN 매니페스트 (lang=en, start_url=./)
├── ja/manifest.json         # JA 매니페스트 (lang=ja, start_url=./)
├── sw.js                    # 루트 스코프 서비스워커 (3개 페이지 + 아이콘 오프라인 캐시)
├── icon-192.png / icon-512.png   # PIL 자체 제작 아이콘 (세금계산 카드 ₩ + 한글 카드 한)
├── ads.txt                  # google.com, pub-1495069917781979, DIRECT, f08c47fec0942fa0
├── robots.txt               # Allow: / + Sitemap
├── sitemap.xml              # /, /en/, /ja/ + hreflang en/ja/x-default
├── preview-en-calc.png      # 미리보기 (390×844 @2x)
├── preview-en-card-modal.png
├── preview-ja-calc.png
├── preview-ja-cards.png
└── tests/
    ├── make_icons.py        # 아이콘 생성 스크립트 (PIL)
    ├── verify_app.py        # 계산기 단위 테스트 + Playwright 모바일 검증 + 미리보기 캡처
    └── verify-results.json  # 마지막 검증 결과 (64/64 PASS)
```

### 공통 SEO·수익화 탑재 (3개 HTML `<head>` 모두)
- GA4 `G-H9KWKE380S` (gtag.js + config) — `saju.moajoo.com`/`ksaju.moajoo.com`과 동일
- AdSense `ca-pub-1495069917781979` (adsbygoogle.js, `crossorigin="anonymous"`)
- `<title>`, `<meta name="description">`, `canonical`, `hreflang` (en / ja / x-default, `https://trip.moajoo.com/` 기준), Open Graph + Twitter card, `manifest`, `theme-color`, apple-touch-icon
- 과장·확정 문구 없이 "예상/추정"임을 명시, 푸터에 참고용 안내·제휴 고지(Disclosure) 포함

### `localStorage` 키
- EN: `ktk_en_used` (누적 즉시환급 사용액), `ktk_en_dest` (커스텀 택시 목적지), `ktk_en_favs` (즐겨찾기 ID 배열)
- JA: `ktk_ja_used`, `ktk_ja_dest`, `ktk_ja_favs`

## 공식 사실 기준 (2026-12-29 확인)

### 즉시환급(Instant Tax Refund) 요건 — 외국인관광객 등에 대한 부가가치세 및 개별소비세 특례규정 제6조(2) [시행 2026-01-02, 대통령령 제35947호]

| 항목 | 기준 |
| --- | --- |
| 1회 최소 결제액 | **₩15,000 이상** (부가세 포함, 영수증 1장 기준 — 같은 매장이라도 나눈 영수증 합산 불가, 시행규칙 제2조) |
| 1회 최대 결제액 | **₩1,000,000 미만** — 정확히 ₩1,000,000은 즉시환급 불가(공항·시내 환급 대상) |
| 체류 기간 총 한도 | 입국 후 즉시환급을 받은 구매액 합계 **₩5,000,000 이하** |
| 대상 | 국내 소득이 없는 비거주 외국인(체류 6개월 미만), 해외 2년 이상 거주·국내 체류 3개월 이하 재외국민. 외교관·주한미군·국내 취업자 제외 |
| 반출 기한 | 구매일부터 **3개월 이내**, 미개봉·미사용 상태로 국외 반출(출국 시 세관 확인) |
| 절차 | "Tax Free" 매장에서 **여권 제시** → 환급액 차감된 가격 결제 |
| 제외 | 면세품, 개봉·사용한 물품, 세관 확인 불가 서비스(조리 음식 등), 대리인·법인 명의 구매 |

2024-01-01에 한도가 1회 50만→100만원, 총 250만→500만원, 최저 3만→1.5만원으로 확대되었고 **2026년에도 동일**하다. 일반(공항) 환급은 구매 금액 상한이 없고, 시내 환급은 1회 **₩6,000,000 이하**(₩6,000,000 **초과**는 공항 환급 전용)이다.

- 앱 분기(EN·JA 동일): `amount > ₩6,000,000` → `airportOnly` 배지(`Airport refund only` / `空港還付のみ`), `₩1,000,000 ≤ amount ≤ ₩6,000,000` → `singleLimit` 배지(`Airport / downtown refund needed` / `空港・市内還付が必要です`). 정확히 ₩6,000,000은 시내 환급 가능(`singleLimit`), ₩6,000,001부터 `airportOnly`다.

### 환급 구간표 — Global Tax Free 공개 환급요율표 (80구간, 2026-12-29 원문 확인)
- 원문: `https://merchant.gtfetrs.com/serviceGuide/refund_table` — 80개 구간을 `BANDS` 배열로 그대로 옮겨 사용.
- 주요 구간: ₩15,000~29,999 → ₩1,000 · ₩30,000~49,999 → ₩2,000 · ₩50,000~74,999 → ₩3,000 · ₩75,000~99,999 → ₩5,000 · ₩100,000~124,999 → ₩7,000 · ₩300,000~324,999 → ₩19,000 · ₩500,000~549,999 → ₩35,000 · ₩1,000,000~1,099,999 → ₩75,000 · ₩5,000,000~5,099,999 → ₩390,000.
- **₩6,000,000 이상**: 부가세(VAT = 결제액 ÷ 11)의 90%, ₩100 단위 이하 절사.
- 수수료: 결제액에 포함된 부가세는 약 1/11(9.09%)이고, 환급 대행사가 국세청장 승인 수수료를 공제하므로 전액이 돌아오지 않는다. Global Blue·Easy Tax Refund·NICE·CubeRefund 등은 자체 요율표를 쓰므로 수백~수천 원 차이가 날 수 있다 → 앱에 "예상치이며 영수증·환급 전표가 최종" 고지 표시.

### 공식 출처
- VisitKorea (한국관광공사) — Comprehensive Tax Refund Guide: `https://english.visitkorea.or.kr/svc/contents/infoHtmlView.do?vcontsId=248765` (2025-10-20 게시, 즉시환급 ₩15,000 이상·1회 100만 미만·총 500만 이하)
- 국가법령정보센터 — 외국인관광객 등에 대한 부가가치세 및 개별소비세 특례규정 제6조(2) [시행 2026-01-02]: `https://law.go.kr/lsLinkCommonInfo.do?lsJoLnkSeq=1031600355`
- Global Tax Free — 환급요율표: `https://merchant.gtfetrs.com/serviceGuide/refund_table`
- 교차 확인(참고): VisitSeoul Tax Refund (`https://english.visitseoul.net/Tax-Refund`), 연합뉴스 2023-11-27 한도 상향 보도, Global Tax Free 즉시환급 안내(`https://web.gtfetrs.com/zksi?lang=ko`)

## Creatrip 제휴 링크 (`AFF-09glg1c`, 기존 검증 URL만 재사용)

내부 기록에서 실제로 확인된 URL만 사용했고, 추측 URL은 넣지 않았다. 모두 `target="_blank" rel="sponsored nofollow noopener"` + 하단 제휴 고지(Disclosure) 포함.

| 언어 | 위치 | URL |
| --- | --- | --- |
| EN | Orai BBQ — Gwangjang Market | `https://creatrip.com/en/spot/13297?utm_source=AFF-09glg1c&aff_id=AFF-09glg1c` |
| EN | All Day Fresh — Lotte World Mall | `https://creatrip.com/en/blog/14238?utm_source=AFF-09glg1c&aff_id=AFF-09glg1c` |
| JA | 昌信ユッケ 4号店 — 広蔵市場 | `https://creatrip.com/ja/spot/13300?utm_source=AFF-09glg1c&aff_id=AFF-09glg1c` |
| JA | オライドゥンシム — 広蔵市場 | `https://creatrip.com/ja/spot/13297?utm_source=AFF-09glg1c&aff_id=AFF-09glg1c` |
| JA | 韓国レストラン予約代行 | `https://creatrip.com/ja/spot/13204?utm_source=AFF-09glg1c&aff_id=AFF-09glg1c` |

## 검증 결과 (2026-12-29, `tests/verify_app.py`)

실행: `cd work/korea-trip-kit && LD_LIBRARY_PATH=/workspace/.local/chromelibs/usr/lib/x86_64-linux-gnu python3 tests/verify_app.py`
→ **64 / 64 PASS** (`tests/verify-results.json`)

| 구분 | 결과 |
| --- | --- |
| 계산기 단위 테스트 (EN·JA 각 38케이스) | PASS — 0·1·14,999(미달+needMore=1)·15,000/29,999/30,000/50,000/75,000/100,000/125,000/300,000/500,000/950,000/999,999 구간 경계, 1,000,000(초과→공항/시내), 5,000,000, 5,999,999, **6,000,000(정확히→`singleLimit` 시내 가능, 90% VAT ₩490,900)**, **6,000,001·8,000,000·10,000,000(`airportOnly` 공항 전용)**, 누적 사용 4,900,000·4,900,001·5,000,000·4,000,001·4,000,002·4,500,000·4,500,001 경계 |
| 구간표 구조 검증 (EN·JA) | PASS — 80구간 연속(15,000~5,999,999), 각 구간 양끝 환급액 일치, 상수 15000/1000000/5000000/6000000 |
| `/en/`, `/ja/`, `/` 모바일 390×844 | PASS — 콘솔 에러 0, 페이지 에러 0, 가로 넘침 0px (`scrollWidth - innerWidth`) |
| 탭 전환 | PASS — Tax Refund ↔ Korean Cards, `/ja/` 免税計算 ↔ 見せる韓国語カード |
| 계산기 UI 동작 | PASS — 100,000 → ₩7,000/₩93,000/7.0%, 원탭 15,000·1,000,000, 14,999 미달 문구, 300,000 → ₩19,000, **6,000,000 정확히 → `Airport / downtown refund needed`·시내 안내 문구, 6,000,001·8,000,000 → `Airport refund only` / `空港還付のみ` + 공항 전용 안내 문구, 접이식 안내 문구에 "over ₩6,000,000 can be refunded at the airport only" / "₩6,000,000 を超える購入は空港の還付窓口のみ" 반영 확인**, 누적 추가 버튼 → `localStorage` 저장·남은 한도 ₩4,900,000, 4,950,000 입력 시 초과 판정, 리셋 |
| 카드 4카테고리 | PASS — EN·JA 각 taxi/food/shopping/hotel 10장씩 총 40장 |
| 커스텀 택시 카드 | PASS — EN `Myeongdong Station Exit 6` / JA `明洞駅 6番出口` → "기사님, 여기로 가 주세요:" 카드 생성 + 모달 표시 |
| 풀스크린 모달 | PASS — 60px 한글 표시, 닫기 버튼·Escape 닫힘, 긴 문장(h10) 자동 축소 피팅 |
| 즐겨찾기 | PASS — 별 토글 → `ktk_en_favs=["f04"]`, ★ Saved 칩에 1장 |
| 제휴 링크 | PASS — EN 2곳(+고지 링크), JA 3곳, 모두 `AFF-09glg1c` + `rel="sponsored nofollow noopener"` |
| PWA/오프라인 | PASS — `sw.js` 활성(scope `/`), **오프라인 전환 후 `/en/` 새로고침 시 캐시에서 정상 로드(카드 40장)** |
| 루트 허브 | PASS — ja-JP 브라우저에서 자동 안내 배너(`./ja/`) + JA 카드 최상단 배치, EN 카드 클릭 → `/en/` 이동 |

미리보기 캡처(390×844 @2x):
- `work/korea-trip-kit/preview-en-calc.png`
- `work/korea-trip-kit/preview-en-card-modal.png`
- `work/korea-trip-kit/preview-ja-calc.png`
- `work/korea-trip-kit/preview-ja-cards.png`

## 배포 절차

1. (완료) GitHub 공개 저장소 `naval202020/korea-trip-kit` 생성, 배포 파일 push (`main`).
2. (완료) Settings → Pages → Deploy from branch `main` / `/` (root). 루트에 `.nojekyll` 빈 파일 포함.
3. (완료) Custom domain `trip.moajoo.com` 지정 → `CNAME` 파일 커밋 → Enforce HTTPS, 2026-12-29 https 200 확인.
4. 배포 후 `https://trip.moajoo.com/ads.txt`, `/robots.txt`, `/sitemap.xml`, `/sw.js`, `/en/`, `/ja/` 200 확인. Search Console에 `trip.moajoo.com` 속성 추가 후 sitemap 제출(placeholder URL `https://trip.moajoo.com/`은 이미 코드·sitemap·hreflang에 반영됨).
5. AdSense: ads.txt 반영 후 사이트 단위 게재 상태 확인. (광고 단위 `<ins>`는 미삽입 — 게재 승인 후 슬롯 ID로 추가)

## 유지보수 체크리스트
- 환급 한도·요율표 변경 여부를 분기 1회 재확인 (VisitKorea / law.go.kr / Global Tax Free). 표가 바뀌면 `en/index.html`·`ja/index.html`의 `BANDS`와 상수, 접이식 안내 문구, `tests/verify_app.py`의 `UNIT_CASES`를 함께 수정하고 재검증.
- 아이콘은 `python3 tests/make_icons.py`로 재생성.
- 페이지를 수정하면 `sw.js`의 `CACHE` 버전(`korea-trip-kit-v2` → `v3`)을 올려야 오프라인 캐시가 갱신된다.
