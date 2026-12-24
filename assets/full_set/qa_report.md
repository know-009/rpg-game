# RPG 전체 세트 픽셀 에셋 — 자동 QA 리포트
- 생성 시각: 2026-12-25 06:17:07
- 전체: **1892개 자산 · 승인 1892 · 반려 0**

| 섹터 | 자산 수 | 승인 | 반려 |
|---|---|---|---|
| characters | 577 | 577 | 0 |
| monsters | 876 | 876 | 0 |
| effects | 268 | 268 | 0 |
| backgrounds | 171 | 171 | 0 |

## QA 항목
- **캐릭터·몬스터(96×96)**: 크기 96×96 · 알파 이진(`{0,255}`) · 공용 24색 팔레트(pixellab_master_24) 부분집합 · 여백 ≥2px · 외곽선(실루엣 경계 100% `#01020a` + 내부 경계 외곽선 커버리지 ≥98%) · 비어있지 않음.
- **스킬 이펙트(128×128)**: 크기 · 이진 알파 · 공용 24색 · 여백 ≥2px · 외곽선 · 프레임 비어있지 않음.
- **배경**: 바닥 타일 64×32 아이소 다이아몬드 기하 정확 일치 + 6×6 이음매 검사(내부 빈틈 0px) · 벽 64×48 아이소 블록 기하 · 오브젝트 128×128 여백 ≥2px·외곽선 · 공용 배경 팔레트 · 이진 알파.

## 배경 타일 이음매 검사 (6×6 아이소 배치)

| 테마 | 타일 픽셀 | 내부 빈틈 px | 판정 |
|---|---|---|---|
| town | 42368 | 0 | PASS |
| meadow | 42368 | 0 | PASS |
| forest | 42368 | 0 | PASS |
| cave | 42368 | 0 | PASS |
| desert | 42368 | 0 | PASS |
| snow | 42368 | 0 | PASS |
| volcano | 42368 | 0 | PASS |
| swamp | 42368 | 0 | PASS |
| ruins | 42368 | 0 | PASS |
| fortress | 42368 | 0 | PASS |
| tower | 42368 | 0 | PASS |
| tower_infinite | 42368 | 0 | PASS |

## 색·스타일 통계
- 팔레트: 캐릭터·몬스터·이펙트 = `pixellab_master_24` 24색 (전 자산 부분집합 통과), 배경 = `rpg_background_ext` (마스터 24 + 지역별 5단계 톤 12테마 ×5 + 강조/모트 + 구조색, 총 128색).

## 섹터별 실측 요약
- **characters** 577개: 불투명 픽셀 52~2632 · 사용 색 1~20 · 외곽선 내부경계 커버리지 평균 1.000 · 실루엣 경계 외곽선 평균 1.000
- **monsters** 876개: 불투명 픽셀 596~3528 · 사용 색 5~21 · 외곽선 내부경계 커버리지 평균 1.000 · 실루엣 경계 외곽선 평균 1.000
- **effects** 268개: 불투명 픽셀 50~6012 · 사용 색 3~10 · 외곽선 내부경계 커버리지 평균 1.000 · 실루엣 경계 외곽선 평균 1.000
- **backgrounds** 171개: 불투명 픽셀 16~8145 · 사용 색 1~7 · 외곽선 내부경계 커버리지 평균 1.000 · 실루엣 경계 외곽선 평균 1.000

## 수동 확인(육안) 대표 시트
- `preview/overview_compare.png` — 4섹터 한눈에 보기
- `preview/characters_compare_1.png`, `characters_compare_2.png`
- `preview/monsters_compare_1.png`, `monsters_compare_2.png`
- `preview/effects_sword.png`, `effects_shield.png`, `effects_bow.png`, `effects_staff.png`, `effects_fist.png`, `effects_element.png`, `effects_common.png`
- `preview/backgrounds_compare.png`
