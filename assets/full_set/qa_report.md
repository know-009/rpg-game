# RPG v44 풀세트 QA 리포트

- 날짜: 2026-12-25
- 규격: 192×192 RGBA · 4방향(down/right/up/left=right 좌우반전) · 엔티티당 36프레임(idle 1 + move 2 + attack 6) · ≤24색 · 알파 이진 · 외곽선 `#01020a` · 발 앵커 y=184 · 중심 x=96
- 검증 스크립트: `scratch/rpg_gfx_v44_full/qa44full.py` (결과 `qa_v44_full.json`), `fx_qa.json`, `backgrounds/{tiles_qa,objects_qa}.json`

## 1. 엔티티 QA — **1116 / 1116 통과 (실패 0, 이슈 0)**

| 구분 | 종 수 | 프레임 | 통과 |
|---|---|---|---|
| 캐릭터 (`fist` `shield` `sword` `nojob` `bow` `dual` `staff` `cleric`) | 8 | 288 | 288 |
| 일반 몬스터 (`wolf` `goblin` `skeleton` `brute` `archer` `mage` `knight` `imp` `spider` `scorpion` `slime` `scarecrow` `boss`) | 13 | 468 | 468 |
| 지역 보스 (`boss_meadow` `boss_forest` `boss_cave` `boss_desert` `boss_snow` `boss_volcano` `boss_swamp` `boss_ruins` `boss_fortress` `boss_tower`) | 10 | 360 | 360 |
| **합계** | **31** | **1116** | **1116** |

- 항목별 검사: 파일 크기 192×192/RGBA · 준투명 0 · 발 y=184 · 중심 x=96(대기·이동 ±2.5px, 공격 ±14px) · 목표 키 ±2px · 색 ≤24 · 연결요소 1 · 외곽선 `#01020a` 비율 ≥0.85 · 마젠타 잔여 0 · `left == flip(right)` 픽셀 정확 일치 · move/attack 프레임이 idle 과 동일하지 않음.
- 부가 에셋: `characters/shadow_ground.png`(192×192), `monsters/boss_down_charge_0..3` · `boss_down_roar_0..3`(새 v44 boss_down_idle 파생, 192·이진알파·23색·연결요소 1 확인).
- 제작 중 조치: `fix_components`(분리 조각 정리·의미 있는 조각은 1px 다리 연결)와 밝은 경계용 외곽선 링을 빌더에 추가해 9종의 구조 이슈 174건을 해소. 공격 시트 16종의 참조 앵커 표류(방패 기사·늑대)를 `gen_atk_fix.py`로 재생성·육안 확인.

## 2. 스킬 이펙트 QA — **47종 / 268프레임, 이슈 0**

- 전 47종을 256×256·24색 이하·알파 이진·`#01020a` 외곽선으로 재제작, 프레임 수·루프·fps는 `FS_FX` 매핑과 동일하게 유지.
- 스트립 47장 별도 생성. (`fx_qa.json`: frames 268, effects 47, issues [])

## 3. 배경 2x — 12테마

- 타일 120장(테마당 ground 4·detail 4·wall 2: ground/detail 128×64, wall 128×96), 오브젝트 39종 256×256, 파티클 12, 테마 다이오라마 12.
- `backgrounds/tiles_qa.json` · `backgrounds/objects_qa.json` 기록.

## 4. 게임 코드 변경 (`index.html`, `version.json`, `sw.js`)

1. `FS_DIRS` 8방향 → 4방향(`down` `right` `up` `left`), `fsDirName` 8→4 매핑.
2. `fsMonPaths` 전 몬스터(13+보스10) 4방향 × idle 1 + move 2 + attack 6 통일, `FS_MON_SHEET`/`FS_MON_CARD` 분기 제거, `fsMonsterId` = `m.type`.
3. `fsDrawMonster` 공격은 전 종 `monsters/<id>_<dir>_attack_<0..5>` (보스 down 전용·카드 4프레임 제거). `boss` 돌진/포효 프레임 경로 유지.
4. `fsDrawSprite` 192px 비율(`191/192`, pad `/img.naturalWidth`), `fsBake` 캐시 상한 320→120(외곽선은 PNG 내장, pad 0 유지).
5. `PERF_MODES` / `AUTO_STEPS` — 기본 `pixelShort` 800(자동 단계 800→280), 선명 990, 절전 540, 최대 절전 400.
6. `GAME_VERSION` v42→v44, `version.json` v44, `sw.js` 캐시 `jeontu-rpg-v44`.

## 5. 인게임 검증 (Playwright 390×844)

로컬(리포지터리 사본, DPR 1 / 2.75):
- 마을 FS 로드 **146/146**, 초원 **304/304**, 실패 0 · 4xx 0 · 콘솔 오류 0.
- DPR 2.75: 캔버스 775×1677, rAF 60.2fps, `pixelShort` 800.

라이브 (`https://know-009.github.io/rpg-game/?v=44`, 커밋 `bb4c623`):
- 마을 → 검사 전직 → 2지역 숲 사냥·스킬 시전: 요청 **388/388 로드**, 실패 0 · 4xx 0 · 콘솔 오류 0 · `pixelShort` 800 · 캔버스 390×844 · 효과 캐시 68.
- 1지역 초원 재확인: **376/376 로드**, 실패 0 · 콘솔 오류 0, 몬스터 268마리(v44 wolf·slime 등) 렌더 확인.
- 캡처: `preview/ingame_v44_390x844.png`(마을) · `preview/ingame_v44_hunting_390x844.png`(숲) · `preview/ingame_v44_skill_390x844.png`(스킬 이펙트) · `preview/ingame_v44_monsters_390x844.png`(초원 몬스터).
