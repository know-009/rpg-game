# RPG v40 '통일 도트' 풀세트 (`outputs/rpg_dot_v40/`)

2026-12-25 · PNG 1,951개 · 파이프라인 `scratch/rpg_dot_generator/` · 점검 `scratch/rpg_dot_audit_v40.json`

## 무엇이 바뀌었나 (v39 SDXL 세트 → v40)
- **8방향이 진짜 회전**: v39는 `down`/`up` 2장을 가로 압축·기울임으로 파생(압축 IoU 0.71~0.94). v40은 PixelLab 원본 8방향 + 절차적 2.5D 8방향 렌더(실제 yaw 회전, 좌우만 정확한 거울 반전) → 압축 IoU 0.73~0.81(대칭 생물 제외).
- **픽셀 그리드 통일**: 96×96 셀, 1px 네이티브 도트, 외곽선 `#01020a` 1px, 발 앵커 y≈92, 키 높이 휴머노이드 56~64px.
- **색 수**: 스프라이트당 중앙값 캐릭터 17색(최대 29) · 몬스터 14색(최대 21) · 이펙트 23색(v39는 899~2,598색).
- **크로마키 구멍 0**: 알파는 0/255 이진(캐릭터·몬스터 반투명 0px). v39의 shield 몸통 소실(3,063px) 같은 파손 없음.
- **배경**: ground_0..3은 깨끗한 64×32 아이소 타일(테마별 3~4톤 벽돌/풀/모래/눈/용암…), detail_0..3은 투명 여백을 가진 작은 모티프(불투명 커버리지 5~10%), wall 64×48, obj 128×128은 SDXL 원본을 28색으로 양자화.
- **이펙트**: v39 SDXL 이펙트 47종을 24색으로 양자화(모양 유지, 색 파편화 제거) + 가로 스트립 재생성.

## 구성
- `characters/` 577 = 8외형×72 + shadow_ground.png
  - PixelLab 원본 8방향(진짜 회전): `sword`, `staff`, `bow`, `cleric`, `dual`
  - 절차적 2.5D 신규 제작: `fist`(권사), `shield`(방패병), `nojob`(무직)
- `monsters/` 876 = 13종 + 지역보스 10종
  - PixelLab 원본: `goblin`, `skeleton`, `brute`, `boss`, `archer`, `mage`, `knight`
  - 지역보스 10종: PixelLab `boss` 8방향 + 테마 팔레트 (`boss_meadow` … `boss_tower`)
  - 절차적 신규: `imp`, `wolf`, `spider`, `scorpion`, `slime`, `scarecrow`
- `effects/` 315 = 47종 268프레임 + strips 47
- `backgrounds/` 183 = 12테마 × (ground 4 + detail 4 + wall 2 + obj 3~6 + particle + preview)
- `preview/` 비교 시트: `compare_characters_old_vs_new_1/2.png`, `compare_monsters_old_vs_new.png`, `compare_town_tiles_old_vs_new.png`, `compare_town_preview_old_vs_new.png`, `compare_effects_old_vs_new.png`, `characters_lineup_v40.png`, `bosses_lineup_v40.png`
- `manifest.json`, `qa_stats.json`, `build_summary.json`

## 생성 방식
1. **PixelLab 시트** `work/rpg-review-20261225/v38/original_pixellab_sheet.png` (17×9, 96×96, 64색, 진짜 8방향 + 공격 9프레임)에서 v37 가공본(8방향 idle·move 2·attack 6)을 그대로 채택.
2. **절차적 2.5D → 1px 도트 렌더러** (`scratch/rpg_dot_generator/engine.py`): 파츠(타원체·상자)를 24° 내려다보는 정사영 카메라로 8 yaw 렌더 → 광선·타원체 교차 z-버퍼 → 3톤 램프 셰이딩 → 파츠 경계 1px 어둠선 + 실루엣 `#01020a` 외곽선 → 발 앵커 y=92 정렬. 모든 색은 3톤 램프로만 사용(스프라이트당 ≤24색).
3. **배경 타일** (`tiles.py`): 아이소 다이아몬드 마스크 + 격자 주기 패턴(이음매 0px), detail은 커버리지 5~10% 모티프, wall은 윗면·좌우면 3면 음영.
4. **quantize**: SDXL 오브젝트/이펙트는 Median-Cut 28/24색, 무디더.

## 정직한 한계
- 절차적 신규 9종(fist·shield·nojob·imp·wolf·spider·scorpion·slime·scarecrow)은 PixelLab 원본보다 디테일이 단순한 플랫 3톤 도트다(크기·그리드·외곽선·팔레트·8방향 회전은 동일).
- PixelLab 원본 일부(cleric·dual·brute·goblin)는 방향별 idle 높이 편차 3~5px(원본 아트 그대로).
- 이펙트는 v39 SDXL 그림을 24색으로 양자화해 유지(재작성 아님).
