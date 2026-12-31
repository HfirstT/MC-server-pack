# mc-server-pack

"한원탁의 놀이터" 서버 리소스팩 저장소. 플러그인이 만든 아이템에만 새 그림을 입힌다.

- 마인크래프트 26.3 (리소스팩 pack format 97.1)
- 네임스페이스 `hanolter`
- 그림은 **CC0 또는 직접 만든 것만** — 파일마다 [`CREDITS.md`](CREDITS.md)에 출처·라이선스를 적는다

## 그림을 입히는 방식

플러그인은 자기가 만든 아이템에 `custom_model_data` 문자열(예: `hanolter:golden_watering_can`)을 붙인다.
리소스팩은 바탕 바닐라 아이템의 아이템 정의에서 그 문자열일 때만 새 모델을 고르고, 아니면 **원래 바닐라 모델(fallback)**을 그대로 쓴다.
그래서 제작대에서 만든 금괭이는 금괭이 그림 그대로이고, 리소스팩 없이 접속해도 빈 그림이 나오지 않는다.

```
pack.mcmeta
assets/
  minecraft/items/<바탕 아이템>.json     ← custom_model_data 로 고르기 + fallback 은 바닐라 모델
  hanolter/models/item/<이름>.json       ← 모델
  hanolter/textures/item/<이름>.png      ← 64×64 그림 (예전 그림은 16×16)
CREDITS.md                               ← 그림마다 출처·라이선스
tools/validate.py                        ← 리소스팩 검사
tools/make_textures.py                   ← 직접 만든 도트 그림의 원본 (글자 격자)
tools/vanilla_items/<바탕 아이템>.json   ← 단순 모델이 아닌 바탕의 바닐라 아이템 정의 (fallback 비교용)
```

바닐라 그림·모델 자체는 바꾸지 않는다. `assets/minecraft/` 아래에는 `items/*.json`만 둔다.

## 지금 들어 있는 그림

| 아이템 | `custom_model_data` 값 | 바탕 아이템 |
| --- | --- | --- |
| 황금 물뿌리개 | `hanolter:golden_watering_can` | `golden_hoe` |
| 지폐 | `hanolter:banknote` | `paper` |
| 강화석 | `hanolter:reinforce_stone` | `amethyst_shard` |
| 불씨석 | `hanolter:ember_stone` | `blaze_powder` |
| 녹청 꽃돌 | `hanolter:verdigris_bloom` | `green_dye` |
| 강철 심 | `hanolter:steel_core` | `netherite_scrap` |
| 붉은 맥석 | `hanolter:red_vein` | `nether_wart` |
| 쪽빛 결정 | `hanolter:azure_crystal` | `prismarine_crystals` |
| 사금 덩이 | `hanolter:gold_grain` | `gold_nugget` |
| 맑은 핵 | `hanolter:clear_core` | `ghast_tear` |
| 초록 별조각 | `hanolter:green_shard` | `prismarine_shard` |
| 토기 조각 | `hanolter:relic_pottery_shard` | `brick` |
| 돌 화살촉 | `hanolter:relic_stone_arrowhead` | `flint` |
| 옛 동전 | `hanolter:relic_old_coin` | `gold_nugget` |
| 녹슨 열쇠 | `hanolter:relic_rusty_key` | `iron_nugget` |
| 점토 인장 | `hanolter:relic_clay_seal` | `clay_ball` |
| 화석 뼈 | `hanolter:relic_fossil_bone` | `bone` |
| 조개 장신구 | `hanolter:relic_shell_ornament` | `nautilus_shell` |
| 수정 조각 | `hanolter:relic_crystal_shard` | `amethyst_shard` |
| 전설 유물 — 별의 눈물 | `hanolter:legend_star_tear` | `nether_star` |
| 전설 유물 — 잠든 바다의 진주 | `hanolter:legend_deep_pearl` | `heart_of_the_sea` |
| 전설 유물 — 잊힌 왕의 메아리 | `hanolter:legend_king_echo` | `echo_shard` |
| 향신료 | `hanolter:spice` | `glowstone_dust` |
| 야생 버섯 | `hanolter:wild_mushroom` | `brown_mushroom` |
| 꿀 | `hanolter:honey` | `honey_bottle` |
| 광맥 지도 | `hanolter:vein_map` | `map` |
| 특수 미끼 | `hanolter:special_bait` | `fermented_spider_eye` |
| 레시피 쪽지 | `hanolter:recipe_note` | `paper` |
| 비전 레시피 (일반) | `hanolter:secret_recipe_normal` | `flower_banner_pattern` |
| 비전 레시피 (희귀) | `hanolter:secret_recipe_rare` | `flower_banner_pattern` |
| 비전 레시피 (전설) | `hanolter:secret_recipe_legend` | `flower_banner_pattern` |
| 고대 도면 조각 | `hanolter:blueprint_piece` | `disc_fragment_5` |
| 고대 도면 (일반) | `hanolter:blueprint_normal` | `paper` |
| 고대 도면 (희귀) | `hanolter:blueprint_rare` | `paper` |
| 고대 도면 (전설) | `hanolter:blueprint_legend` | `paper` |
| 보물 지도 조각 | `hanolter:treasure_map_piece` | `globe_banner_pattern` |
| 보물 지도 | `hanolter:treasure_map` | `filled_map` |
| 지폐 1~9탁 (작은 동전) | `hanolter:money_coin_small` | `paper` |
| 지폐 10~99탁 (큰 동전) | `hanolter:money_coin_large` | `paper` |
| 지폐 100~999탁 (깔끔한 동전) | `hanolter:money_coin_fine` | `paper` |
| 지폐 10,000~99,999탁 (수표) | `hanolter:money_check` | `paper` |
| 지폐 100,000탁 이상 (돈 보따리) | `hanolter:money_bag` | `paper` |
| 탐사 나침반 | `hanolter:explorer_compass` (그림 `explorer_compass_00`~`31`, 바늘 방향마다 한 장) | `compass` |
| 농사 도시락 | `hanolter:meal_harvest_box` | `cooked_beef` |
| 어부의 국밥 | `hanolter:meal_fish_soup` | `mushroom_stew` |
| 광부의 주먹밥 | `hanolter:meal_miner_rice` | `cooked_chicken` |
| 호박 스튜 | `hanolter:meal_pumpkin_stew` | `pumpkin_pie` |
| 참돔구이 정식 | `hanolter:meal_sea_bream_feast` | `cooked_salmon` |
| 탐험 도시락 | `hanolter:meal_explorer_lunchbox` | `cookie` |
| 꿀 고기찜 | `hanolter:meal_honey_pork_stew` | `cooked_porkchop` |
| 향신료 생선구이 | `hanolter:meal_spice_grilled_fish` | `cooked_cod` |
| 특별 음식 — 농부 (등급 3개 공통) | `hanolter:meal_special_farmer` | `golden_carrot` |
| 특별 음식 — 어부 (등급 3개 공통) | `hanolter:meal_special_fisher` | `cooked_salmon` |
| 특별 음식 — 광부 (등급 3개 공통) | `hanolter:meal_special_miner` | `cooked_mutton` |
| 특별 음식 — 탐험가 (등급 3개 공통) | `hanolter:meal_special_explorer` | `cooked_rabbit` |
| 비상 음식 — 농사 도시락 | `hanolter:meal_emergency_harvest_box` | `bread` |
| 비상 음식 — 어부의 국밥 | `hanolter:meal_emergency_fish_soup` | `cod` |
| 비상 음식 — 광부의 주먹밥 | `hanolter:meal_emergency_miner_rice` | `baked_potato` |
| 정체불명의 죽 | `hanolter:mystery_porridge` | `mushroom_stew` |
| 응급 붕대 | `hanolter:emergency_bandage` | `paper` |
| 숙성 항아리 (아이템만) | `hanolter:aging_jar` | `barrel` |
| 낡은 인챈트 북 (도구용) | `hanolter:worn_enchant_book_tool` | `book` |
| 낡은 인챈트 북 (낚싯대용) | `hanolter:worn_enchant_book_rod` | `book` |
| 대장장이 인챈트 북 (도구용) | `hanolter:smith_enchant_book_tool` | `book` |
| 대장장이 인챈트 북 (낚싯대용) | `hanolter:smith_enchant_book_rod` | `book` |
| 수선 북 | `hanolter:mending_book` | `book` |
| 자물쇠 | `hanolter:chest_lock` | `tripwire_hook` |
| 칭호북 | `hanolter:title_book` | `written_book` |
| 물고기 42종 (64×64) | `hanolter:fish/<물고기 id>` — 그림 `textures/item/fish/<id>.png` | 플러그인 `fish.yml`의 `material` (`cod`·`salmon`·`tropical_fish`·`pufferfish`) |
| 커스텀 작물 12종 수확물 (64×64) | `hanolter:<작물 id>` | `crops.yml`의 `produce` 염료 |
| 커스텀 작물 12종 씨앗 (64×64) | `hanolter:<작물 id>_seed` | `beetroot_seeds` / `wheat_seeds` |
| 커스텀 작물 성장 단계 표시 (64×64, 아래쪽 정렬, v0.8.0부터 바닐라 작물처럼 # 모양 입체 `minecraft:block/crop`) | `hanolter:<작물 id>_stage0`~`3` | `crops.yml`의 `produce` 염료 (표시 엔티티) |
| 직업북 6색 (64×64) | `hanolter:job_book_<farmer·fisher·miner·cook·blacksmith·explorer>` | `book` |
| 새 요리 3종 (64×64) | `hanolter:meal_beef_stew`·`meal_kimchi_stew`·`meal_bibimbap` | `cooked_mutton`·`rabbit_stew`·`beetroot_soup` |
| 점프맵 힌트 쪽지 (64×64) | `hanolter:jumpmap_hint` | `paper` |
| 새 작물 3종 상추·시금치·옥수수 (64×64) | `hanolter:<lettuce·spinach·corn>`, `_seed`, `_stage0`~`3` | 수확물·단계 `light_blue_dye`·`blue_dye`·`purple_dye`, 씨앗 `beetroot_seeds`·`beetroot_seeds`·`wheat_seeds` (플러그인 작물 추가 후 보임) |

작물 12종: 쪽파 `green_onion`, 고추 `chili_pepper`, 배추 `napa_cabbage`, 무 `radish`, 양파 `onion`, 마늘 `garlic`, 콩 `soybean`, 토마토 `tomato`, 딸기 `strawberry`, 보리 `barley`, 참깨 `sesame`, 벼 `rice`.

v0.4.0부터 나머지 그림(특수 광물·유물·탐험 재료·지도·요리·책·도구·돈)도 64×64로 바뀌었다. v0.5.0에서 특별 음식 4종도 64×64로 바뀌었다. 탐사 나침반·비상 음식은 예전 16×16 그대로다.

## 그림 추가 방법

1. **그림 넣기** — 64×64 PNG(배경 투명)를 `assets/hanolter/textures/item/<이름>.png`에 넣는다. 이름은 영어 소문자·숫자·밑줄.
   - 직접 도트로 그릴 때는 `tools/make_textures.py`의 `ART`에 글자 격자를 추가하고 `python3 tools/make_textures.py`를 실행해도 된다.
2. **모델 만들기** — `assets/hanolter/models/item/<이름>.json`

   ```json
   {
     "parent": "minecraft:item/generated",
     "textures": { "layer0": "hanolter:item/<이름>" }
   }
   ```

   손에 드는 도구 모양이면 `minecraft:item/handheld`.
3. **바탕 아이템에 연결** — `assets/minecraft/items/<바탕 아이템>.json`의 `cases`에 한 줄 추가. 파일이 없으면 아래처럼 새로 만든다 (`fallback`은 꼭 그 아이템의 원래 바닐라 모델).

   ```json
   {
     "model": {
       "type": "minecraft:select",
       "property": "minecraft:custom_model_data",
       "cases": [
         { "when": "hanolter:<이름>", "model": { "type": "minecraft:model", "model": "hanolter:item/<이름>" } }
       ],
       "fallback": { "type": "minecraft:model", "model": "minecraft:item/<바탕 아이템>" }
     }
   }
   ```

   바닐라 아이템 정의가 단순 모델이 아닌 아이템(활·나침반·색이 입혀지는 아이템 등)은 `fallback`에 바닐라 정의 전체를 그대로 넣어야 한다.
   그 바닐라 정의(마인크래프트 26.3)를 `tools/vanilla_items/<바탕 아이템>.json`에 그대로 두면, 검사가 `fallback`이 그 파일과 똑같은지 확인한다 (지금은 `compass`, 그리고 바닐라 모델이 `minecraft:block/barrel`인 `barrel`).
   탐사 나침반은 바닐라 나침반과 같은 구조(자석석 추적 여부 → 바늘 각도 32단계)에 그림만 `explorer_compass_00`~`31`로 바꿔 바늘이 그대로 움직인다.
4. **`CREDITS.md`에 적기** — 파일 경로, 출처 URL, 작가, 라이선스(CC0 또는 직접 제작), 수정 내용.
5. **검사** — `python3 tools/validate.py` (PR을 올리면 자동으로도 돈다).
6. 플러그인(`MC-server`) 쪽 YAML의 `model` 키에 `hanolter:<이름>`을 적는다 (별도 PR).

## 릴리스

main에 머지된 뒤 `v*` 태그를 올리면 GitHub Actions가 검사 → zip → GitHub 릴리스까지 한다. 검사가 실패하면 릴리스는 만들어지지 않는다.

```bash
git tag v0.1.0
```

```bash
git push origin v0.1.0
```

릴리스 설명에 **zip 직접 다운로드 주소와 SHA-1**이 적힌다. 운영자는 그 두 값을 `server.properties`의 `resource-pack`·`resource-pack-sha1`에 그대로 복사한다.
리소스팩을 고칠 때마다 새 태그(`v0.1.1` …)를 올리고 두 값을 바꾼다. 이미 올린 태그는 다시 쓰지 않는다 (주소가 같으면 클라이언트가 옛 파일을 계속 쓴다).

## GUI 그림 배경 (v0.6.0부터)

플러그인 GUI 제목에 리소스팩 폰트 글자를 넣어 상자 화면 위에 배경 그림을 덮는다(MC-server #330).

- 배경 그림: `assets/hanolter/textures/gui/<화면>.png` — 가로 196(상자 화면 176 + 좌우 여백 10), 세로 114 + 18×줄 수. 칸 자리는 바닐라 칸 위치 그대로.
- 배경 글자 폰트 `hanolter:gui`: `assets/hanolter/font/gui.json` (`ascent` 13 → 그림 위 끝 = 화면 위 끝)
- 간격 글자 폰트 `hanolter:space`: 음수 `U+F800+n` = -n, 양수 `U+F900+n` = +n (n = 1·2·4·8·16·32·64·128)
- 플러그인 쪽 이동: 배경 앞 -18(제목 시작 8 + 여백 10), 배경 뒤 -(196+1)+18 = -179 → 제목 글자가 원래 자리(x=8)로 돌아온다. 배경 글자는 흰색(#FFFFFF)으로 써야 그림 색이 어두워지지 않는다.
- 투명 칸 아이템: `hanolter:gui/blank` (바탕 `paper`)
- 큰 버튼 글자: 갈무리9 도트 글꼴(Galmuri, SIL OFL 1.1)로 그림에 새김 (v0.6.1)

| 글자 | 화면 | 줄 | 글자 | 화면 | 줄 |
| --- | --- | --- | --- | --- | --- |
| U+E100 | main-menu | 6 | U+E10E | mailbox | 6 |
| U+E101 | job-menu | 6 | U+E10F | title-menu | 6 |
| U+E102 | codex-main | 6 | U+E110 | cook-recipe-book | 6 |
| U+E103 | codex-crop | 6 | U+E111 | smith-enhance | 3 |
| U+E104 | codex-fish | 6 | U+E112 | smith-special | 3 |
| U+E105 | codex-mineral | 6 | U+E113 | smith-enchant-craft | 3 |
| U+E106 | codex-cook | 6 | U+E114 | vein-map | 3 |
| U+E107 | codex-relic | 6 | U+E115 | blueprint-combine | 3 |
| U+E108 | shop-main | 3 | U+E116 | explore-record | 6 |
| U+E109 | shop-sell | 6 | U+E117 | compass | 3 |
| U+E10A | shop-buy | 6 | U+E118 | lock-keypad | 6 |
| U+E10B | shop-confirm | 1 | U+E11A | gacha (뽑기 연출) | 3 |
| U+E10C | job-book-shop | 3 | U+E121~E126 | 숙성 항아리 1~6줄 | 1~6 |
| U+E10D | tax-office | 4 | U+E127 | attendance-board (출석 도장판) | 6 |
| | | | U+E128 | quest-board (의뢰 게시판) | 6 |
| | | | U+E129 | coop (협동 목표) | 3 |
| | | | U+E12A | codex-item (새 도감 6종 공용) | 6 |

## 움직이는 그림 (v0.7.0부터)

그림에 프레임을 세로로 이어 붙이고 옆에 `.png.mcmeta`를 둔다(`frametime` 틱마다 다음 프레임).

| 그림 | 효과 | 프레임 × 틱 |
| --- | --- | --- |
| 전설 물고기 7종, 전설 유물 3종 | 빛 띠 + 별 깜빡임 | 10 × 2 |
| 강화석, 특수 광물 8종 | 빛 띠 + 별 깜빡임 | 12 × 3 |
| `hanolter:gui/lantern` (바탕 `paper`) | GUI 등불 불꽃 일렁임 | 6 × 4 |
| `hanolter:fx/burst_<common·uncommon·rare·legendary>` (바탕 `paper`) | 뽑기 결과 빛 터짐 | 8 × 1 |

메인 메뉴 배경의 등불은 지우고, 플러그인이 칸 13·31에 등불 아이템을 둔다(MC-server #339).

## GUI 버튼 아이콘 · 요리사 솥 · 대장장이 모루 (v0.8.0부터)

- 버튼 아이콘 19종 `hanolter:gui/<prev·next·back·close·page·confirm·cancel·claim_all·mail_money·mail_notice·pay_tax·unequip·sell_all·info·reward·fee·chance·rules·support>` (바탕 `paper`) — MC-server #347
- 외형 모델 `hanolter:station/cook_pot`·`hanolter:station/smith_anvil` (바탕 `paper`, 입체 JSON 모델, 재질 `textures/block/station/`) — MC-server #350. 바닐라 가마솥·모루를 살짝 크게 감싼다(-0.2~16.2).
- 커스텀 작물 성장 단계 모델은 `minecraft:block/crop`(# 4장) — MC-server #346

## 오픈 콘텐츠 그림 (v0.9.0부터)

| 값 (`custom_model_data`) | 바탕 아이템 | 쓰는 곳 |
| --- | --- | --- |
| `hanolter:fish/midnight_fish` | `tropical_fish` | 자정의 물고기 (MC-server #372) |
| `hanolter:meal_weird_dish` | `mushroom_stew` | 정체불명의 요리 (MC-server #373) |
| `hanolter:trophy/<도감>` | `paper` | 도감 트로피 11종 — crop, fish, mineral, cook, relic, plant, gather, disc, sherd, trim, rare (MC-server #369) |

## 유물 25종 · 요리 28종 (v0.10.0부터)

- 유물: `hanolter:relic_<id>` — 바탕 아이템은 MC-server #388 표 (brick, stick, iron_nugget, nautilus_shell, prismarine_shard, paper, flint, copper_ingot, gold_nugget, clay_ball, iron_ingot, quartz, leather, gold_ingot, echo_shard)
- 요리: `hanolter:meal_<id>` — 바탕 아이템은 MC-server #391 댓글 표 (mushroom_stew, bread, baked_potato, pumpkin_pie, cooked_beef, honey_bottle)
