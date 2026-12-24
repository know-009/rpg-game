# RPG SDXL 픽셀 풀세트 — 자동 QA 리포트
- 생성 시각: 2026-12-25 08:44:04
- 전체: **1951개 자산 · 승인 1951 · 반려 0**

| 섹터 | 자산 수 | 승인 | 반려 |
|---|---|---|---|
| characters | 577 | 577 | 0 |
| monsters | 876 | 876 | 0 |
| effects | 315 | 315 | 0 |
| backgrounds | 183 | 183 | 0 |

## QA 항목
- **캐릭터·몬스터(96×96)·이펙트(128×128)·오브젝트(128×128)**: 해상도 일치 · 비어있지 않음 · 여백 ≥2px(테두리 2px 투명) · 최소 불투명 픽셀 수
- **배경 바닥 타일(64×32)**: 4변형 전부 100% 불투명 + 6×6 아이소 타일링 내부 빈틈 0px(12테마 전부)
- **벽(64×48)**: 아이소 블록 마스크(윗마름모 + 좌우 측면) 픽셀 단위 정확 일치
- **장식(64×32)·파티클(48×12)·프리뷰(384×288)**: 규격 일치

## 색·스타일 통계
- 팔레트: **강제 양자화 없음** — SDXL `pixel-art-xl` 원색 유지
  - characters: 색 수 최소 1 · 중앙값 1108 · 최대 2425 (64색 미만 1개 / 577개)
  - monsters: 색 수 최소 712 · 중앙값 1641 · 최대 3288 (64색 미만 0개 / 876개)
  - effects: 색 수 최소 38 · 중앙값 2239 · 최대 6475 (64색 미만 1개 / 268개)
- 외곽선: 인위적 검은 외곽선 덧칠 없음(SDXL 원본의 자연 외곽 유지)
- 알파: 배경 0 / 전경 255 (이펙트 마지막 프레임은 부드러운 페이드 알파)

## 배경 타일 이음매 검사 (6×6 아이소 배치)
| 테마 | 타일 픽셀 | 내부 빈틈 px | 판정 |
|---|---|---|---|
| town | 36722 | 0 | PASS |
| meadow | 36722 | 0 | PASS |
| forest | 36722 | 0 | PASS |
| cave | 36722 | 0 | PASS |
| desert | 36722 | 0 | PASS |
| snow | 36722 | 0 | PASS |
| volcano | 36722 | 0 | PASS |
| swamp | 36722 | 0 | PASS |
| ruins | 36722 | 0 | PASS |
| fortress | 36722 | 0 | PASS |
| tower | 36722 | 0 | PASS |
| tower_infinite | 36722 | 0 | PASS |

## 육안 확인(대표 시트)
- `preview/compare_char_v37_vs_sdxl.png`, `compare_monsters_v37_vs_sdxl.png`, `compare_effects_v37_vs_sdxl.png`, `compare_backgrounds_v37_vs_sdxl.png`, `compare_bgobj_v37_vs_sdxl.png`
- `preview/overview_compare.png`, `characters_compare_1/2.png`, `monsters_compare_1/2.png`, `boss_themes.png`, `effects_<family>.png` ×7, `backgrounds_compare.png`
