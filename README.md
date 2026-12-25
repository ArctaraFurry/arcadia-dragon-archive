# 🐉 ARCADIA DRAGON ARCHIVE — 드래곤 캐릭터 도감

아크타라님이 만든 드래곤·수인 캐릭터 **38명**의 일러스트·프로필·CHARACTER DATA·5부작 이야기를 한눈에 볼 수 있는 정적 웹사이트입니다.
외부 CDN이나 백엔드 없이 `index.html` 한 장과 `images/` 폴더만으로 동작해 **GitHub Pages·Netlify·Vercel·일반 웹 호스팅** 어디에나 그대로 올릴 수 있습니다.

> 🛡️ **〈스틸 베일 (Steel Veil)〉 · 🦇 〈박쥐 특수편대 (Night-Bat Special Squadron)〉 대원 293명은 별도 사이트에서 볼 수 있습니다** — <https://arctarafurry.github.io/night-bat-squadron/> (저장소 `ArctaraFurry/night-bat-squadron`). 이 아카이브 상단 헤더·필터 바·푸터의 「🛡️ 스틸 베일 · 🦇 박쥐 특수편대 사이트 바로가기」 링크로 바로 이동할 수 있습니다.

## 수록 현황 (2026-12-25 기준)

| 구분 | 인원 |
|---|---:|
| ✦ 아르카디아 (Arcadia) | 36 |
| 🌏 기타 세계관 | 2 |
| **총 수록** | **38** |

> 💫 우디엘(#272 · #37)과 이디엘(#273 · #38)은 〈박쥐 특수편대〉와 〈아르카디아〉 양쪽에 동시 등재된 두 세계 전령입니다 — 우디엘은 쌍성 아치 다리 전령, 이디엘은 별빛 등대의 항해 지휘관입니다.

## 주요 기능

- **실시간 검색** — 이름·영문명·종족·특징·소속·능력·스토리 본문까지 한 번에 검색
- **카테고리 필터 탭** — 전체 / 아르카디아 / 기타 세계관 (+ 「🛡️ 스틸 베일 · 🦇 박쥐 특수편대 사이트 ↗」 바로가기 링크)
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
git commit -m "feat: ARCADIA DRAGON ARCHIVE 드래곤 캐릭터 도감"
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
〈스틸 베일 (Steel Veil)〉 · 〈박쥐 특수편대 (Night-Bat Special Squadron)〉 소속 캐릭터는 이 사이트가 아니라 `ArctaraFurry/night-bat-squadron`에 수록합니다.

## 수록 기준 (2026-12-23 정리)

- **수록**: 텍스트 프롬프트만으로 새로 창작한 캐릭터만 실습니다.
- **제외**: 사용자가 업로드한 사진·퍼슈트 사진·외부 캐릭터 설정 시트를 참고해 각색한 캐릭터는 싣지 않습니다.
- 2026-12-23 정리 내역:
  - 〈박쥐 특수편대〉 24명 전원을 별도 사이트 `night-bat-squadron`으로 분리(22명은 그 사이트에 이미 수록되어 있어 중복 제외, 사진·설정 시트 기반 2명 테니엘·가미엘은 두 사이트 모두에서 제외).
  - 첨부 사진·설정 시트로 만든 캐릭터 3명(누안 · 아크타라 · 스카이)과 관련 이미지를 제거.
  - 〈스틸 베일〉 2명(엘리엘 · 카시엘)과 전용 이미지 3장(원본 PNG + WebP)을 `night-bat-squadron`으로 이관하고 이 아카이브에서 제거. 스틸 베일 필터 탭과 히어로 스탯 카드도 함께 제거해 총 25명(아르카디아 23 · 기타 세계관 2)으로 정리.

## 데이터 출처

- 일러스트: `downloads/` 폴더의 실제 생성 파일 (원본 그대로 복사)
- 프로필·CHARACTER DATA·5부작: 2026년 11월~12월 캐릭터 제작 대화의 원문 프로필 정리
- 최신 반영: 2026-12-25 — 이디엘 · 우디엘 · 나탈레 / 2026-12-24 — 조반니 · 오를란도 / 2026-12-23 — 비토르 · 루카노 · 레나토 · 티베리오 · 렌초 · 에미리오 · 단테로 · 프랑코 · 발레리오 · 코라도 / 2026-12-21 — 실베스트로 · 벨트라모 / 2026-12-20 — 백라온 · 알비레오 · 실바노 / 2026-12-19 — 호라시오 / 2026-12-18 — 모튼 / 2026-12-17 — 밀튼 / 2026-12-16 — 알드리치 / 2026-12-15 — 클리포드 / 2026-12-14 — 컨래드 · 한재민 / 2026-12-13 — 하워드 / 2026-12-12 — 매튜 / 2026-12-11 — 모건 / 2026-12-10 — 말콤 / 2026-12-09 — 패트릭 / 2026-12-08 — 빈센트 / 2026-12-07 — 오리온 / 2026-12-06 — 케일럽 / 2026-12-05 — 콜린 / 2026-12-04 — 헤이든 / 2026-12-03 — 다미안
