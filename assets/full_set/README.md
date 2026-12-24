# RPG 전체 세트 — SDXL 고급 픽셀 에셋 (`outputs/rpg_sdxl_set/`)

2026-12-25 · 자산 1951개 (승인 1951 / 반려 0) · 파이프라인 `scratch/rpg_sdxl/`

- 먼저 볼 것: `preview/compare_char_v37_vs_sdxl.png` · `preview/compare_effects_v37_vs_sdxl.png` · `preview/compare_backgrounds_v37_vs_sdxl.png` · `preview/compare_monsters_v37_vs_sdxl.png` · `preview/compare_bgobj_v37_vs_sdxl.png` · `preview/overview_compare.png`
- 세부: `preview/characters_compare_1/2.png` · `preview/monsters_compare_1/2.png` · `preview/boss_themes.png` · `preview/effects_<family>.png` ×7 · `preview/backgrounds_compare.png`
- 규격·매핑: `MAPPING.md`, `manifest.json`, `qa_report.md`
- 폴더: `characters/`(8외형×72칸+그림자) · `monsters/`(13종+지역보스10+돌진·포효) · `effects/`(47종·268프레임+strips 47) · `backgrounds/`(12테마) · `preview/` · `palette/` · `raw_comfy/`
- 생성 방식: **SDXL base 1.0 + `pixel-art-xl` LoRA + `lcm-lora-sdxl` + `sdxl_vae_fp16fix`** (집 PC ComfyUI `--lowvram`, 6 steps · cfg 1.5 · lcm/sgm_uniform) → 평면 마젠타 배경 크로마키(배경 그림자·프레임 자동 제거) → **nearest-exact 정수 블록 /8 축소**(1024→128, 768→96, 512→64, 384→48) → 셀 정렬.
- v37과 다른 점: ① 24색 강제 양자화 없음(중앙값 1108색/스프라이트), ② 인위적 1px `#01020a` 외곽선 덧칠 없음 — SDXL 픽셀아트의 자연스러운 명암·외곽 유지, ③ 이펙트·배경도 전부 같은 SDXL 파이프라인 산출물.
- 한계(정직 기록): SDXL `pixel-art-xl`은 좌우 프로필/대각선 회전을 프롬프트로 그려내지 못해, 8방향 중 `down`·`up`은 SDXL 직접 생성, 나머지 6방향은 그 스프라이트의 가로 압축·기울임·좌우 반전으로 파생했습니다(공격 프레임도 동일). `MAPPING.md`의 방향 항목 참고.
