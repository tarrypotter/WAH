# APPVERSE 운영 가이드

`index.html` 하나로 동작하는 개인 앱 허브입니다. 웹앱 20개, 내장 LAB 10개, 미니게임 54개를 한 화면에서 찾고 바로 실행합니다. 현재 버전은 **3.0.0**, 정적·로컬 모드(서버 없음)이며 PWA로 설치해 오프라인에서도 열립니다.

## 1. 빠른 검색 (⌘K · /)

- 상단 검색 버튼, 데스크톱에서는 **⌘K / Ctrl+K**, 모바일에서는 **/** 키로 열립니다.
- 빈 입력: **즐겨찾기 → 최근 실행 → 바로 가기(탐색·미니 아케이드·LAB·즐겨찾기·설치)** 순으로 보여 줍니다. (Raycast Root Search의 빈 검색창 구성)
- 입력하면 이름 → 태그 → 설명 순으로 점수를 매겨 정렬하고, **최근에 자주 연 앱**에 가중치를 더합니다(프리퀀시). 영문 이름만 있는 미니게임은 한글 검색어를 따로 붙여 두었습니다(예: `스도쿠`, `지뢰`, `미로`).
- 키보드: `↑ ↓` 이동, `Enter` 열기, `⌘/Ctrl + Enter`는 URL 웹앱을 새 탭에서 바로 열기, `Esc` 닫기. 입력은 combobox + listbox + `aria-activedescendant`로 연결되어 있습니다.

## 2. 홈 = 런처

- 상단에 **즐겨찾기(PINNED)** 와 **최근 실행(RECENT)** 선반이 붙습니다. 하트를 누른 앱은 즐겨찾기에 고정되고, 실행한 앱은 최근 목록에 쌓입니다(이 브라우저에만 저장, `기록 지우기`로 초기화).
- 그 아래에 오늘의 체험, 레벨, 활동, 미션, 다음 체험 순서가 이어집니다.
- 탐색 화면은 유형 탭 → 검색 → 카테고리 칩 → 정렬·그리드/리스트 순서로 정리했고, 카드에는 유형 태그·카테고리·버전·업데이트 여부만 한 줄로 남겼습니다.

## 3. PWA 설치와 오프라인

- `manifest.json`: `name`/`short_name`, 192·512 아이콘 + maskable, `start_url`, `display: standalone`, 스크린샷 3장, 바로가기 4개(빠른 검색·탐색·미니 아케이드·즐겨찾기).
- `sw.js`: 문서와 `apps.json`은 네트워크 우선(항상 최신), 정적 자산과 CDN 폰트는 캐시 우선 + 백그라운드 갱신. 설치 시 `skipWaiting`, 활성화 시 `clients.claim`으로 바로 교체합니다. 캐시 이름은 `appverse-v3`.
- `index.html`의 설치 안내: `더보기 → 앱으로 설치` 또는 빠른 검색의 `앱으로 설치`. iOS는 공유 → 홈 화면에 추가 안내가 뜹니다.
- iPhone 메타: `apple-mobile-web-app-capable`, `black-translucent` 상태바, `apple-mobile-web-app-title`, `apple-touch-icon` 180px.

## 4. GitHub Pages 배포

1. 이 저장소를 GitHub에 두고 `main` / `(root)`로 Pages를 켭니다.
2. `https://사용자명.github.io/저장소명/`으로 접속합니다.

해시 라우팅(`#/app/ID`)을 쓰므로 404 설정 없이 상세 페이지 직접 링크가 동작합니다.

## 5. 관리자 데모

1. 왼쪽 위 APPVERSE 로고를 0.9초 간격으로 10번 누릅니다.
2. 아이디 `admin`, 비밀번호 `1234567890`으로 로그인합니다. 15분 미사용 시 만료됩니다.

**이 계정은 보안 수단이 아닙니다.** 공개 코드에 그대로 들어 있어 누구나 볼 수 있고, 이 화면에서 바꾼 내용은 그 브라우저에만 저장됩니다.

## 6. 웹앱 목록 관리

- `앱 상세 → 데이터 → 공개용 apps.json 만들기`로 내려받아 저장소 루트의 `apps.json`을 교체하면 모든 방문자에게 반영됩니다.
- `index.html` 안의 `<script id="appverse-seed">`는 `apps.json`을 못 불러올 때(오프라인·파일 열기) 쓰는 예비 목록입니다. **apps.json을 바꾸면 이 블록도 같이 맞춰 주세요.**
- 필드: `id, name, subtitle, description, categoryId, tags[], version, sourceType(url|zip), launchUrl, launchMode(inline|newtab), isPublished, isFeatured, sortOrder, createdAt, updatedAt`.
- 카테고리는 `productivity(생산성) · tools(도구) · lifestyle(라이프) · games(게임) · creative(창작) · education(교육)`.

## 7. 내장 LAB / 미니게임

- LAB 10종은 `LAB_PACK`(base64 HTML)로 `index.html`에 들어 있고, sandbox iframe에서 실행됩니다. 수정할 때는 해당 base64를 디코드 → 고치기 → 다시 인코딩합니다.
- 미니게임 54종은 `MINI_GAMES` 배열과 `miniExtra20()` 구현에 있습니다.

## 8. 검증 기록 (2026-12-03)

- Playwright: 390×844 / 1440×900에서 콘솔 에러 0, 가로 넘침 0 (홈·탐색·리스트·상세·팔레트).
- LAB 10종 iframe 내부 `scrollWidth == clientWidth`, TYPEDEFENSE 초기 `state=null` 참조 오류 수정.
- PWA: manifest 아이콘·스크린샷 200 응답, SW `activated` + `controller`, 오프라인 재실행 시 홈·탐색 목록 표시.
