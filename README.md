# 🐉 ARCADIA & NIGHT-BAT ARCHIVE — 드래곤 캐릭터 도감

아크타라님이 만든 드래곤·수인 캐릭터 **54명**의 일러스트·프로필·CHARACTER DATA·5부작 이야기를 한눈에 볼 수 있는 정적 웹사이트입니다.
외부 CDN이나 백엔드 없이 `index.html` 한 장과 `images/` 폴더만으로 동작해 **GitHub Pages·Netlify·Vercel·일반 웹 호스팅** 어디에나 그대로 올릴 수 있습니다.

## 수록 현황 (2026-12-23 기준)

| 구분 | 인원 |
|---|---:|
| 🦇 박쥐 특수편대 (Night-Bat Special Squadron) | 24 |
| 🛡 스틸 베일 (Steel Veil) | 4 |
| ✦ 아르카디아 (Arcadia) | 24 |
| 🌏 기타 세계관 | 2 |
| **총 수록** | **54** |

## 주요 기능

- **실시간 검색** — 이름·영문명·종족·특징·소속·능력·스토리 본문까지 한 번에 검색
- **카테고리 필터 탭** — 전체 / 박쥐 특수편대 / 스틸 베일 / 아르카디아 / 기타 세계관
- **정렬** — 최신 등록순 · 이름순 · 키 큰 순 · 날개폭 큰 순
- **카드 → 상세 모달** — 큰 일러스트(장면 추가 컷 썸네일 전환), CHARACTER DATA 스펙표, 외형·성격·고유 능력·인간관계, 대표 에피소드 5부작(접었다 펼치기)
- **다크 / 라이트 테마 토글** (기본 다크, 선택값 브라우저에 저장)
- **완전 반응형** — 스마트폰·태블릿·데스크톱
- 이미지 `loading="lazy"` + WebP 최적화(표시용 `images/opt/*.webp`) + 원본 PNG(`images/*.png`) 링크

## 폴더 구조

```
dragon-character-site/
├── index.html          # 전체 사이트 (HTML + CSS + JS + 캐릭터 데이터 내장)
├── README.md
└── images/
    ├── *.png           # 원본 일러스트 (다운로드 원본 그대로 복사)
    └── opt/*.webp      # 화면 표시용 경량 WebP (최대 1280px)
```

## GitHub Pages 배포 방법

### 방법 1 — 이 폴더를 저장소 루트에 올리기 (권장)

```bash
cd dragon-character-site
git init -b main
git add .
git commit -m "feat: ARCADIA & NIGHT-BAT ARCHIVE 드래곤 캐릭터 도감"
gh repo create <계정명>/arcadia-dragon-archive --public --source=. --remote=origin --push
# GitHub Pages 활성화 (main 브랜치 / 루트)
gh api repos/<계정명>/arcadia-dragon-archive/pages -X POST   -f "source[branch]=main" -f "source[path]=/"
```

몇 분 뒤 `https://<계정명>.github.io/arcadia-dragon-archive/` 에서 열립니다.

### 방법 2 — GitHub 웹 UI

1. 새 저장소(Public)를 만듭니다.
2. `index.html`, `README.md`, `images/` 폴더를 그대로 드래그해 업로드합니다.
3. 저장소 **Settings → Pages → Build and deployment** 에서 Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)` 로 저장합니다.

### 주의

- `index.html`과 `images/`의 **상대 경로**를 유지해야 이미지가 깨지지 않습니다.
- 파일 이름은 한글 없이 영문·숫자·하이픈으로 유지하세요.
- GitHub 웹 UI 업로드는 한 번에 100개 파일·파일당 25MB 제한이 있습니다(모든 파일 25MB 미만).

## 캐릭터 추가·수정 시

`index.html` 하단의 `<script id="archive-data" type="application/json">` 안 데이터 배열에 항목을 추가하고
`images/`(원본)와 `images/opt/`(WebP)에 이미지를 넣으면 됩니다.

## 데이터 출처

- 일러스트: `downloads/` 폴더의 실제 생성 파일 (원본 그대로 복사)
- 프로필·CHARACTER DATA·5부작: 2026년 11월~12월 캐릭터 제작 대화의 원문 프로필 정리
- 최신 반영: 2026-12-23 — 발레리오 · 코라도 · 실바노 · 호라시오 · 모튼 · 밀튼 · 알드리치 · 클리포드 · 컨래드 · 하워드 · 매튜 · 모건 · 말콤 · 패트릭 · 빈센트 · 오리온 · 케일럽 · 콜린 · 헤이든 / 2026-12-21 — 하리엘 · 나나엘 · 베네데토 · 실베스트로 · 아라미엘 · 마르키엘 · 타마엘 · 아드라멜 · 지롤라모 · 오타비오 · 미샤엘 · 자브리엘 · 차퀴엘 · 로키엘 · 요하엘 · 제디엘 · 테니엘 · 라니엘 · 가미엘 · 벨트라모 등
