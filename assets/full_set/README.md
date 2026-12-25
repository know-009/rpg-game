# RPG v44 '손그림풍 다크판타지 2배 도트' 풀세트 (`outputs/rpg_dot_v44_full/`)

2026-12-25 · 파이프라인 `scratch/rpg_gfx_v44_full/` · 승인 디자인 틀 `outputs/rpg_dot_v44_design/`

> **진행 상태: 완료·라이브 반영됨.** 엔티티 **31종 전부 v44 품질**(캐릭터 8 + 일반 몬스터 13 + 지역 보스 10, 각 36프레임 = 1116장, **QA 1116/1116 통과**), 스킬 이펙트 47종(268프레임), 배경 12테마 2x, 코드 패치 완료. placeholder 0개.
> 저장소: `know-009/rpg-game` `main` 커밋 `bb4c623` (`https://know-009.github.io/rpg-game/` 라이브 v44 확인). 상세 QA는 `qa_report.md`.

## 0. 라이브 검증 (2026-12-25, Playwright 390×844)
- 라이브 마을 → 검사 전직 → 2지역 숲 사냥·스킬: **388/388 에셋 로드 · 실패 0 · 4xx 0 · 콘솔 오류 0** · `pixelShort` 800 · 캔버스 390×844.
- 라이브 1지역 초원: **376/376 로드 · 실패 0 · 콘솔 오류 0** · 몬스터 268마리(v44 wolf·slime) 렌더 확인.
- 로컬 리포지터리 사본 DPR 2.75: 마을 146/146 · 초원 304/304 · 캔버스 775×1677 · rAF 60.2fps.
- 캡처: `preview/ingame_v44_390x844.png`(마을) · `preview/ingame_v44_hunting_390x844.png`(숲) · `preview/ingame_v44_skill_390x844.png`(스킬) · `preview/ingame_v44_monsters_390x844.png`(초원 몬스터).

## 1. v44 고정 규격 (샘플 그대로 계승)
| 항목 | 값 |
|---|---|
| 셀 | **192×192 RGBA**, 발 앵커 y=184, 중심 x=96 |
| 방향 | **4방향** `down`(앞)·`right`(옆)·`up`(뒤)·`left`(=right 좌우반전, 픽셀 동일) |
| 프레임 | 엔티티당 **36장** = 4방향 × (idle 1 + move 2 + attack 6) |
| 색 | 24색 이내(3~4톤 + hue-shift, 디더 없음, 공용 팔레트) |
| 알파/외곽 | 알파 0/255 이진 · 외곽선 `#01020a` 1px · 연결요소 1개 · 마젠타 잔여 0 |

### 완성 엔티티 31종 (v44 품질, QA 1116/1116)
| 구분 | 엔티티 | 키(px) | 생성 |
|---|---|---|---|
| 캐릭터 8 | `fist` `shield` `sword` `nojob` `bow` `dual` `staff` `cleric` | 120~124 | `fist`·`shield` 승인 샘플 재사용, 나머지 6종 `images --edit` 3면 시트(idle+attack) |
| 일반 몬스터 13 | `wolf` `goblin` `skeleton` `brute` `archer` `mage` `knight` `imp` `spider` `scorpion` `slime` `scarecrow` `boss` | 76~126 | `wolf` 샘플 재사용, `scarecrow` idle 1장(공격 파생), 나머지 idle+attack 시트 |
| 지역 보스 10 | `boss_meadow` `boss_forest` `boss_cave` `boss_desert` `boss_snow` `boss_volcano` `boss_swamp` `boss_ruins` `boss_fortress` `boss_tower` | 126 | `images --edit` 3면 시트(idle+attack) |
| 보스 전용 | `boss_down_charge_0..3` · `boss_down_roar_0..3` | 126 | 새 v44 `boss_down_idle` 에서 파생(`boss_special44.py`) |

- 3면 시트(1152×384, 마젠타 배경) → 마젠타 크로마키 → 목표 높이 INTER_AREA → 23색 양자화 → `fix_components`(분리 조각 정리/1px 다리) → 스페클/구멍 정리 → `#01020a` 외곽선(밝은 경계는 1px 링 추가) → 발 앵커 정렬.
- 공격 프레임: idle→attack 자세 보간(휘두름 준비 2프레임 + 공격 자세 3프레임 + 복귀 1프레임), move 는 2프레임 바운스.
- **공격 시트 주인공 표류 보정**: 첫 atk 생성 프롬프트에서는 16종이 참조 앵커(방패 기사·늑대)로 표류했다. `gen_atk_fix.py` 의 '참조 이미지의 같은 캐릭터 유지' 프롬프트 + 종별 공격 묘사로 16종(nojob·bow·staff·cleric·skeleton·archer·mage·imp·slime·boss·boss_forest·boss_cave·boss_snow·boss_volcano·boss_ruins·boss_tower)을 재생성해 전부 동일 캐릭터로 교정·육안 확인했다.

## 2. 스킬 이펙트 47종 재제작 (전수 점검 완료)
- 기존 v42 SDXL 유래 128×128·27색 이펙트 47종(268프레임)을 전수 감사(`fx_audit_v42.json`): 빈 프레임 0·준투명 0이지만 **27색·SDXL 번짐**, 그리고 다수(arrow_shot·magic_bolt·pierce_shot·shot계·meteor·shield_wall·telegraph 등)가 **프레임 간 변화가 거의 없는 정적 그림**이었다(프레임 차이 <1.5).
- 전 47종을 **256×256(2x)·알파 이진·24색 이내·3~4톤 램프·`#01020a` 외곽선**으로 절차 재제작: 268프레임 + 스트립 47장. `FS_FX` 매핑의 프레임 수·루프(1)·fps 를 그대로 따름.
- 계열 팔레트: 검 은빛-청+금 스파크 / 방패 황동+강철 / 궁 에메랄드 / 마법 보라·냉기·화염·번개 / 권기 주황 / 치유 초록 / 저주 보라 / 경고 적.
- 전 프레임 24색 이하·준투명 0 (`fx_qa.json`: issues 0). 미리보기 `preview/fx_overview_v44.png`, 비교 `preview/fx_compare_v42_vs_v44.png`.
- 코드 변경 불필요: `fsDrawFx` 는 CSS 크기로 그리므로 256px 원본이 그대로 선명해진다.

## 3. 배경 2x (12테마)
- 타일 재드로잉(`tiles44.py`): ground 128×64 ×4, detail 128×64 ×4, wall 128×96 ×2 → 12테마 **120장** (단일 픽셀 디테일, 벽돌 32×16·판석 64×32·풀잎/꽃·모래결·눈·용암 균열·늪 웅덩이·룬).
- 오브젝트(`bg44.py`): 39종 256×256 — Scale2x(EPX) 업스케일 + 24색 정리. (AI 2x 재드로잉은 크레딧 복구 후 선택)
- particle 96×24 ×12, 테마 다이오라마 preview 768×576 (`backgrounds/<theme>/preview.png`, `preview/bg_themes_grid_v44.png`).
- 코드 변경 불필요: 타일은 `TW*zoom`·오브젝트는 `displayH` 로 그려지므로 2x 원본이 그대로 또렷해진다.

## 4. 게임 코드 변경 (`scratch/rpg_gfx_v44_full/patch_index_v44.py`)
1. `FS_DIRS` 8방향 → `["down","right","up","left"]`, `fsDirName = FS_DIRS[Math.round(pixelLabDirCol(a)/2)%4]`.
2. `fsMonPaths` — 전 몬스터(일반 13+보스 10) 4방향 × (idle+move2+attack6) 통일, `FS_MON_SHEET`/`FS_MON_CARD` 분기 제거, `fsMonsterId` 는 `m.type`.
3. `fsDrawMonster` — 공격은 전 종 `monsters/<id>_<dir>_attack_<0..5>` (카드 4프레임·보스 down 전용 제거).
4. `fsDrawSprite` — 96px 비율 상수 → 192px (`95/96→191/192`, pad 스케일 `/img.naturalWidth`), 반환 62/96 유지.
5. `fsBake` — 몬스터 외곽선 pad 4→8, 오프셋 ±3/±2 → ±6/±4, `FS.baked` 상한 320→120.
6. `PERF_MODES`/`AUTO_STEPS` — **기본 pixelShort 800(2배 도트)**, 선명 990, 절전 540, 최대 절전 400; 자동 단계 800→280.
7. `GAME_VERSION=\"v42\"→\"v44\"`, `version.json` v44, `sw.js` 캐시 `jeontu-rpg-v44`.

### 로컬 검증 (Playwright 390×844, `scratch/rpg_v44_test/`)
- 마을: FS 로드 146/146 실패 0 · 초원/숲: 304/304 실패 0 · 네트워크 4xx 0 · 콘솔 오류 0 · 실패 요청 0.
- DPR 2.75(폰 유사): 캔버스 775×1677(130만 px 상한), rAF 60.5fps(데스크톱 헤드리스 기준 — 폰 실측 온도는 미측정).
- 캡처: `test_final/ingame_v44_390x844.png`(마을) · `ingame_v44_hunting_390x844.png` · `ingame_v44_skill_390x844.png` · `test_shots/local_dpr_*`.

## 5. 폴더
```
characters/   8외형×36 + shadow_ground.png (192×192)
monsters/     13종+보스10×36 + boss_down_charge_0..3 · roar_0..3
effects/      <family>/<name>_f<k>.png (256×256, 268장) · strips/<name>_strip.png (47장)
backgrounds/  <theme>/{ground_0..3,detail_0..3,wall_0..1,particle,obj_*,preview}.png
preview/      v44_entities_4dir · v44_sword_frames · fx_overview_v44 · fx_compare_v42_vs_v44 · bg_themes_grid_v44 · bg_objects_2x_v44
qa_v44_full.json · fx_qa.json · fx_audit_v42.json · manifest.json · build_summary.json
```

## 6. 재현·유지보수
```
python3 scratch/rpg_gfx_v44_full/gen44.py all        # 시트 없는 종 생성(있는 건 건너뜀)
python3 scratch/rpg_gfx_v44_full/build44.py all      # 192×192 4방향 36프레임 처리
python3 scratch/rpg_gfx_v44_full/qa44full.py         # QA (1116/1116)
python3 scratch/rpg_gfx_v44_full/preview_entities44.py  # 미리보기 3종
python3 scratch/rpg_gfx_v44_full/make_docs44.py      # 배경/FX 미리보기·manifest
```
- 미리보기: `preview/v44_entities_4dir.png`(31종 4방향 idle) · `preview/v44_entities_attack.png`(31종 right 공격 6프레임) · `preview/v44_entities_down_frames.png`(down 풀 9프레임).
- 실제 폰(갤럭시) 발열·프레임은 pixelShort 800 기본 + 자동 강등(800→280)으로 실측 확인 필요.
