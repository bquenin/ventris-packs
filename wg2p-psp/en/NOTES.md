# Warship Gunner 2 Portable in English: notes

Working notes for the pack: how the strings are written, the names and terms chosen, what has been seen on
screen and what is still open. The pack is a first full pass of the whole script: a working translation, not
a polished one.

## How it is made

Machine translated from the game's own Japanese script, directed by bquenin, and not reviewed by a person
who reads Japanese.

Warship Gunner 2 Portable (2009) was not released in English. The PlayStation 2 game it is made from was, by
Koei in 2006, as Naval Ops: Warship Gunner 2. That release is a reference for established names only, read
on the public pages below. Every line is translated from the Japanese of the portable game; no wording is
taken from the English release.

Sources, in the tables below:

- **fandom**: the pages on Warship Gunner 2 at <https://naval-ops.fandom.com>.
- **akurasu**: the Warship Gunner 2 pages at <https://akurasu.net> (flow chart, weapons data, secrets), which
  give the Japanese and Koei's English side by side.
- **jawiki**: the Japanese Wikipedia's page ウォーシップガンナー2 鋼鉄の咆哮.
- **real**, **navy usage**, **Norse myth**: a real thing, a rank or a mythical name, as English writes it.
- **reading**: the plain reading of the katakana; no English source was found.
- **pack**: this pack's own choice. Where Koei's word is known and differs, the note gives it.

## How many strings

15,094 strings in the script. The pack gives every one a player reads. "With Japanese" counts the strings
that hold kana, kanji or wide letters; the rest are numbers, blanks and codes.

| part | strings | in the pack | with Japanese | left in Japanese |
| --- | --- | --- | --- | --- |
| menus | 7,813 | 6,714 | 6,694 | 55 |
| tutorials | 1,980 | 1,197 | 1,196 | 0 |
| ships | 573 | 573 | 573 | 0 |
| story | 4,728 | 4,706 | 4,659 | 0 |

The 55 left are the character palettes of the name entry (`dat-18.007` to `dat-18.063`, without the few that
hold none): kana and kanji to pick from, not words.

## How the strings are written

- American spelling.
- Military stays military: orders are short, ranks are kept. Rough stays rough; jokes, puns and threats keep
  their strength.
- The game's codes stay as they are: `#` for breaks, colors, widths and buttons, `~` for values.
- `#c` (color) takes every hexadecimal digit after it, so a word that starts with A to F would lose
  letters. A space, or the narrow space `@` where the game knows it (`dat-16`, `dat-43`), goes between.
- Part names are put together by the game from pieces (`10cm` + ` Gun ` + `45Cal. ` + `Twin`), so the pieces
  hold the spaces between the words.
- `Weapons`, `Auxiliary` and the like are cut short where the label is narrow: `Wpn 1`, `Aux`, `Facil.`,
  `F.Bridge`, `A.Bridge`, `Jpn.`, `Ger.`, `AA` (anti-air), `ASW` (anti-submarine), `HA` (high-angle), `MG`.
- In lists, ship types use the hull symbols: DD destroyer, CA cruiser, BB battleship, CV carrier, BV aviation
  battleship, FF frigate, SS submarine.
- Ship plans are named by nation, type and number, in 24 letters: `Japanese Battleship VIII`,
  `Japanese Aviation BB III`, `US Cruiser IX`; the others by class, `Fletcher Class`.
- 先輩, as Nagi and Werner use it, stays `senpai`.
- In the gallery, the small readings of Japanese words under a title are left out.
- Strings the developers left for themselves, marked `(auto)` in the tutorials, are translated briefly.

## Limits

Measured on screen, in the game's narrow letters. A program checks all but the labels and the chips over the whole pack.

| where | letters a line | lines |
| --- | --- | --- |
| dialogue, with a portrait | 44 | 3; a longer speech goes on to a second page |
| subtitle at the bottom of a scene | 52 | 1 or 2, as the original |
| narration over the map | 42, 44 at the most | as the original |
| radio talk at the top of a battle | 66 | 1 |
| help and descriptions in the menus | 33 to 47, by the box | 3 to 5 |
| objective and failure condition in the briefing | 26 | 1 |
| gallery text, drawn at nine tenths of the width | 48 | as the original |
| labels at the left of the refit screen | 8 | 1 |
| category chips of the research screen | 12 | 1 |
| ship plan names | 24 bytes | 1 |

## People

| Japanese | English | source | note |
| --- | --- | --- | --- |
| シュルツ | Schultz | fandom | Reinhard Schultz (ライナルト), Lieutenant Commander; the captain |
| ナギ | Nagi | fandom | Ensign; the adjutant |
| ヴェルナー | Werner | reading, German name | Klaus Werner, Lieutenant; the XO |
| 筑波 | Tsukuba | fandom | Takashige Tsukuba, Special Service Lieutenant of the Japanese Navy |
| ブラウン | Braun | fandom | Ernestine Braun, Lieutenant and doctor |
| ガルトナー | Gartner | fandom | Albert Gartner |
| ヴァイセンベルガー | Weisenberger | fandom | Friedrich Weisenberger |
| 天城仁志 | Hitoshi Amagi | fandom |  |
| 君塚 | Kimizuka | fandom | Akinari Kimizuka |
| ガーフィールド | Garfield | reading | Conrad Garfield |
| ギブソン | Gibson | reading | Stanley Gibson |
| 八重, やえ | Yae | reading |  |

The adjutant is addressed and speaks by rank; the captain is `Captain` to the crew and `Commander` to
superiors.

## Nations, places, organizations

| Japanese | English | source | note |
| --- | --- | --- | --- |
| ウィルキア | Wilkia | fandom |  |
| ウィルク | Wilk | jawiki | the people the country is named after |
| 近衛軍 | Royal Guard | pack |  |
| 帝国 | Empire | fandom |  |
| 国防軍 | Defense Force | pack |  |
| 自由軍, 解放軍 | Freedom Forces | fandom |  |
| シェルドハーフェン | Schildhafen | akurasu |  |
| シュヴァンブルグ, シュヴァンブルク | Schwannburg | akurasu |  |
| スキズブラズニル | Skidbladnir | Norse myth | the dock ship |
| ゲイルヴィムル | Geirvimul | akurasu |  |
| ガドゥン, ガトゥン | Gatun | real; akurasu |  |
| ラタトスク | Ratatosk | Norse myth | a destroyer |
| 韃靼海峡, 間宮海峡 | Strait of Tartary | real |  |
| 小笠原 | Ogasawara | real | Koei wrote Bonin Island |

## Superweapons

| Japanese | English | source | note |
| --- | --- | --- | --- |
| ヴィルベルヴィント | Wirbelwind | fandom |  |
| ドレッドノート | Dreadnought | fandom |  |
| デュアルクレイター | Dual Crater | fandom |  |
| アルケオプテリクス | Archaeopteryx | fandom |  |
| ハリマ | Harima | fandom |  |
| ムスペルヘイム | Musspellheim | fandom |  |
| ドーラ・ドルヒ | Dora Durhi | fandom |  |
| ハボクック | Habakkuk | fandom |  |
| グロースシュトラール | Trollslegur | fandom | Koei's name; the Japanese is Grosstrahl, "great beam" |
| フォーゲル・シュメーラ | Vogel Sumera | fandom |  |
| 荒覇吐 | Arahabaki | fandom |  |
| アマテラス | Amaterasu | fandom |  |
| ヴォルケンクラッツァー | Druna Skass | fandom | Koei's name; the Japanese is Wolkenkratzer, "skyscraper" |
| ヘル・アーチェ | Hell Atsche | fandom |  |
| リヴァイアサン, レヴィアタン | Leviathan | fandom |  |
| ノーチラス | Nautilus | fandom |  |
| フィンブルヴィンテル | Ragnarok | fandom | Koei's name; the Japanese is Fimbulwinter |
| 超兵器 | superweapon | pack | Koei's own word varies |

## Weapons and parts

| Japanese | English | source | note |
| --- | --- | --- | --- |
| 高角砲 | High-Angle Gun | akurasu |  |
| 機銃 | Machine Gun | akurasu |  |
| バルカン砲 | Vulcan Gun | pack | Koei: Revolving Gun |
| ガトリング | Gatling Gun | pack | Koei: Gatling Cannon |
| 速射砲 | Rapid-Fire Gun | pack | Koei: High-V Gun |
| 怪力線 | Death Ray Projector | pack | Koei: Xray Projector Device |
| 荷電粒子 | Particle Gun | akurasu | Koei: Charged Particle Gun |
| カニ光線 | Crab Ray | akurasu |  |
| ねこビーム | Cat Beam | akurasu |  |
| にゃんこビーム | Kitty Beam | akurasu |  |
| レールガン | Railgun | akurasu |  |
| 波動砲 | Wave Gun | akurasu |  |
| 焼夷榴弾砲 | Napalm Howitzer | akurasu |  |
| 噴進砲 | Rocket Gun | pack |  |
| 多弾頭 | Cluster | pack | Koei: Multi-Warhead |
| 多目的 | Multi-Purpose | akurasu |  |
| 爆雷 | Depth Charge | akurasu |  |
| 音波探信儀 | Sonar | akurasu |  |
| 電波探信儀 | Radar | akurasu |  |
| 電波照準儀 | Fire Control Radar | akurasu |  |
| 発砲遅延装置 | Firing Delay System | akurasu |  |
| 自動装填装置 | Auto Reload System | pack | Koei: Autoloader System |
| 自動迎撃システム | Auto Intercept System | akurasu |  |
| 火器管制装置 | Weapons Command System | akurasu |  |
| イージス | Aegis | akurasu |  |
| 電磁防壁 | Electromagnetic Shield | pack | Koei: Electromagnetic Barrier |
| 防御重力場 | Gravity Field | pack | Koei: Defense Field |
| 電波妨害装置 | Jamming System | pack | Koei: Jamming Device |
| 自動消火装置 | Auto Fire Extinguisher | akurasu |  |
| 応急注排水装置 | Emergency Pump | pack | Koei: Emergency Drainage System |
| 謎の装置 | Enigmatech | pack | Koei: Mysterious Device |
| お守り装置 | Good Luck Charm | pack |  |
| お得装置 | Discount Device | pack | Koei: Discount Equipment |
| 無限装填装置 | Ammo Assembler | pack |  |
| 主缶 | Boiler | pack |  |
| 主機 | Turbine | pack |  |
| 煙突 | Funnel | pack |  |
| 前艦橋 | Forward Bridge | pack |  |
| 後艦橋 | Aft Bridge | pack |  |
| 射出機 | Launcher | pack |  |
| カタパルト | Catapult | pack |  |

Real guns, ships and aircraft have their usual English names. Japanese aircraft that go by a name have it in
romaji (`Shiden Kai`, `Ryusei Kai`), those that go by a type have their designation (`B5N Type 97`, `E13A Type 0`).

## Medals, ranks, system words

| Japanese | English | source | note |
| --- | --- | --- | --- |
| 白鳥賞 | Silver Swan | pack |  |
| 副長 | XO | navy usage |  |
| 副官 | Adjutant | navy usage |  |
| 少佐 | Lieutenant Commander | navy usage | in talk, `Commander` |
| 大佐 | Captain | navy usage |  |
| 艦長 | Captain | navy usage |  |
| 少将 | Rear Admiral | navy usage |  |
| 研究開発 | Research | pack |  |
| 換装 | Refit | pack |  |
| 主目標 | Primary Objective | pack |  |
| 副目標 | Secondary Objective | pack |  |
| 功績 | merit | pack |  |
| 双胴 | Twin | pack |  |
| 巡洋艦 | Cruiser | real |  |
| 駆逐艦 | Destroyer | real |  |
| 航空戦艦 | Aviation Battleship | pack |  |

## Most open to argument

- `Trollslegur`, `Druna Skass` and `Ragnarok` are Koei's names. The Japanese has the German words
  Grosstrahl and Wolkenkratzer, and Fimbulwinter.
- `Vulcan Gun`, `Rapid-Fire Gun` and `Death Ray Projector` follow the Japanese and not Koei.
- `Radar` and `Sonar` for 電波探信儀 and 音波探信儀, which are period words for them.
- `Enigmatech` for 謎の装置, "mysterious device".
- `senpai`, kept.
- Two aircraft names are readings with no source: `Mihawk` (ミホーク), `Windig` (ヴィンディッヒ); `Fledermaus` stands for
  ブレーダーマオス, and `Jinden` for 神電, to keep it apart from 震電 `Shinden`.
- Names in the staff roll are romanized by their usual readings, without a source for each; 禾 刀郷 and 李 俊 are
  guesses.
- Some of the default ship names (`dat-18.074` to `dat-18.323`) have more than one reading.
- The titles of the stages are the pack's own translations, not Koei's.
- `bev-365.037` says the Atlantic where the game says the Pacific (太平洋), a slip: the patrol is between France and
  Britain.

## Left in Japanese

Pictures with text drawn into them are not strings, and are left alone: the card after the opening that says
"And now, March 25, 1939, 1200 hours, two hours after the attack", the stamp for a failed operation in the battle
report, the page of key assignments under Controls, and the quick menu in battle. So are the palettes of the
name entry.

## Seen on screen

All in PPSSPP, from power-on. The letters are narrow and even.

- The main menu, the difficulty box, the options with Display and Save Settings, the Load dialog without a save.
- The tutorial menu, and parts of all three tutorials: operating a ship; Refit Mode with its basic
  operation and handy functions; the research menu, the category chips, the development tree, and carrying out
  development, to its end.
- The refit screen: the menus at the left, the engine and facility lists, the upgrade slots, the status lines.
- The research screen: the status list, the trees of guns, hulls, depth charges and special shells, the part
  window, the details of a gun.
- The opening: the date card, the first mission with its radio talk and objectives, the pause menu, leaving the
  area, the dialogue after it, the first narration over the map.
- Naming the unit, the title card of the second stage, its briefing, its start, a retreat, and the battle report
  with a hint after it.

Only built, not seen: everything after the start of the second stage, the dock and the Captain's Room, the
exercises and the other modes, the gallery, the medals, the aircraft lists, multiplayer, the staff roll and
the endings. Expect a line there now and then that is too long for its box. Nothing has been tried on a real PSP.
