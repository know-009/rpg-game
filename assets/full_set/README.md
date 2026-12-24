# RPG 전체 세트 픽셀 에셋 (`outputs/rpg_full_set/`)

2026-12-25 · 자산 1892개 (승인 1892 / 반려 0) · 파이프라인 `scratch/rpg_full_pipeline/`

- 먼저 볼 것: `preview/overview_compare.png`, `preview/characters_compare_1/2.png`, `preview/monsters_compare_1/2.png`, `preview/effects_<family>.png`, `preview/backgrounds_compare.png`
- 규격·매핑: `MAPPING.md`, `manifest.json`, `qa_report.md`
- 폴더: `characters/`(8외형×72칸+그림자), `monsters/`(13종+지역보스10+돌진·포효), `effects/`(47종·268프레임+스트립), `backgrounds/`(12테마), `sheets/`, `preview/`, `palette/`, `raw_comfy/`
- 생성 방식: PixelLab 기존 시트(17×9) 재가공 + ComfyUI SD1.5/pixel-art LoRA img2img(신규 외형 8종: 권사·방패병·늑대·임프·허수아비) + Pillow/NumPy 코드 생성(이펙트·배경·코드맵 몬스터·슬래시 이펙트). 추가 모델/커스텀 노드 설치 0.
