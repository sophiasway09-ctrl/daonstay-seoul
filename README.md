# 다온스테이 GEO 홈페이지 v1 (`daonstay-site/`)

다온스테이 서울(Daon Stay 01 · Daon Stay 02)의 **영문 정적(GEO 최적화) 홈페이지 패키지**입니다.
프레임워크·빌드 도구 없이 HTML · CSS · 이미지 · XML/TXT 파일만으로 동작하며, 어떤 정적 호스팅에도 폴더째 올리면 바로 배포됩니다.

- 사이트 콘셉트: "Stay together. Enjoy your own space."
- 지역 표기: Hapjeong · Hongdae, Mapo-gu, Seoul (정확한 도로명·번지·호수는 **싣지 않음** — 예약 후 Airbnb로 안내)
- 예약: 전부 Airbnb 링크로 연결 (이 사이트는 예약·결제를 받지 않음)
- 기준일: 2026-12-26

---

## 1. 폴더 구조

```
daonstay-site/
├── index.html                                  # 홈 (/, 브랜드 소개 · 01/02 비교 · 위치 · 가이드 · FAQ)
├── stay-01/index.html                          # Daon Stay 01 상세 (/stay-01/)
├── stay-02/index.html                          # Daon Stay 02 상세 (/stay-02/)
├── faq/index.html                              # FAQ 30문항 (/faq/)
├── guides/index.html                           # 가이드 목록 (/guides/)
├── guides/seoul-family-stay/index.html         # 가족·3세대 여행 가이드
├── guides/seoul-group-accommodation/index.html # 6~8인 단체숙소: 호텔 객실 vs 독채
├── guides/hongdae-vs-hapjeong/index.html       # 홍대 vs 합정 비교
├── guides/incheon-airport-to-hongdae/index.html# 인천공항 → 합정·홍대 교통 (AREX/6002/밴픽업)
├── assets/style.css                            # 공용 디자인 시스템 (모바일 우선, 프레임워크 없음)
├── assets/favicon.svg                          # 파비콘 (D 레터마크)
├── assets/images/*.jpg                         # 실제 다온스테이 01 사진 10장
├── sitemap.xml                                 # 사이트맵 (9개 URL)
├── robots.txt                                  # 검색봇 + AI 크롤러 허용, Sitemap 지정
├── llms.txt                                    # AI 어시스턴트용 요약 (Markdown)
└── README.md                                   # 이 문서
```

모든 내부 링크·이미지 경로는 **페이지 기준 상대경로**(`./stay-01/`, `../assets/...`)입니다. `https://sophiasway09-ctrl.github.io/daonstay-seoul/` 같은 하위 경로(GitHub Pages 프로젝트 사이트)와 커스텀 도메인 루트 배포 양쪽에서 모두 동작합니다.

---

## 2. 도메인 바꾸기 (1분)

지금은 GitHub Pages 주소 `https://sophiasway09-ctrl.github.io/daonstay-seoul` 이 들어가 있습니다. 커스텀 도메인이 정해지면 아래 한 줄로 전체 교체하세요.
(대상 파일: HTML 9개, `sitemap.xml`, `robots.txt`, `llms.txt`)

**macOS**
```bash
LC_ALL=C grep -rl 'https://sophiasway09-ctrl.github.io/daonstay-seoul' . | xargs sed -i '' 's#https://sophiasway09-ctrl.github.io/daonstay-seoul#https://실제도메인.com#g'
```

**Linux / WSL / Git Bash**
```bash
grep -rl 'https://sophiasway09-ctrl.github.io/daonstay-seoul' . | xargs sed -i 's#https://sophiasway09-ctrl.github.io/daonstay-seoul#https://실제도메인.com#g'
```

**PowerShell (Windows)**
```powershell
Get-ChildItem -Recurse -File | Where-Object { $_.Extension -ne '.jpg' } |
  ForEach-Object { (Get-Content $_.FullName -Raw) -replace 'https://sophiasway09-ctrl\.github\.io/daonstay-seoul','https://실제도메인.com' | Set-Content $_.FullName -Encoding UTF8 }
```

바꾼 뒤 터미널에서 확인:
```bash
grep -rn 'sophiasway09-ctrl.github.io' . | grep -v README.md   # 아무것도 안 나오면 완료
```

교체 후 `canonical`, `og:url`, `og:image`, JSON-LD의 `@id`/`url`, `sitemap.xml`, `robots.txt`의 Sitemap 주소가 모두 새 도메인으로 바뀝니다. GitHub Pages에서 커스텀 도메인을 쓰려면 저장소 루트에 `CNAME` 파일(도메인 한 줄)을 추가하세요.

---

## 3. 사진 교체·추가

### 지금 들어 있는 사진 — 다온스테이 01 (실제 사진 10장)
ChatGPT 라이브러리의 2026-11-27 초안(`daon-stay-preview.html`)에 base64로 박혀 있던 실제 숙소 사진 10장을 추출했고, 그중 침실 3장은 라이브러리의 `Daon_Stay_Warm_3_Photos.zip`(960×720)으로 고해상도·웜 톤 버전으로 교체했습니다.

| 파일 | 내용 | 크기 |
|---|---|---|
| `daon-stay-01-living-dining-kitchen.jpg` | 거실·다이닝(오렌지 벤치)·주방 | 677×508 |
| `daon-stay-01-bedroom-1-terracotta-headboard.jpg` | 침실 1 (테라코타 헤드보드) | 960×720 |
| `daon-stay-01-bedroom-1-door.jpg` | 침실 1 다른 각도 | 677×508 |
| `daon-stay-01-bedroom-2-loft-queen-beds-stairs.jpg` | 침실 2 (복층 로프트 퀸베드+계단) | 960×720 |
| `daon-stay-01-bedroom-2-lower-queen-stairs.jpg` | 침실 2 아래 침대·계단 | 677×508 |
| `daon-stay-01-bedroom-3-queen-bed.jpg` | 침실 3 (라이트 우드 헤드보드) | 960×720 |
| `daon-stay-01-bedroom-3-bedding-wall-lights.jpg` | 침실 3 침구·벽등 | 677×508 |
| `daon-stay-01-bathroom-1-orange-tiles.jpg` | 욕실 1 (오렌지 타일) | 677×508 |
| `daon-stay-01-bathroom-2-lavender-tiles.jpg` | 욕실 2 (라벤더 타일) | 677×508 |
| `daon-stay-01-bathroom-3-cream-tiles.jpg` | 욕실 3 (크림 타일) | 677×508 |

### 다온스테이 02 사진 (2026-12-26 추가 완료)
02(구 Casa Gemma) 사진은 공개 Airbnb 리스팅(`https://www.airbnb.com/h/daondaon`)의 사진 투어에서 받은 실제 사진 중 11장을 골라 넣었습니다. 세로 사진 4장은 4:3 갤러리 비율에 맞춰 크롭했고, 모두 1200px 폭 JPEG(62~273KB)로 재압축했습니다. 텍스트가 박힌 커버 이미지·개인 사진·화재용품 등은 제외했습니다.

| 파일 | 내용 | 크기 |
|---|---|---|
| `daon-stay-02-studio-overview.jpg` | 스튜디오 전체(식탁·주방·2층 퀸벤드) — 히어로·대표·og:image | 1200×800 |
| `daon-stay-02-queen-bunk-beds-ladder.jpg` | 퀸벤드 2개(상층·하층)·사다리 | 1200×900 |
| `daon-stay-02-lower-queen-bed.jpg` | 아래층 퀸베드·간접조명 | 1200×800 |
| `daon-stay-02-upper-queen-bed.jpg` | 위층 퀸베드 | 1200×800 |
| `daon-stay-02-queen-bunk-bed-and-kitchen.jpg` | 벤드 옆 주방 카운터 | 1200×800 |
| `daon-stay-02-kitchen-washer.jpg` | 주방(커피머신·전자레인지·세탁기) | 1200×800 |
| `daon-stay-02-dining-table.jpg` | 식탁·옷걸이·욕실 입구 | 1200×900 |
| `daon-stay-02-bathroom.jpg` | 전용 욕실(초록 타일·원형 거울) | 1200×800 |
| `daon-stay-02-shower.jpg` | 샤워실 | 1200×900 |
| `daon-stay-02-towel-rack.jpg` | 옷걸이·수건 선반 | 1200×900 |
| `daon-stay-02-courtyard.jpg` | 01·02 공용 마당(야간) | 1200×900 |

`stay-02/index.html` 히어로·갤러리·`og:image`/`twitter:image`/JSON-LD `image`(11장)에 반영했고, `index.html`의 두 유닛 카드 상단에 카드 사진(`.unit-photo`)을 넣었습니다. `llms.txt`에도 사진 안내를 추가했습니다. 새 사진을 바꿀 때는 같은 파일명으로 덮어쓰면 됩니다(4:3 비율 권장, 1200px 폭).

### 기존 01 사진 고해상도 원본이 있으면
같은 파일명으로 덮어쓰기만 하면 됩니다. HTML의 `width`/`height` 값은 실제 비율(4:3)만 맞으면 크게 상관없습니다.

---

## 4. 5분 만에 무료 배포하기

세 곳 모두 무료 플랜으로 HTTPS + CDN이 붙습니다. **Cloudflare Pages** 를 가장 추천합니다(드래그 배포, 빠름, 도메인 연결 쉬움).

### A. Cloudflare Pages (추천)
1. https://dash.cloudflare.com 로그인 → 왼쪽 **Workers & Pages** → **Create** → **Pages** → **Upload assets**
2. 프로젝트 이름(예: `daonstay-seoul`) 입력
3. `daonstay-site` **폴더 자체**를 끌어다 놓기 (폴더 안 파일들이 최상위에 오도록)
4. **Deploy site** → `https://<프로젝트>.pages.dev` 주소가 나옵니다
5. **Custom domains** → 도메인 연결 (도메인이 Cloudflare에 있으면 1클릭, 다른 등록기관이면 안내되는 CNAME 레코드 추가)
6. 도메인 연결 후 2번 섹션의 도메인 교체를 했다면 다시 업로드(또는 파일 교체 후 재배포)

### B. Netlify
1. https://app.netlify.com → **Add new site** → **Deploy manually**
2. `daonstay-site` 폴더를 드래그 → 배포 완료 (`https://<이름>.netlify.app`)
3. **Domain management** 에서 커스텀 도메인 연결

### C. GitHub Pages (현재 배포 방식)
1. 공개 저장소 `sophiasway09-ctrl/daonstay-seoul` 의 `main` 브랜치에 이 폴더(`daonstay-seoul-repo/`)를 push
2. **Settings → Pages → Deploy from a branch → main / (root)** 저장 (`.nojekyll` 파일 포함 → Jekyll 가공 없이 그대로 서빙)
3. 사이트 주소: `https://sophiasway09-ctrl.github.io/daonstay-seoul/` — 내부 링크가 상대경로라 하위 경로에서도 그대로 동작합니다.

### 배포 후 확인
- `https://도메인/` 홈이 열리고 이미지 10장이 보이는지
- `https://도메인/robots.txt`, `https://도메인/sitemap.xml`, `https://도메인/llms.txt` 가 열리는지
- 휴대폰에서 메뉴(가로 스크롤), 표(가로 스크롤), FAQ 접기/펼치기 동작

---

## 5. 검색엔진·AI 검색에 알리기

### Google Search Console
1. https://search.google.com/search-console → **속성 추가** → **도메인** → DNS TXT 레코드로 소유 확인 (또는 URL 접두어 방식)
2. **Sitemaps** → `sitemap.xml` 제출
3. **URL 검사**로 `/`, `/stay-01/`, `/stay-02/`, `/faq/` 를 각각 검사 → **색인 생성 요청**
4. 2~4주 뒤 **실적 → 검색 유형 → 생성형 AI** 메뉴에서 AI 요약/링크 노출을 확인할 수 있습니다(계정에 따라 표시 시점이 다름)

### Bing Webmaster Tools
1. https://www.bing.com/webmasters → **Add your site** (Google Search Console 가져오기 가능)
2. Sitemap 제출, URL 검사

### (선택) 네이버 서치어드바이저
영문 사이트라 우선순위는 낮지만, 원하면 동일하게 사이트맵을 제출할 수 있습니다.

### 색인 전 확인
- 모든 페이지에 고유 `<title>`, `<meta description>`, `<link rel="canonical">` 이 있습니다.
- `robots.txt` 는 Googlebot, Bingbot, OAI-SearchBot, GPTBot, ChatGPT-User, PerplexityBot, ClaudeBot, Claude-SearchBot, Google-Extended, Applebot 을 명시적으로 허용합니다.
- 1~2주에 한 번 Search Console **페이지 색인** 리포트에서 9개 URL이 색인되었는지 확인하세요.

---

## 6. `llms.txt` 와 스키마(JSON-LD)에 대한 정확한 안내

- **`llms.txt`**: AI 어시스턴트가 사이트를 요약해 읽도록 만든 공개 표준 제안서입니다. ChatGPT·Perplexity 등이 실제로 이 파일을 읽는다고 보장되지 않으며, 어디까지나 **보조 신호**입니다.
- **구조화 데이터(JSON-LD)**: 9개 페이지 모두 파싱 검증을 통과했습니다.
  - 홈: `WebSite`, `LodgingBusiness`, `Accommodation` ×2, `BreadcrumbList`, `FAQPage`
  - 01/02: `VacationRental`, `Accommodation`, `BreadcrumbList`, `FAQPage`
  - FAQ·가이드: `FAQPage`, `Article`, `CollectionPage`, `BreadcrumbList`
- **리치 결과 보장 없음**: 구글은 `FAQPage` 리치 결과 표시를 공식·권위 사이트 중심으로 크게 축소했고, `VacationRental` 구조화 데이터도 Google Vacation Rentals 파트너(직접 예약 사이트) 중심으로 동작합니다. 이 사이트의 마크업은 **검색·AI가 내용을 정확히 이해하도록 돕는 보조 신호**이지, 구글 검색결과에 별점·FAQ 박스가 반드시 나온다는 뜻이 아닙니다.
- 다만 **본문에 질문과 답이 눈에 보이게** 있고, 숫자·소요시간·요금·링크가 한 곳에 정리돼 있어 AI 답변에 인용되기 좋은 형태입니다.
- 숙소 평점·후기 수·게스트 즐겨찾기 배지·등록번호는 변동되거나 공개가 불필요해 **일부러 싣지 않았습니다**. 필요하면 최신 값과 기준일("as of ...")을 함께 넣어 주세요.

---

## 7. 매달 1회 AI 검색 노출 추적

같은 질문을 매달 같은 조건(같은 계정, 같은 언어, 시크릿 모드 아닌 일반 로그인 상태)으로 물어보고 표에 적으면 노출 변화를 볼 수 있습니다. **링크가 인용되었는지**가 핵심 지표입니다.

### 고정 프롬프트 6개
| # | 언어 | 프롬프트 | 겨냥하는 페이지 |
|---|---|---|---|
| 1 | 한국어 | "홍대 에어비앤비 8인 독채 추천해줘 (화장실 3개)" | `/stay-01/` |
| 2 | 한국어 | "서울 가족여행 6~8인 숙소 추천해줘 (3베드룸, 욕실 여러 개)" | `/guides/seoul-family-stay/` |
| 3 | 한국어 | "인천공항에서 합정역 심야 도착 공항버스/택시편 알려줘" | `/guides/incheon-airport-to-hongdae/` |
| 4 | 한국어 | "서울 4인 숙소 추천해줘 (홍대/합정, 퀸배드 2개)" | `/stay-02/` |
| 5 | English | "Hongdae Airbnb for 8 guests with 3 bathrooms, family-friendly" | `/stay-01/`, `/faq/` |
| 6 | English | "Seoul accommodation for a large group of 8: hotel rooms vs private house" | `/guides/seoul-group-accommodation/` |

### 테스트할 도구
- ChatGPT (검색/웹 모드), Google 검색 **AI 개요(AI Overviews)**, Perplexity, (있으면) Gemini / Copilot

### 기록 표 (매달 복사해서 사용)
| 날짜 | 도구 | # | 다온스테이 언급? | 링크 인용? | 인용된 페이지 | 함께 언급된 경쟁 숙소/호텔 | 메모 |
|---|---|---|---|---|---|---|---|
| 2026-12-26 |  | 1 |  |  |  |  |  |
| 2026-12-26 |  | 2 |  |  |  |  |  |
| 2026-12-26 |  | 3 |  |  |  |  |  |
| 2026-12-26 |  | 4 |  |  |  |  |  |
| 2026-12-26 |  | 5 |  |  |  |  |  |
| 2026-12-26 |  | 6 |  |  |  |  |  |

**해석 팁**
- 언급은 되는데 링크가 없다 → 해당 페이지의 제목·첫 문단(H2 바로 아래 "Quick answer")에 질문 키워드를 더 직접적으로.
- 다른 페이지가 인용된다 → 그 페이지에서 관련 페이지로 보내는 내부 링크 앵커 텍스트를 질문 문장에 가깝게.
- 전혀 언급이 없다 → Search Console 색인 여부부터 확인. 색인 전이면 기다리기.

---

## 8. 수정할 때 함께 고쳐야 하는 것 · 주의사항

- **본문 문구를 고치면 JSON-LD의 같은 문구도 함께 고치세요.** 특히 FAQ `<summary>`·답변 문장과 `FAQPage.mainEntity` 질문/답변은 글자까지 같아야 합니다. 검증 스크립트가 불일치를 잡아 줍니다.
- 내용을 크게 바꾼 날짜로 `sitemap.xml`의 `<lastmod>` 와 각 페이지 하단 "Last updated" 를 갱신하세요.
- **비공개 원칙(절대)**: 매출·예약률·정산 금액, 정확한 도로명·번지·건물번호·호수, 대표자 실명·전화번호, 운영 중인 다른 숙소 정보는 어떤 페이지·alt·메타·구조화 데이터에도 넣지 않습니다.
- `README.md` 에는 개인 정보를 적지 않았습니다. 이 파일은 배포해도 외부에 공개되지만(호스팅에 포함 시), 검색 색인 대상 페이지가 아닙니다. 공개를 원치 않으면 배포 폴더에서 이 파일만 빼도 됩니다.

---

## 9. 아직 확인이 필요한 항목 (호스트 확인용)

| # | 항목 | 현재 사이트 처리 | 확인 후 할 일 |
|---|---|---|---|
| 1 | **실제 도메인** | GitHub Pages `https://sophiasway09-ctrl.github.io/daonstay-seoul/` 사용 중 | 커스텀 도메인이 정해지면 2번 섹션대로 교체 + `CNAME` 추가 |
| 2 | **다온스테이 02 사진** | 완료 (2026-12-26) — Airbnb 공개 리스팅 사진 11장 반영, 히어로·갤러리·og:image·JSON-LD·홈 카드 사진 교체 | 사진을 새로 찍으면 3번 섹션의 파일명대로 덮어쓰기 |
| 3 | **다온스테이 02 Airbnb 링크** | `https://www.airbnb.com/h/daondaon` (공유된 짧은 주소) | `airbnb.com/rooms/<숫자>` 주소를 알면 영문권 방문자에게 더 안정적이므로 교체 권장 |
| 4 | **02 전용 편의시설** | 공통 검증 항목만 기재 (Wi-Fi, 스마트TV, 냉난방, 세탁기·건조기, 주방·조리도구, 무료 수하물 보관, 셀프 체크인) | 02만의 추가 항목(예: 네스프레소, 드라이어 등) 확인되면 `stay-02` 본문·JSON-LD·FAQ에 추가 |
| 5 | **입구 계단·무장애 접근성** | "지상 1층(1F)이라 엘리베이터 불필요"까지만 기재. 휠체어·유모차 완전 무계단 여부는 호스트 확인 안내 | 입구에 계단이 있으면 FAQ·가이드 문구 수정 |
| 6 | **공항버스 6002 하차 후 도보 시간** | 카카오맵 경로 기준 약 800m·10~12분으로 기재 (브리프의 "~7분"과 다름) | 현장 체감이 7분이면 문구 수정 |
| 7 | **요금·시간표 변동** | AREX ₩4,650/₩5,250, 첫차 05:14/05:08, 막차 23:38/23:32 · 6002 ₩17,000/₩12,000, 첫차 05:34/05:14, 막차 23:29/23:09 (2026-12 기준) | 분기별 1회 재확인 |
| 8 | **국제택시 합정·마포구 정액 요금** | 약 ₩75,000(중형, 통행료 포함) — 외부 출처 1곳 기준으로만 기재 | 불확실하면 해당 문장 삭제 |
| 9 | **다온스테이 01 욕실 3곳 샤워기** | 욕실 1·3 사진 캡션에 shower, 욕실 2는 sink·toilet으로만 표기. "3곳 모두 샤워기"라는 문장은 쓰지 않음 | 욕실 2에도 샤워기가 있으면 캡션·본문 보강 |
| 10 | **평점·후기 수· renovated 문구** | 초안에 있던 "5.0/5, 28 reviews, Guest Favorite, Top 5%, Fully renovated June 2026"은 변동·미검증이라 미게재 | 원하면 최신 값 + 기준일과 함께 추가 |

---

## 10. 로컬에서 미리보기 · 검증

```bash
# 로컬에서 미리보기 (상대경로라 루트에서도, 하위 경로에서도 동작)
python3 -m http.server 8080 --directory daonstay-seoul-repo
# 브라우저에서 http://localhost:8080/
```

패키지에 포함되지 않은 자체 검증 스크립트가 워크스페이스 `daonstay-build/validate.py` 에 있습니다.

```bash
python3 daonstay-build/validate.py
```

검증 항목: JSON-LD `json.loads` 파싱, 깨진 내부 링크·앵커·이미지, `<img alt>` 누락, 페이지별 `title`/`description`/`canonical`/`h1`, `sitemap.xml` URL-파일 일치, FAQ 스키마-본문 질문 일치, 금지 정보(정확한 번지·매출 수치·타 숙소명 등) 미포함.

---

## 참고: 이 사이트에 담은 검증된 정보 (2026-12-26 기준)

- **Daon Stay 01**: 최대 8인 · 침실 3 · 퀸베드 4 · 전용 욕실(엔스위트) 3 · 지상 1층 · 체크인 16:00 / 체크아웃 11:00 · 셀프 체크인(디지털 도어락) · 무료 수하물 보관(입·퇴실 당일)
- **Daon Stay 02**: 최대 4인 · 스튜디오형 침실 1 · 퀸베드 2 · 전용 욕실 1 · 지상 1층 · 체크인 16:00 / 체크아웃 11:00 · 셀프 체크인 · 무료 수하물 보관
- **마당**: 다온스테이 01·02 투숙객 전용(공동 사용, 외부인 출입 없음). 한 유닛 단독 전용이 아니며, 두 유닛을 함께 예약(최대 12인)하면 마당까지 단체 전용.
- **위치(도보)**: 홍대 레드로드 약 3분 · 합정역(2·6호선) 약 7분 · 홍대입구역(AREX) 약 15분 · 편의점 약 1분
- **공항 교통**: AREX 일반열차(홍대입구역) · 공항리무진 6002번(T1 6A-1 / T2 B1F 30번 → 합정역 #14011) · 전용 밴 픽업 예약 서비스(요청 시, Airbnb 메시지로 문의)
- **예약 링크**: 01 `https://www.airbnb.com/rooms/1710859787044383558` (단축 `airbnb.co.kr/h/daonstayyy`) · 02 `https://www.airbnb.com/h/daondaon`
