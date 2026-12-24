# RPG SDXL 픽셀 풀세트 → 게임 매핑표 (v37과 동일 경로·파일명)
게임 `github/rpg-game/index.html`의 `SECTOR 7F: FULLSET` 로더(`FS_BASE` = `assets/full_set/`)가 그대로 읽는 같은 경로·파일명입니다. 파일명이 v37과 1:1 동일하므로 게임 코드 변경 없이 덮어쓰기만으로 적용됩니다.

## SDXL 세트 고유 메모
- 생성: SDXL base 1.0 + `pixel-art-xl` + `lcm-lora-sdxl` + `sdxl_vae_fp16fix` (ComfyUI, 6 steps, cfg 1.5, lcm/sgm_uniform)
- 해상도 매핑: 캐릭터·몬스터 768→96(÷8), 이펙트 1024→128(÷8), 오브젝트 1024→128(÷8), 바닥·장식 1024×512 → 128×64 → 64×32(변형 4종), 벽 1024×768 → 64×48 텍스처
- 방향 처리: `down`·`up`은 SDXL 직접 생성, `down_right/right/up_right`는 가로 압축+기울임, `left/down_left/up_left`는 좌우 반전 파생
- 정면 외형은 외형별 SDXL 직생성 + 공격 포즈 SDXL 별도 생성, `move` 2프레임은 상하 1px 보빙 파생
- 이펙트 47종은 아트별 SDXL 마스터 1장 + 모드별(확장·회전·스윕·돌진·비·펄스) 프레임 파생, `effects/strips/`에 가로 스트립 47개
- 배경 바닥: SDXL 지형 텍스처(초원 잔디 패턴) 기반, 설원·사막·늪지는 같은 SDXL 텍스처에 게임 지역 팔레트로 색 매핑
- 숫자 일부 표기: `asset_total` = 1,951 (캐릭터 577 + 몬스터 876 + 이펙트 268 + 스트립 47 + 배경 183)


## 1. 플레이어 직업 (`FIRST_JOBS` / `P.firstJob`)
| 게임 직업 | code | 외형 id | 폴더 | 비고 |
|---|---|---|---|---|
| 검사(전사) | `sword` | `sword` | `characters/sword_*` | PixelLab row0 (은/금 갑옷·빨간 망토·화염 검) |
| 방패병 | `shield` | `shield` | `characters/shield_*` | **신규 외형** — ComfyUI img2img(강철 판금·타워 방패·짧은 검), 기사와 구분 |
| 기사 | `dual` | `dual` | `characters/dual_*` | PixelLab row8 (파란 깃털·금장·롱소드) |
| 궁수 | `bow` | `bow` | `characters/bow_*` | PixelLab row2 |
| 마법사 | `staff` | `staff` | `characters/staff_*` | PixelLab row1 |
| 권사 | `fist` | `fist` | `characters/fist_*` | **신규 외형** — ComfyUI img2img(주황 도복·빨간 머리띠·철 너클), 검 든 외형 제거 |
| (NPC) 전직관/성직자 | — | `cleric` | `characters/cleric_*` | PixelLab row3 |
| 무직(시작) | `null` | `nojob` | `characters/nojob_*` | 게임 `FIGURE_PIXELS` 기반 코드 렌더 (맨손·갈색 튜닉) |

파일명: `{appearance}_{direction}_{action}[_{frame}].png` — direction ∈ `down, down_right, right, up_right, up, up_left, left, down_left`, action ∈ `idle`(1) · `move`(2프레임) · `attack`(6프레임). 그림자: `characters/shadow_ground.png`(96×96 고정 레이어, 스프라이트 뒤 합성).

## 2. 몬스터·보스 (`MONSTER_TYPES`)
| 게임 key | 이름 | 에셋 id | 소스 | 공격 | 비고 |
|---|---|---|---|---|---|
| `slime` | 슬라임 | `slime` | 게임 `MONSTER_PIXELS.slime` 코드맵 3× (청록) | 4방향 4프레임 |
| `wolf` | 늑대 | `wolf` | ComfyUI img2img 신규 외형 (짙은 청회색 늑대) | 4방향 4프레임 |
| `skeleton` | 해골병 | `skeleton` | PixelLab row5 | 8방향 6프레임 |
| `archer` | 궁수 몬스터 | `archer` | PixelLab row2 (v26: row4 고블린 오매핑 → 해소) | 8방향 6프레임 |
| `spider` | 거미 | `spider` | 게임 `MONSTER_PIXELS.spider` 코드맵 3× (보라) | 4방향 4프레임 |
| `brute` | 덩치 | `brute` | PixelLab row6 (오크) | 8방향 6프레임 |
| `scorpion` | 전갈 | `scorpion` | 게임 `MONSTER_PIXELS.scorpion` 코드맵 2× (진홍) | 4방향 4프레임 |
| `mage` | 마법사 몬스터 | `mage` | PixelLab row1 (v26: row5 해골 오매핑 → 해소) | 8방향 6프레임 |
| `imp` | 임프 | `imp` | ComfyUI img2img 신규 외형 (날개 임프) | 4방향 4프레임 |
| `knight` | 기사 몬스터 | `knight` | PixelLab row8 | 8방향 6프레임 |
| `scarecrow` | 허수아비(DPS 더미) | `scarecrow` | ComfyUI img2img 신규 외형 | 대기 전용 |
| `(boss)` | 악마 군주 보스 | `boss` | PixelLab row7 + `boss_down_charge_0..3` · `boss_down_roar_0..3` | 8방향 6프레임 |
| `(reserve)` | 고블린 | `goblin` | PixelLab row4 (현 게임 미사용 예비) | 8방향 6프레임 |

- **지역 보스 10종(팔레트 변형)**: `monsters/boss_<theme>_{dir}_idle.png`(8방향) + `boss_<theme>_down_attack_0..5.png` — theme: `meadow, forest, cave, desert, snow, volcano, swamp, ruins, fortress, tower`
- **v26 검수 지적 해소**: ① 종류-스프라이트 불일치(늑대·슬라임 등이 해골·고블린 외형이던 문제) → 종류별 전용 외형 13종, ② 공격 항상 남쪽 고정 → 8방향 공격 프레임(남쪽=시트 원본, 좌우/위=방향 대기 몸통+회전 이펙트 레이어 합성), ③ 권사·방패병 외형 중복 → 전용 외형 추가.

## 3. 스킬 이펙트 (`SKILL_ART` / `SKILL_ART[*].art`)
| 게임 art | 스킬(예) | 에셋 | 프레임 |
|---|---|---|---|
| `slash` | 검격 | `effects/sword/slash_f0..5.png` | 6 |
| `spinSlash` | 회전 베기 | `effects/sword/spin_slash_f0..5.png` | 6 |
| `dashSlash` | 돌진 베기 | `effects/sword/dash_slash_f0..5.png` | 6 |
| `swordBurst` | 검기 폭발 · 검진 전개 | `effects/sword/sword_burst_f0..5.png` | 6 |
| `heavySlash` | 강타 | `effects/sword/heavy_slash_f0..5.png` | 6 |
| `blinkSlash` | 순간이동 베기 | `effects/sword/blink_slash_f0..5.png` | 6 |
| `(검 고유)` | 검진 전개 | `effects/sword/sword_storm_f0..7.png` | 8 |
| `shieldThrow` | 방패 던지기 | `effects/shield/shield_throw_f0..5.png` | 6 |
| `shockwave` | 방패 충격파 · 방패벽 | `effects/shield/shockwave_f0..5.png` | 6 |
| `shieldCharge` | 방패 돌진 · 방패 치기 | `effects/shield/shield_charge_f0..5.png` | 6 |
| `orbitShield` | 방패 회전 | `effects/shield/orbit_shield_f0..5.png` | 6 |
| `shieldFall` | 방패 낙하 | `effects/shield/shield_fall_f0..5.png` | 6 |
| `(방패 고유)` | 방패벽 · 번개 방패벽 · 폭발 | `effects/shield/shield_wall_f0..5.png · shield_wall_bolt_f0..5.png · shield_wall_burst_f0..5.png` | 6 |
| `arrowShot` | 속사 · 후퇴 사격 | `effects/bow/arrow_shot_f0..3.png` | 4 |
| `arrowFan` | 산탄 사격 | `effects/bow/arrow_fan_f0..3.png` | 4 |
| `leapShot` | 후퇴 사격 | `effects/bow/leap_shot_f0..3.png` | 4 |
| `arrowRain` | 화살 비 · 결계 화살 | `effects/bow/arrow_rain_f0..7.png` | 8 |
| `pierceShot` | 관통 사격 | `effects/bow/pierce_shot_f0..3.png` | 4 |
| `homingArrow` | 만천화우(유도) | `effects/bow/homing_arrow_f0..5.png` | 6 |
| `(활 고유)` | 결계 화살 | `effects/bow/barrier_arrow_f0..5.png` | 6 |
| `magicBolt` | 마력탄 | `effects/staff/magic_bolt_f0..3.png` | 4 |
| `magicNova` | 마력 폭발 | `effects/staff/magic_nova_f0..5.png` | 6 |
| `frostNova` | 얼음 스킬 | `effects/staff/frost_nova_f0..5.png` | 6 |
| `vortexArt` | 마력 회오리 · 삼원소 진 | `effects/staff/vortex_f0..5.png` | 6 |
| `chainOrb` | 연쇄 마력 | `effects/staff/chain_lightning_f0..5.png` | 6 |
| `meteor` | 메테오 | `effects/staff/meteor_f0..7.png` | 8 |
| `(지팡이 고유)` | 삼원소 진 | `effects/staff/tri_element_f0..7.png` | 8 |
| `kiWave` | 기공파 | `effects/fist/ki_wave_f0..3.png` | 4 |
| `spinKick` | 회전 킥 | `effects/fist/spin_kick_f0..5.png` | 6 |
| `blinkPunch` | 순간이동 펀치 | `effects/fist/blink_punch_f0..3.png` | 4 |
| `quake` | 지진 펀치 · 잔상 연격진 | `effects/fist/quake_f0..5.png` | 6 |
| `uppercut` | 어퍼컷 | `effects/fist/uppercut_f0..5.png` | 6 |
| `barrage` | 연속 난타 | `effects/fist/barrage_f0..5.png` | 6 |

- **속성**: `effects/element/fire_burst_f0..5.png`(화염) · `ice_burst_f0..5.png`(냉기) · `lightning_strike_f0..5.png`(번개)
- **공통**: `effects/common/clone_afterimage`(분신) · `aftershock`(여진) · `crit`(치명타) · `levelup`(레벨업 빛기둥) · `heal`(회복) · `shield_barrier`(보호막) · `curse`(저주) · `boss_telegraph_line`(예고선) · `boss_telegraph_circle`(예고 원) — 각 `_f0..N.png`

## 4. 배경 (`REGIONS` theme / `TOWN`)
| 게임 theme | 이름 | 폴더 |
|---|---|---|
| `town` | 마을 | `backgrounds/town/` |
| `meadow` | 초원 | `backgrounds/meadow/` |
| `forest` | 숲 | `backgrounds/forest/` |
| `cave` | 동굴 | `backgrounds/cave/` |
| `desert` | 사막 | `backgrounds/desert/` |
| `snow` | 설원 | `backgrounds/snow/` |
| `volcano` | 화산 | `backgrounds/volcano/` |
| `swamp` | 늪지 | `backgrounds/swamp/` |
| `ruins` | 폐허 | `backgrounds/ruins/` |
| `fortress` | 성채 | `backgrounds/fortress/` |
| `tower` | 탑 입구 | `backgrounds/tower/` |
| `tower_infinite` | 무한 탑 | `backgrounds/tower_infinite/` |

테마 폴더 구성: `ground_0..3.png`(64×32 아이소 바닥 타일) · `detail_0..3.png`(64×32 장식 오버레이) · `wall_0..1.png`(64×48 경계 벽/절벽) · `obj_<name>.png`(128×128 큰 오브젝트 3종, town은 6종: house·shop·smithy·waypoint·scarecrow·chest) · `particle.png`(48×12, 12×12 4프레임) · `preview.png`(384×288 다이오라마). 무한 탑 전용은 `backgrounds/tower_infinite/`.

## 5. 통합 시트·매니페스트
- 개별 PNG: `outputs/rpg_full_set/{characters,monsters,effects,backgrounds}/…`
- 통합 시트: `sheets/characters_sheet.png`(1×, 8외형×72칸 = 12열×48행) · `sheets/monsters_sheet.png` · `sheets/effects/` · `sheets/backgrounds/<theme>_atlas.png`
- 미리보기: `preview/overview_compare.png` · `characters_compare_1/2.png` · `monsters_compare_1/2.png` · `effects_<family>.png` ×7 · `backgrounds_compare.png`
- 레코드: `manifest.json` (파일 1개 = 레코드 1개, `asset_id`·`filename`·`size`·`frame_count`·`fps`·`loop`·`palette_id`·`status`·`qa`·`md5`)
- QA: `qa_report.md` / `qa_report.json`

## 6. 온라인 위치 (GitHub · 2026-12-25 푸시 `6165eed`)
- 저장소: `https://github.com/know-009/rpg-game` — 폴더 `assets/full_set/`
- 개별 파일(raw): `https://raw.githubusercontent.com/know-009/rpg-game/main/assets/full_set/<filename>` (예: `characters/sword_down_idle.png`, `monsters/slime_down_idle.png`, `effects/sword/slash_f2.png`, `backgrounds/meadow/ground_0.png`)
- GitHub Pages: `https://know-009.github.io/rpg-game/assets/full_set/<filename>` · Cloudflare Pages 미러: `https://jeontu-rpg.pages.dev/assets/full_set/<filename>`
- 전체 압축본(11.8MB): `https://raw.githubusercontent.com/know-009/rpg-game/main/assets/full_set/rpg_full_set_v1.zip`
- 매니페스트·매핑·QA: `assets/full_set/manifest.json`, `assets/full_set/MAPPING.md`, `assets/full_set/qa_report.md`
