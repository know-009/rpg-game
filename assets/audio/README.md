# 🎵 전투·성장 RPG 오디오 풀세트 (BGM 14 + SFX 69)

- 버전: 1.0.0 · 생성일: 2026-12-25
- 구성: **BGM 14곡**(타이틀·마을·사냥터 10테마·무한 탑·보스전) + **SFX 69종**(플레이어 전투·스킬·몬스터·보스 15종·레벨업·아이템·강화·UI)
- 파일 166개 / 총 23.8 MB (BGM MP3+OGG 20.1MB · SFX WAV+MP3 3.7MB)
- 전 파일 자동 검수 통과: **166/166 OK · 실패 0 · 무음 0 · 클리핑 0** (`qa/qa_report.json`)
- 제작 방식 메모: 집 PC의 무료 오디오 AI 서버(`/generate_bgm` MusicGen-small, `/generate_sfx` AudioLDM)가 CPU 환경에서 **HTTP 500**을 반환해(각각 119초·42초 대기 후 실패), 계획서의 폴백대로 **Python DSP 합성(numpy) + ffmpeg 인코딩**으로 제작했습니다.

## 1. 폴더 구조

```
outputs/rpg_audio_set/
├─ bgm/            14곡 × {mp3, ogg}  (mp3 112kbps CBR / ogg vorbis q3.5, 44.1kHz stereo, -14 LUFS)
├─ sfx/            69종 × {wav, mp3}  (wav 16-bit PCM mono 44.1kHz / mp3 96kbps mono)
├─ manifest.json   전 파일 레코드(id·라벨·용도·게임 테마 키·길이·LUFS/피크/RMS·용량·QA)
├─ README.md       이 문서 (목록 + 적용 가이드)
├─ qa/             qa_report.json · bgm_master_report.json · sfx_master_report.json · sfx_meta.json
└─ tools/          audio_engine.py · compose_bgm.py · master_bgm.py · compose_sfx.py · master_sfx.py · qa_all.py · build_manifest.py · build_readme.py
```

## 2. 규격·품질 기준

| 구분 | 포맷 | 샘플레이트/채널 | 음량 | 루프 | 무음/페이드 |
|---|---|---|---|---|---|
| BGM | MP3 112k CBR (기본) · OGG Vorbis q3.5 (대체) | 44.1 kHz stereo | **-14 LUFS 통합**, True Peak ≤ -1.0 dBTP | 테일 폴드 무결점 루프 (크로스페이드 이음매 없음) | 30Hz 하이패스·DC 제거, 앞뒤 무음 없음 |
| SFX | WAV PCM 16-bit (지연 0) · MP3 96k mono | 44.1 kHz mono | 피크 **-1 dBFS** + RMS -18 ~ -11.5 dBFS 레벨링 | 원샷 | -60dB 이하 트리밍, 페이드 인 1~2ms·아웃 |

## 3. BGM 14곡

| # | id | 이름 | 사용처 | 게임 테마 키 | 조성 | BPM | 바 | 길이 | LUFS(MP3) | MP3/OGG (KB) | 분위기 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `title` | 타이틀 | 타이틀 화면 (게임 시작 전, G.started == false) | `title (권장 신규 키)` | D minor | 96 | 24 | 60.00s | -14.5 | 821/830 | 장엄한 오프닝 · 합창 패드 · 호른 멜로디 · 팀파니 |
| 2 | `town` | 마을 | 마을·안전지대 (G.mode === 'town') | `town` | F major | 104 | 24 | 55.38s | -14.5 | 758/756 | 따뜻한 어쿠스틱 · 류트 핑거피킹 · 플루트 · 가벼운 타악기 |
| 3 | `meadow` | 초원 (지역 1) | REGIONS[0] 초원 | `meadow` | G major | 112 | 24 | 51.43s | -14.5 | 704/660 | 밝고 통통 튀는 · 하프 아르페지오 · 플루트 · 글로켄슈필 |
| 4 | `forest` | 숲 (지역 2) | REGIONS[1] 숲 | `forest` | E minor | 100 | 24 | 57.60s | -14.5 | 788/822 | 신비로운 우드윈드 · 마림바 오스티나토 · 새소리 |
| 5 | `cave` | 동굴 (지역 3) | REGIONS[2] 동굴 | `cave` | C# minor | 76 | 20 | 63.16s | -14.6 | 864/662 | 어두운 공명 · 낮은 드론 · 먼 벨 메아리 · 물방울 |
| 6 | `desert` | 사막 (지역 4) | REGIONS[3] 사막 | `desert` | D Phrygian dominant | 108 | 24 | 53.33s | -14.4 | 730/737 | 이국적 프리지안 도미넌트 · 우드 · 네이 플루트 · 다르북 |
| 7 | `snow` | 설원 (지역 5) | REGIONS[4] 설원 | `snow` | A major | 84 | 20 | 57.14s | -14.4 | 782/763 | 유리 같은 벨 아르페지오 · 공기감 있는 패드 · 잔잔한 타악기 |
| 8 | `volcano` | 화산 (지역 6) | REGIONS[5] 화산 | `volcano` | G minor | 132 | 24 | 43.64s | -14.5 | 597/694 | 무거운 드럼 · 디스토션 파워코드 · 거친 베이스 · 급박한 리드 |
| 9 | `swamp` | 늪지 (지역 7) | REGIONS[6] 늪지 | `swamp` | Bb minor | 92 | 24 | 62.61s | -14.4 | 856/721 | 끈적한 저음 · 바순 리드 · 거품 소리 · 둔탁한 그루브 |
| 10 | `ruins` | 폐허 (지역 8) | REGIONS[7] 폐허 | `ruins` | B minor | 88 | 24 | 65.45s | -14.5 | 895/975 | 고대 성가 합창 · 돌 마림바 아르페지오 · 플루트 멜로디 · 큰 북 |
| 11 | `fortress` | 성채 (지역 9) | REGIONS[8] 성채 | `fortress` | G minor | 128 | 24 | 45.00s | -14.5 | 616/619 | 행진곡 · 브라스 팡파르 · 스네어 마치 · 팀파니 · 앤빌 |
| 12 | `tower_gate` | 탑 입구 (지역 10) | REGIONS[9] 탑 입구 (게임 REGIONS[9].theme == 'tower' → 'tower_gate'로 매핑 권장) | `tower_gate (REGIONS[9].theme 'tower' 대체)` | F# minor | 110 | 24 | 52.36s | -14.4 | 716/770 | 신비로운 마법진 · 16분 아르페지오 · 합창 · 포탈 whoosh |
| 13 | `tower` | 무한 탑 | 무한 탑 (G.mode === 'tower') | `tower` | C minor | 124 | 24 | 46.45s | -14.7 | 636/680 | 순환하는 마법 오스티나토 · 뮤직박스 벨 모티프 · 드라이브 |
| 14 | `boss` | 보스전 | 보스 경고 후 접근 시 (G.boss && G.boss._warned && 거리 < 28) | `boss` | D minor | 150 | 24 | 38.40s | -14.5 | 525/561 | 격렬한 드라이브 · 16분 베이스 리프 · 브라스 리드 · 템포 150 |

## 4. SFX 69종

### 플레이어 전투·스킬 (26)

| id | 이름 | 길이 | 피크/RMS (dBFS) | 설명 | 비고 |
|---|---|---|---|---|---|
| `swing` | 검 휘두름 | 0.20s | -1.0 / -13.3 | 근접 무기 스윙 바람 소리 | 기존 `SFX_RECIPES` 키와 동일 |
| `hit` | 일반 타격 | 0.14s | -1.0 / -13.6 | 기본 피격 타격음 | 기존 `SFX_RECIPES` 키와 동일 |
| `crit` | 치명타 | 0.35s | -1.0 / -13.9 | 치명타 강한 타격 + 금속 핑 | 기존 `SFX_RECIPES` 키와 동일 |
| `hurt` | 플레이어 피격 | 0.20s | -1.0 / -13.7 | 플레이어가 맞을 때 | 기존 `SFX_RECIPES` 키와 동일 |
| `block` | 방패 막기 | 0.16s | -1.0 / -17.7 | 방패로 공격 막기 | 기존 `SFX_RECIPES` 키와 동일 |
| `shield_hit` | 보호막 피격 | 0.47s | -1.0 / -17.9 | 보호막이 공격을 흡수 | 기존 `SFX_RECIPES` 키와 동일 |
| `explosion` | 폭발 | 0.65s | -1.0 / -16.9 | 범위 폭발 | 기존 `SFX_RECIPES` 키와 동일 |
| `quake` | 대지 강타 | 0.55s | -1.0 / -11.8 | 지진·대지 강타 | 기존 `SFX_RECIPES` 키와 동일 |
| `ult` | 궁극기 | 0.89s | -1.0 / -18.0 | 궁극기 발동 | 기존 `SFX_RECIPES` 키와 동일 |
| `cast_sword` | 검 시전 | 0.30s | -1.0 / -16.4 | 검 직업 스킬 시전 | 기존 `SFX_RECIPES` 키와 동일 |
| `cast_shield` | 방패 시전 | 0.47s | -1.0 / -13.5 | 방패 직업 스킬 시전 | 기존 `SFX_RECIPES` 키와 동일 |
| `cast_bow` | 활 시전 | 0.29s | -1.0 / -12.7 | 궁수 활 시위·발사 | 기존 `SFX_RECIPES` 키와 동일 |
| `cast_staff` | 지팡이 시전 | 0.59s | -1.0 / -13.0 | 마법사 지팡이 시전 | 기존 `SFX_RECIPES` 키와 동일 |
| `cast_fist` | 주먹 시전 | 0.20s | -1.0 / -12.8 | 격투·주먹 스킬 | 기존 `SFX_RECIPES` 키와 동일 |
| `dash` | 대시 | 0.26s | -1.0 / -13.8 | 짧은 돌진·회피 | 기존 `SFX_RECIPES` 키와 동일 |
| `blink` | 순간이동 | 0.40s | -1.0 / -14.8 | 블링크 이동 | 기존 `SFX_RECIPES` 키와 동일 |
| `clone` | 분신 | 0.42s | -1.0 / -14.2 | 분신·복제 생성 | 기존 `SFX_RECIPES` 키와 동일 |
| `arrow_rain` | 화살 폭우 | 0.59s | -1.0 / -11.9 | 화살 다발 낙하 | 기존 `SFX_RECIPES` 키와 동일 |
| `shield_slam` | 방패 강타 | 0.30s | -1.0 / -11.9 | 방패 내려찍기 | 기존 `SFX_RECIPES` 키와 동일 |
| `el_fire` | 화염 속성 | 0.55s | -1.0 / -14.1 | 화염 피해·스킬 | 기존 `SFX_RECIPES` 키와 동일 |
| `el_ice` | 얼음 속성 | 0.53s | -1.0 / -18.2 | 냉기 피해·스킬 | 기존 `SFX_RECIPES` 키와 동일 |
| `el_lightning` | 번개 속성 | 0.43s | -1.0 / -18.6 | 전격 피해·스킬 | 기존 `SFX_RECIPES` 키와 동일 |
| `hit_slime` | 슬라임 타격 | 0.22s | -1.0 / -16.9 | 슬라임 계열 타격 | 기존 `SFX_RECIPES` 키와 동일 |
| `hit_bone` | 해골 타격 | 0.14s | -1.0 / -17.0 | 해골 계열 타격 | 기존 `SFX_RECIPES` 키와 동일 |
| `hit_heavy` | 중갑 타격 | 0.22s | -1.6 / -11.5 | 덩치·중갑 타격 | 기존 `SFX_RECIPES` 키와 동일 |
| `hit_dummy` | 허수아비 타격 | 0.14s | -1.0 / -11.8 | 마을 허수아비 타격 | 기존 `SFX_RECIPES` 키와 동일 |

### 몬스터 (6)

| id | 이름 | 길이 | 피크/RMS (dBFS) | 설명 | 비고 |
|---|---|---|---|---|---|
| `mon_melee` | 몬스터 근접 공격 | 0.24s | -1.0 / -15.5 | 몬스터 근접 휘두름 | 기존 `SFX_RECIPES` 키와 동일 |
| `mon_arrow` | 몬스터 화살 | 0.25s | -1.0 / -12.0 | 몬스터 원거리 사격 | 기존 `SFX_RECIPES` 키와 동일 |
| `mon_bolt` | 몬스터 마법탄 | 0.32s | -1.0 / -14.3 | 몬스터 마법 투사체 | 기존 `SFX_RECIPES` 키와 동일 |
| `mon_die` | 몬스터 사망 | 0.45s | -1.0 / -12.8 | 일반 몬스터 처치 | 기존 `SFX_RECIPES` 키와 동일 |
| `elite_die` | 정예 사망 | 0.75s | -1.0 / -15.3 | 정예·고유 몬스터 처치 | 기존 `SFX_RECIPES` 키와 동일 |
| `mon_spawn` | 몬스터 등장 | 0.55s | -1.0 / -13.4 | 전투 중 몬스터 출현 | **신규** — 전투 중 몬스터 출현/리스폰 시 (기존 SFX_RECIPES에 없음) |

### 보스 15종

| id | 이름 | 길이 | 피크/RMS (dBFS) | 설명 | 비고 |
|---|---|---|---|---|---|
| `boss_spawn` | 보스 등장 포효 | 1.70s | -1.0 / -15.2 | 보스 등장 시 포효 | **신규** — 보스 등장 연출(포효) 시 (권장: bosswarn 직후 또는 동시) |
| `bosswarn` | 보스 경고 | 0.80s | -3.5 / -11.5 | 보스 등장 경고음 | 기존 `SFX_RECIPES` 키와 동일 |
| `boss_hit` | 보스 피격 | 0.28s | -1.7 / -11.5 | 보스 타격 피드백 | 기존 `SFX_RECIPES` 키와 동일 |
| `boss_die` | 보스 사망 | 1.90s | -1.0 / -15.3 | 보스 처치 | 기존 `SFX_RECIPES` 키와 동일 |
| `boss_shot` | 보스 발사체 | 0.38s | -1.0 / -16.8 | 보스 원거리 탄 | 기존 `SFX_RECIPES` 키와 동일 |
| `boss_slam` | 보스 강타 | 0.65s | -2.3 / -11.5 | 보스 내려찍기 | 기존 `SFX_RECIPES` 키와 동일 |
| `boss_charge` | 보스 돌진 | 0.79s | -1.0 / -13.5 | 보스 돌진 예비 동작 | 기존 `SFX_RECIPES` 키와 동일 |
| `boss_summon` | 보스 소환 | 0.90s | -1.0 / -12.8 | 보스 부하 소환 | 기존 `SFX_RECIPES` 키와 동일 |
| `boss_nova` | 보스 노바 | 0.96s | -1.0 / -18.0 | 보스 광역 폭발 | 기존 `SFX_RECIPES` 키와 동일 |
| `boss_teleport` | 보스 순간이동 | 0.55s | -1.0 / -14.9 | 보스 텔레포트 | 기존 `SFX_RECIPES` 키와 동일 |
| `boss_pull` | 보스 끌어당김 | 0.75s | -1.4 / -11.5 | 보스 끌어오기 장판 | 기존 `SFX_RECIPES` 키와 동일 |
| `boss_pool` | 보스 장판 | 0.80s | -1.0 / -14.2 | 보스 바닥 장판 생성 | 기존 `SFX_RECIPES` 키와 동일 |
| `boss_beam` | 보스 빔 | 0.78s | -5.7 / -11.5 | 보스 레이저 빔 | 기존 `SFX_RECIPES` 키와 동일 |
| `boss_shield` | 보스 보호막 | 0.65s | -4.2 / -11.5 | 보스 보호막 전개 | 기존 `SFX_RECIPES` 키와 동일 |
| `boss_enrage` | 보스 격노 | 1.10s | -1.0 / -12.1 | 보스 격노 전환 | 기존 `SFX_RECIPES` 키와 동일 |

### 성장·목표 (2)

| id | 이름 | 길이 | 피크/RMS (dBFS) | 설명 | 비고 |
|---|---|---|---|---|---|
| `levelup` | 레벨업 | 1.04s | -1.0 / -16.4 | 레벨 상승 | 기존 `SFX_RECIPES` 키와 동일 |
| `quest_complete` | 퀘스트 완료 | 0.93s | -1.0 / -14.4 | 목표·퀘스트 달성 | **신규** — 지역 클리어·목표 달성 시 |

### 아이템·제작·강화 (10)

| id | 이름 | 길이 | 피크/RMS (dBFS) | 설명 | 비고 |
|---|---|---|---|---|---|
| `drop` | 아이템 드롭 | 0.25s | -1.0 / -15.0 | 일반 아이템 드롭 | 기존 `SFX_RECIPES` 키와 동일 |
| `drop_rare` | 레어 드롭 | 0.64s | -1.0 / -16.3 | 레어 아이템 드롭 | 기존 `SFX_RECIPES` 키와 동일 |
| `drop_unique` | 유니크 드롭 | 1.12s | -1.0 / -15.5 | 고유 아이템 드롭 | 기존 `SFX_RECIPES` 키와 동일 |
| `coin` | 골드 획득 | 0.30s | -1.0 / -12.3 | 골드·화폐 획득 | 기존 `SFX_RECIPES` 키와 동일 |
| `potion` | 물약 사용 | 0.42s | -3.3 / -11.5 | 물약·회복 | 기존 `SFX_RECIPES` 키와 동일 |
| `equip` | 장비 장착 | 0.36s | -1.0 / -17.2 | 장비 착용 | 기존 `SFX_RECIPES` 키와 동일 |
| `sell` | 상점 판매 | 0.42s | -1.0 / -11.8 | 상점 판매 | 기존 `SFX_RECIPES` 키와 동일 |
| `craft` | 제작 | 0.61s | -1.0 / -18.0 | 아이템 제작·대장간 타격 | 기존 `SFX_RECIPES` 키와 동일 |
| `enhance_success` | 강화 성공 | 0.86s | -1.0 / -16.4 | 아이템 강화·제작 성공 | **신규** — 아이템 강화·제작·티어 상승 성공 시 |
| `enhance_fail` | 강화 실패 | 0.43s | -2.8 / -11.5 | 아이템 강화·제작 실패 | **신규** — 아이템 강화·제작 실패 시 |

### 월드·포털·사망 (4)

| id | 이름 | 길이 | 피크/RMS (dBFS) | 설명 | 비고 |
|---|---|---|---|---|---|
| `chest_open` | 상자 열기 | 0.85s | -1.0 / -18.1 | 상자·보물 개방 | **신규** — 상자·보물 상자 개방 시 |
| `portal` | 포탈 | 0.78s | -1.0 / -13.7 | 포탈 진입·이동 | 기존 `SFX_RECIPES` 키와 동일 |
| `waypoint` | 웨이포인트 | 0.84s | -1.0 / -16.3 | 순간이동 지점 활성화 | 기존 `SFX_RECIPES` 키와 동일 |
| `death` | 플레이어 사망 | 1.00s | -1.0 / -15.2 | 플레이어가 쓰러질 때 | 기존 `SFX_RECIPES` 키와 동일 |
| `player_respawn` | 플레이어 부활 | 1.20s | -1.0 / -12.4 | 마을 부활·재기동 | **신규** — 마을 부활·재기동 시 |

### UI (5)

| id | 이름 | 길이 | 피크/RMS (dBFS) | 설명 | 비고 |
|---|---|---|---|---|---|
| `ui` | UI 버튼 클릭 | 0.06s | -1.0 / -12.5 | 기본 버튼 클릭 | 기존 `SFX_RECIPES` 키와 동일 |
| `ui_tab` | UI 탭 전환 | 0.10s | -1.0 / -12.2 | 탭·페이지 이동 | **신규** — 탭·페이지 전환 시 |
| `ui_open` | UI 창 열기 | 0.16s | -1.0 / -14.3 | 패널·창 열기 | **신규** — 패널·창 열기 시 |
| `ui_close` | UI 창 닫기 | 0.15s | -1.0 / -14.1 | 패널·창 닫기 | **신규** — 패널·창 닫기 시 |
| `denied` | 거부 | 0.24s | -4.6 / -11.5 | 사용 불가·거부 피드백 | 기존 `SFX_RECIPES` 키와 동일 |

> `SFX_RECIPES` 59개 키 **전부 커버**(id 동일). 신규 10종: `mon_spawn`, `boss_spawn`, `player_respawn`, `enhance_success`, `enhance_fail`, `chest_open`, `quest_complete`, `ui_tab`, `ui_open`, `ui_close`

## 5. 검수 결과 요약

- 검사 파일: **166개** (BGM 28 = 14곡×2포맷, SFX 138 = 69종×2포맷)
- 실패: **0** · 무음 파일: **0** · 클리핑 파일: **0**
- 총 용량: 23.76 MB
- BGM: LUFS 범위 -14.70 ~ -13.90, True Peak -2.8 ~ -1.0 dBTP, 디코드 길이 = 마스터와 오차 0.000s (gapless), 루프 이음매 최대 0.163(파형 불연속 없음), 무음 프레임 비율 0
- SFX: 길이 0.06~1.90s, 피크 -1.0 ~ -6.1 dBFS, RMS -11.5 ~ -19.1 dBFS, 앞 무음 최대 4.6ms, 클리핑 0
- 상세 표: `qa/qa_report.json` (파일별 duration·sample_rate·codec·peak·rms·silent_frame_ratio·clip_samples·lufs·true_peak)

## 6. 게임 적용 가이드

### 6.1 파일 배치 (GitHub Pages · 외부 요청 0 유지)

권장 배치(저장소 `know-009/rpg-game`, 기존 픽셀 에셋 `assets/full_set/`과 같은 규칙):

```
assets/audio/
  bgm/<id>.mp3        ← 14곡 (iOS·Android·데스크톱 모두 재생, 112 kbps CBR)
  bgm/<id>.ogg        ← 선택(같은 곡 OGG, Vorbis q3.5). 용량 이득이 거의 없고 iOS Safari 미지원이므로 기본은 MP3 권장
  sfx/<id>.mp3        ← 69종 (96 kbps mono, 어디서나 재생)
  sfx/<id>.wav        ← 69종 (16-bit PCM, Web Audio 디코드가 가장 빠르고 지연 0)
  manifest.json · README.md
```

- Pages URL: `https://know-009.github.io/rpg-game/assets/audio/bgm/<id>.mp3`, `.../sfx/<id>.wav|mp3`
- 상대경로 `assets/audio/...`로 로드하면 외부 요청 0을 유지합니다.
- 전부 합쳐 23.8MB(MP3+OGG+WAV 전 포맷), **MP3만** 쓰면 BGM 10.1MB + SFX 0.5MB, **SFX를 WAV로** 쓰면 +3.3MB → 저장소에 넣을 권장 세트는 **약 14MB**(`bgm/*.mp3` + `sfx/*.wav` + `sfx/*.mp3`). OGG는 `outputs/rpg_audio_set/bgm/`에 대체용으로만 둡니다.

### 6.2 BGM 테마 키 매핑

현재 `musicThemeKey()`가 돌려주는 키와 1:1로 맞춰 두었습니다. 두 가지만 추가 매핑이 필요합니다.

| 현재 키 | 사용할 BGM id | 비고 |
|---|---|---|
| (게임 시작 전, `!G.started`) | `title` | 현재는 `town`을 반환 → 타이틀 화면은 `title`로 |
| `town` / `meadow` / `forest` / `cave` / `desert` / `snow` / `volcano` / `swamp` / `ruins` / `fortress` | 같은 이름 | `REGIONS[0..8].theme` 그대로 |
| `tower` (REGIONS[9] 탑 입구) | `tower_gate` | `G.region===9`(탑 입구)만 `tower_gate`, 무한 탑(`G.mode==='tower'`)은 `tower` |
| `boss` | `boss` | 보스 경고 후 거리 < 28 조건 그대로 |

```js
function musicThemeKey(){
  if(typeof G==="undefined"||!G.started) return "title";
  const b=G.boss;
  if(G.mode!=="town"&&b&&!b.dead&&b._warned&&Math.hypot(P.x-b.x,P.y-b.y)<28) return "boss";
  if(G.mode==="town") return "town";
  if(G.mode==="tower") return "tower";
  const reg=REGIONS[G.region];
  if(reg&&reg.theme==="tower") return "tower_gate";
  return reg&&reg.theme?reg.theme:"meadow";
}
```

호출부는 테마가 바뀔 때마다 `AudioMan.playBgm(musicThemeKey())`를 부르면 됩니다(같은 키면 함수가 무시).

### 6.3 SFX 키 매핑

- 게임 `index.html`의 `SFX_RECIPES` 키 **59개 전부**와 같은 id로 69종 중 59종이 1:1 대응합니다. → `sfx(name)` 함수 안에서 절차 합성 대신 `AudioMan.playSfx(name)`만 부르면 기존 호출부는 그대로 동작합니다.
- 신규 10종(기존 레시피에 없음): `mon_spawn`, `boss_spawn`, `player_respawn`, `enhance_success`, `enhance_fail`, `chest_open`, `quest_complete`, `ui_tab`, `ui_open`, `ui_close` — 각 이벤트 발생 지점에 추가로 연결해 주세요(힌트는 `manifest.json`의 `new_event_hint_ko`).
- 절차 합성 `SFX_RECIPES`는 **폴백으로 유지**를 권장합니다(버퍼가 아직 없거나 Web Audio가 막힌 WebView에서 기존 `sfx()` 그대로). `AudioMan.playSfx(id)`는 버퍼가 없으면 로드만 걸고 `false`를 반환하므로 `if(!AudioMan.playSfx(name)) sfxSynth(name);` 형태가 안전합니다.

### 6.4 Web Audio API 연동 예시 (권장)

BGM은 `AudioBufferSourceNode(loop=true)` + 크로스페이드, SFX는 미리 디코드한 버퍼 재생이 지연 0입니다. 기존 `AUDIO.musicGain`·`AUDIO.sfxGain` 볼륨 체계와 합치려면 아래 `musicGain`·`sfxGain`을 기존 노드에 연결하면 됩니다.

```js
// ── RPG 오디오 매니저 (Web Audio) ──────────────────────────────
const AUDIO_BASE = 'assets/audio/';
const AudioMan = {
  ctx:null, master:null, musicGain:null, sfxGain:null,
  buffers:new Map(), loading:new Map(), current:null, currentKey:null,
  enabled:true, musicVolume:0.55, sfxVolume:0.8, lastAt:{},

  unlock(){                                   // 첫 터치·키 입력에서 호출 (audioUnlock 안에서)
    if(!this.ctx){
      const AC = window.AudioContext || window.webkitAudioContext;
      if(!AC) return;
      this.ctx = new AC();
      const comp = this.ctx.createDynamicsCompressor();
      this.master = this.ctx.createGain(); this.master.connect(comp); comp.connect(this.ctx.destination);
      this.musicGain = this.ctx.createGain(); this.musicGain.connect(this.master);
      this.sfxGain = this.ctx.createGain(); this.sfxGain.connect(this.master);
      this.applyVolumes();
    }
    if(this.ctx.state !== 'running') this.ctx.resume().catch(()=>{});
  },
  applyVolumes(){ if(!this.ctx) return;
    this.master.gain.value = this.enabled ? 1 : 0;
    this.musicGain.gain.value = this.musicVolume;
    this.sfxGain.gain.value = this.sfxVolume;
  },
  load(url){                                   // URL → AudioBuffer (캐시 + 중복 요청 병합)
    if(this.buffers.has(url)) return Promise.resolve(this.buffers.get(url));
    if(this.loading.has(url)) return this.loading.get(url);
    const p = fetch(url)
      .then(r=>{ if(!r.ok) throw new Error(url+' '+r.status); return r.arrayBuffer(); })
      .then(ab=>new Promise((res,rej)=>this.ctx.decodeAudioData(ab,res,rej)))
      .then(buf=>{ this.buffers.set(url,buf); this.loading.delete(url); return buf; })
      .catch(e=>{ this.loading.delete(url); throw e; });
    this.loading.set(url,p); return p;
  },
  preload(urls){ return Promise.all(urls.map(u=>this.load(u).catch(()=>null))); },

  // BGM: 테마 전환 (1.2초 크로스페이드, 무결점 루프)
  async playBgm(key, fade=1.2){
    this.unlock();
    if(!this.ctx || this.currentKey===key) return;
    this.currentKey = key;
    let buf; try{ buf = await this.load(`${AUDIO_BASE}bgm/${key}.mp3`); }catch(e){ return; }
    if(this.currentKey!==key || !this.ctx) return;        // 로딩 중 다른 테마로 바뀜
    const t = this.ctx.currentTime;
    const src = this.ctx.createBufferSource(); src.buffer = buf; src.loop = true;
    const g = this.ctx.createGain();
    g.gain.setValueAtTime(0.0001, t); g.gain.linearRampToValueAtTime(1, t + fade);
    src.connect(g); g.connect(this.musicGain); src.start(t);
    const old = this.current; this.current = {src, g};
    if(old){
      try{ old.g.gain.cancelScheduledValues(t);
        old.g.gain.setValueAtTime(old.g.gain.value, t);
        old.g.gain.linearRampToValueAtTime(0.0001, t + fade);
        old.src.stop(t + fade + 0.05); }catch(e){}
    }
  },
  stopBgm(fade=0.6){
    const c = this.current; this.current = null; this.currentKey = null;
    if(!c || !this.ctx) return;
    const t = this.ctx.currentTime;
    try{ c.g.gain.cancelScheduledValues(t); c.g.gain.setValueAtTime(c.g.gain.value, t);
      c.g.gain.linearRampToValueAtTime(0.0001, t + fade); c.src.stop(t + fade + 0.05); }catch(e){}
  },

  // SFX: 버퍼 재생. 아직 버퍼가 없으면 로드만 걸어 두고 false 반환 → 호출부가 절차 합성으로 폴백
  playSfx(id, opt={}){
    if(!this.ctx || !this.enabled) return false;
    const url = `${AUDIO_BASE}sfx/${id}.${opt.fmt||'mp3'}`;
    const buf = this.buffers.get(url);
    if(!buf){ this.load(url).catch(()=>{}); return false; }
    const now = this.ctx.currentTime;
    if(now - (this.lastAt[id]||-9) < (opt.cooldown??0.03)) return true;   // 같은 소리 폭주 방지
    this.lastAt[id] = now;
    const src = this.ctx.createBufferSource(); src.buffer = buf;
    src.playbackRate.value = opt.rate ?? 1;
    const g = this.ctx.createGain(); g.gain.value = opt.gain ?? 1;
    let out = g;
    if(opt.pan && this.ctx.createStereoPanner){ const p=this.ctx.createStereoPanner(); p.pan.value=opt.pan; g.connect(p); out=p; }
    src.connect(g); out.connect(this.sfxGain); src.start(now);
    return true;
  }
};
// 첫 제스처에서 unlock + 자주 쓰는 SFX·현재 BGM 프리로드
['pointerdown','touchstart','keydown'].forEach(ev=>addEventListener(ev,()=>AudioMan.unlock(),{passive:true,once:false}));
```

호출 예:

```js
// sfx(name, gain) 안
function sfx(name, gain){
  const ok = AudioMan.playSfx(name, {gain: gain ?? 1, pan: (Math.random()-.5)*0.5, rate: 0.97 + Math.random()*0.06});
  if(ok) return;
  /* ... 아래는 기존 절차 합성 경로(변경 없음) ... */
}
// 게임 루프/모드 전환에서
AudioMan.playBgm(musicThemeKey());
// 부팅 프리로드(필요한 것만, 합계 ~0.6MB)
AudioMan.preload([
  `${AUDIO_BASE}bgm/town.mp3`, `${AUDIO_BASE}bgm/title.mp3`,
  ...['swing','hit','crit','hurt','block','shield_hit','cast_sword','cast_shield','cast_bow','cast_staff','cast_fist',
      'dash','blink','clone','arrow_rain','shield_slam','el_fire','el_ice','el_lightning','hit_slime','hit_bone',
      'hit_heavy','hit_dummy','mon_melee','mon_arrow','mon_bolt','mon_die','elite_die','drop','drop_rare','drop_unique',
      'coin','potion','levelup','ui','denied','equip','sell','craft','portal','waypoint','death','bosswarn','boss_hit']
     .map(id=>`${AUDIO_BASE}sfx/${id}.mp3`)
]);
```

### 6.5 HTML5 Audio 폴백 (Web Audio 미지원 WebView·iOS 저전력 모드)

```js
// BGM: <audio loop preload="auto"> — 첫 제스처 뒤 play()
const bgmEl = new Audio(); bgmEl.loop = true; bgmEl.preload = 'auto';
function playBgmFallback(key){ bgmEl.src = `${AUDIO_BASE}bgm/${key}.mp3`; bgmEl.play().catch(()=>{}); }
// SFX: 짧은 소리는 new Audio(url) 로 바로 재생 (매번 새 요소, 4~6개 동시 상한)
function playSfxFallback(id){ try{ const a = new Audio(`${AUDIO_BASE}sfx/${id}.mp3`); a.volume = 0.8; a.play().catch(()=>{}); }catch(e){} }
```

- iOS Safari/WebView는 **OGG Vorbis를 재생하지 못합니다 → 항상 MP3(또는 WAV)** 를 쓰세요.
- Web Tone 오디오 노드가 막힌 경우에도 기존 `AUDIO.fbPool` WAV 폴백은 그대로 남겨 두면 3중 안전망(Web Audio → `<audio>` → 절차 합성)이 됩니다.

### 6.6 볼륨·믹스 권장값

| 항목 | 권장 | 비고 |
|---|---|---|
| BGM (`musicGain`) | 0.55 (기존 musicVolume 슬라이더와 곱) | 모든 곡 -14 LUFS 기준으로 마스터링되어 곡간 체감 음량이 일정 |
| SFX (`sfxGain`) | 0.8 | SFX는 피크 -1 dBFS + RMS -18~-11.5 dBFS 레벨링 |
| BGM 크로스페이드 | 1.0~1.5초 | 전투 진입(`boss`)은 0.6초 빠르게도 좋음 |
| 동시 SFX 상한 | 기존 스로틀 유지(같은 id 30ms 쿨다운) | `playSfx`의 `cooldown` 옵션 |
| 이벤트별 gain 힌트 | `ui` 0.6 · `hit` 0.85 · `crit` 1.0 · `levelup` 0.9 · `drop_unique` 1.0 · `boss_spawn` 1.0 · `bosswarn` 0.85 · `death` 1.0 | `playSfx(id,{gain})` |

### 6.7 BGM 루프 품질 메모

- 루프는 **테일 폴드** 방식(곡 끝에서 넘친 꼬리·리버브·딜레이를 곡 시작에 합산)으로 만들어, 끝→처음 이음매에 클릭·무음이 없습니다. 지연(Delay) 이펙트도 템포에 맞춰 루프 안에서 순환합니다.
- MP3는 LAME gapless 헤더가 기록되어 디코드 길이가 마스터와 정확히 같습니다(예: title 60.000s, boss 38.400s). 루프 재생은 `AudioBufferSourceNode.loop=true`로 그대로 쓰면 됩니다.

## 7. QA 요약 다시 보기

```json
{
  "checked_files": 166,
  "bgm_files": 28,
  "sfx_files": 138,
  "failures": 0,
  "silent_files": 0,
  "clipping_files": 0,
  "total_bytes": 24913164
}
```
## 8. 제작·재현 방법

```bash
cd outputs/rpg_audio_set/tools
python3 compose_bgm.py --out ../raw/bgm          # 14곡 합성 (곡당 15~110초, 병렬 가능: --only title,boss)
python3 master_bgm.py                            # -14 LUFS / -1 dBTP 마스터링 → bgm/*.mp3(112k) · bgm/*.ogg(q3.5)
python3 compose_sfx.py                           # 69종 SFX 합성 → raw/sfx/*.wav (float)
python3 master_sfx.py                            # sfx/*.wav(16bit) · sfx/*.mp3(96k)
python3 qa_all.py                                # 전수 검수 → qa/qa_report.json (실패 시 exit 1)
python3 build_manifest.py && python3 build_readme.py
```

- 필요 패키지: Python 3.12 + numpy + ffmpeg(libmp3lame·libvorbis). 그 외 외부 라이브러리 없음.
- 중간 산출물(`raw/bgm`, `raw/master` float32 WAV 508MB)은 작업 스크래치(`scratch/rpg_audio_build/raw`)에 두고 `outputs/`에는 최종물만 남겼습니다.
- 결정론적(시드 고정)이라 같은 스크립트 = 같은 결과.

## 9. 협업실 전달

- 협업실 `rdsxtrhnkts`(AI 팀 협업실)에 `@Muse` 멘션으로 게시: `outputs/rpg_audio_set/` 경로 · manifest 요약 · 적용 가이드 · 회신 요청 항목.
- 저장소 `know-009/rpg-game` main 커밋 `1609164`에 반영·푸시 완료(작업 트리 `assets/audio/`). Pages URL `https://know-009.github.io/rpg-game/assets/audio/...` HTTP 200 확인(manifest·README·BGM 14/14·SFX 표본 8/8).
- 협업실 게시: seq 556(전달 본문) · seq 557(커밋·푸시·URL 200 후속 안내).

