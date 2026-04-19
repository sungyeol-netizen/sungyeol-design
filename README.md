# sungyeol.com 디자인 시스템

**마케팅 전략가 안성열 (믿는구석 · 올튼필름 대표)의 개인 포트폴리오 사이트**

- URL: https://sungyeol.com
- 플랫폼: WordPress + Astra 테마 + 커스텀 HTML 블록
- 페이지 구성: Home / About / Career / Lecture / Services / Blog / Shop / Contact
- 슬로건: "앞서가기보다 함께 가기를 택합니다"

---

## 1. 디자인 철학

### 톤앤매너
- **Dark · Premium · Minimal** — 다크 모드 기반의 절제된 프리미엄 톤
- **Gold + Teal 포인트** — 거의 검정인 배경 위에 골드(#C9A84C)와 청록(#4ECDC4)이 악센트
- **Typography-driven** — 이미지보다 타이포그래피와 여백으로 위계를 만든다
- **영문 대문자 레이블 + 한글 본문** — Montserrat 영문 헤딩, Noto Sans KR 본문의 이중 언어 구조

### 핵심 원칙
1. **알고리즘이 변해도 본질은 사람** — 기교보다 메시지가 먼저
2. **데이터 기반 + 콘텐츠 본질주의** — SEO·AEO·GEO 시대의 신뢰할 수 있는 구조
3. **지속 가능한 성장** — 단기 캠페인이 아니라 브랜드 자체를 강화

---

## 2. 색상 팔레트 (HEX 직접 사용 — !important 필수)

| 토큰 | HEX | 용도 |
|---|---|---|
| `--bg` | `#0a0a0f` | 메인 배경 (거의 검정) |
| `--bg2` | `#111118` | 교차 섹션 배경 |
| `--bg3` | `#16161f` | 카드 배경 |
| `--gold` | `#C9A84C` | 포인트 컬러 (CTA, 강조, 로고) |
| `--teal` | `#4ECDC4` | 보조 컬러 (섹션 레이블, 보조 CTA) |
| `--text` | `#e8e8f0` | 기본 텍스트 (거의 흰색) |
| `--muted` | `#7a7a9a` | 보조 텍스트 (회색) |
| `--border` | `rgba(255,255,255,0.07)` | 카드 테두리 |
| 카카오 | `#FEE500` | 카카오 문의 버튼 전용 |

> **중요:** WordPress 환경에서는 CSS 변수(`var(--color)`) 사용 금지.
> 반드시 HEX 값을 직접 입력하고 `!important`를 붙인다.

---

## 3. 타이포그래피

### 폰트 스택
- **Montserrat** (400/600/700/800) — 영문 헤드라인, 레이블, 버튼, 네브
- **Noto Sans KR** (400/500/700) — 한국어 본문

### 스케일 (clamp 기반 반응형)
| 요소 | 크기 | 무게 | 비고 |
|---|---|---|---|
| H1 (HERO) | `clamp(2.4rem, 5vw, 4.2rem)` | 800 | Montserrat, 대문자 가능 |
| H2 (섹션) | `clamp(2rem, 4vw, 3.2rem)` | 800 | Noto Sans KR |
| H3 (서브) | `clamp(1.2rem, 2vw, 1.5rem)` | 700 | |
| 본문 | `1.05rem` | 400 | line-height 1.7 |
| 섹션 레이블 | `1rem` | 600 | letter-spacing 4px, teal, 대문자 |
| 버튼 | `0.9rem` | 700 | Montserrat |
| 로고 | `1.58rem` | 700 | gold |

---

## 4. 레이아웃 시스템

```css
.wrap {
  max-width: 1200px;
  padding: 0 48px;
  margin: 0 auto;
}

.sec {
  padding: 96px 0;  /* 모바일: 48px 0 */
}
```

### 섹션 배경 교차 패턴
`#0a0a0f` (bg) ↔ `#111118` (bg2) 교차로 섹션 리듬을 만든다.

### 페이지 구조 표준
```
PC최적화배너(모바일만) → NAV(fixed) → HERO(배경이미지+오버레이) 
→ 섹션들(bg/bg2 교차) → CTA(카카오+문의) → AI크레딧 → FOOTER
```

---

## 5. 핵심 컴포넌트

### 버튼 3종
- `.btn-gold` — 주요 CTA (골드 배경, 검정 텍스트)
- `.btn-teal` — 보조 CTA (투명 배경, teal 테두리)
- 카카오 버튼 — 문의 전용 (노란 배경 `#FEE500`, 검정 텍스트)

### 섹션 레이블
```html
<div class="sec-label">SECTION NAME</div>
```
teal, 1rem, letter-spacing:4px, 영문 대문자.

### 카드
`bg3` 배경 + `rgba(255,255,255,0.07)` 테두리 + 6px radius + hover 시 gold 테두리

### 네브
fixed 고정, 높이 72px, 반투명 `rgba(10,10,15,0.95)`, 좌측 로고 / 우측 메뉴 7개

### AI 크레딧 박스
골드 그라데이션 테두리 박스 — "이 사이트는 AI와 직접 만들었습니다" 카피가 들어가는 시그니처 섹션

---

## 6. 모바일 규칙

- 768px 이하에서 PC 최적화 안내 배너 표시 (골드 배경, 상단 고정 2줄)
- 네브는 기본 relative → 스크롤 시 JS로 fixed 전환
- 로고 좌(AHN SUNG YEOL) / 우(믿는구석) 배치
- 메뉴는 로고 아래 가로 스크롤
- 카드는 1열 세로 정렬
- 프로필 사진 max-width 180px

---

## 7. 애니메이션

### 페이드인 (`.fi`)
```css
.fi { opacity:0; transform:translateY(24px); transition:.8s; }
.fi.v { opacity:1; transform:translateY(0); }
```
IntersectionObserver로 뷰포트 진입 시 `.v` 클래스 추가.

### 스크롤 힌트
HERO 하단에 `SCROLL ↓` 텍스트 + 살짝 움직이는 애니메이션

---

## 8. WordPress 환경 제약 (중요)

| 규칙 | 이유 |
|---|---|
| CSS에 `<`, `>`, `:has()` 사용 금지 | WordPress CSS 검증기가 파일 전체를 무시함 |
| CSS 변수 사용 금지 | 일부 환경에서 파싱 실패 — HEX 직접 입력 |
| `!important` 필수 | Astra 테마 스타일을 덮어쓰기 위함 |
| h2 Astra 배경 강제 제거 | 테마 기본 배경이 h2를 덮음 |
| 그리드는 인라인 style 금지 | wpautop 자동 줄바꿈 이슈 → CSS 클래스 사용 |

---

## 9. 파일 안내

### 공통 리소스
- `tokens.css` — 모든 디자인 토큰 (색상, 폰트, 스페이싱)
- `components.css` — 네브, 푸터, CTA, AI 크레딧, 카드, 버튼

### 페이지별 HTML
| 파일 | 페이지 | 주요 섹션 패턴 |
|---|---|---|
| `home.html` | Home (**디자인 기준점**) | HERO + CORE PRINCIPLES + ABOUT + SERVICES + CTA |
| `about.html` | About | SUBHERO + MISSION/VISION + EXPERTISE + COMPANIES + EXPLORE |
| `career.html` | Career | SUBHERO + 프로필+태그+통계 + 타임라인 + 활동영역 + 핵심역량 |
| `lecture.html` | Lecture | SUBHERO + PHILOSOPHY 2단 + TOPICS 6카드 + HISTORY 2컬럼 |
| `services.html` | Services | SUBHERO + 4개 서비스 좌우교차 + PROCESS 3스텝 |
| `contact.html` | Contact | SUBHERO + 연락채널 4카드 + INQUIRY 가이드 3카드 |

### 새 페이지 제작 원칙
새 페이지를 만들 때는 항상 `home.html`의 구조와 토큰을 기준으로 파생시킨다. 서브 페이지는 `about.html` / `career.html` / `lecture.html` / `services.html` / `contact.html` 중 **레이아웃 성격이 가장 비슷한 페이지를 베이스로 복제**한 뒤 콘텐츠만 교체한다.

### 재사용 가능한 섹션 패턴
- **SUBHERO** (`.sy-subhero`) — 서브 페이지 공통 상단
- **좌우 2단** (`.about-grid`, `.lec-philo`, `.svc-row`) — 이미지/텍스트 또는 헤드/바디 대조
- **3·4 카드 그리드** (`.grid-cards`, `.grid-cards-4`) — 서비스·토픽·활동 나열
- **타임라인** (`.timeline`) — 경력·이력 세로 나열
- **2컬럼 리스트** (`.hist-grid`) — 카테고리별 이력 나열
- **통계 4블록** (`.career-stats`) — 수치 강조
- **연락 채널 카드** (`.contact-card`) — 아이콘 + 제목 + 값
- **가이드 카드** (`.inquiry-card`) — 태그 + 체크리스트형 항목
