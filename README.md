# 전투·성장 RPG (웹 미니게임)

디아블로식 아이소메트릭 웹 RPG 단일 HTML 게임의 GitHub Pages 고정 배포본입니다.
주식 봇 저장소(`soxl-soxs-trading-bot`)와는 완전히 분리된 저장소입니다.

- 고정 주소: https://know-009.github.io/rpg-game/
- 미니앱: `pickle://mini-app?id=414be570-6f42-4d22-b728-009cd8e0b996`
- 원본: `jeontu-seongjang-rpg-12.html` (582,464B · md5 `edb0fc2f71acd7a8b533541adfefef94`)
- `index.html`은 원본에 모바일 전체 화면(PWA) 메타태그·manifest·service worker 등록만 추가한 파일이며 게임 로직은 동일합니다.

## 휴대폰 홈 화면에 추가
1. 휴대폰 브라우저(Chrome 등)에서 위 고정 주소를 엽니다.
2. 메뉴 → "홈 화면에 추가" / "앱 설치"를 누릅니다.
3. 홈 아이콘으로 열면 전체 화면으로 실행됩니다. (한 번 연 뒤에는 오프라인에서도 열립니다.)

## 검수
- 2026-12-23 Playwright Chromium 390×844 / 844×390 실측: HUD 겹침 0, 패시브 탭 5/5, 스킬 ●6/6, 발열 최적화(P0+P1), 기존 v5 저장값 보존, 자체검증 110/110·13/13·23/23, 오류·외부요청 0.
