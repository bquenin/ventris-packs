# Super Robot Wars Z in English: notes

Working notes for the pack: the names and terms chosen, how the strings are written, what has been seen on
screen and what is still open. The pack is a first full pass of the whole script: a working translation, not
a polished one.

## How it is made

Machine translated from the game's own Japanese script, directed by bquenin, and not reviewed by a person who
reads Japanese. No fan translation of this game was opened, in any language.

The game (2008) was never released in English, but most of what is in it was: the series, their characters and
machines, and later games of the same line. So a name was looked up, never remembered, in this order:

- **official**: the rights holder's own English. The English GUNDAM Official Website, THE BIG O's, Sunrise's
  and Eureka Seven's sites; the English text of Super Robot Wars V, X, T, 30, Y and OG The Moon Dwellers, as
  Akurasu copies it out; and Latin letters that the game itself shows.
- **reference**: a reference work's spelling where nothing official was found: Akurasu's pages on this game
  (CC BY), Wikipedia, Anime News Network's encyclopedia, AniList, and the series' Fandom wikis.
- **ours**: neither has it, or our wording differs from what the source prints.

Public pages were read for names and facts only; no wording is taken from them.

## How many strings

The game has 149,097 strings. 146,658 of them hold kana or kanji (rows of dashes alone do not count), and 145,948 of
those are in the pack. The 710 left out are 703 names that the program gives its pilots for itself and that no list
shows (`compdata`), and 7 that are no words: three marks of the name entry (`あ`, `ア`, `漢`), two rows of dashes behind a dot
and two signs of the message printer.

| part | strings | with kana or kanji | of these in the pack |
| --- | --- | --- | --- |
| stages: scenes | 71,090 | 71,018 | 71,018 |
| stages: captions, conditions, keywords | 2,113 | 2,044 | 2,044 |
| battle lines | 58,740 | 58,380 | 58,380 |
| library | 4,922 | 3,895 | 3,895 |
| menus, lists, tutorial texts, staff roll | 12,232 | 11,321 | 10,611 |

## How the strings are written

- American spelling. Straight quotes.
- 「」 around a line becomes `"`; （） around a whole line is a thought and stays as `( )`.
- 《》 marks a term with an entry in the stage's keywords, and the game finds the entry by its spelling: what is
  between them must be the term of the stage's `-info` file, letter for letter. Changing such a term means changing
  it in the `-info` file and in every line of that stage, and in the library's keyword.
- `…` becomes `...`; `！？` becomes `?!`. `〜` at the end of a word becomes a longer word or a dash; `~` is kept
  around the captions of places, and in titles that show it.
- `{HERO}`, `{HERO_FULL}`, `{HERO_SHORT}`, `{GIVEN_NAME}`, `{HERO_FAMILY}` and `{SQUAD}` stay as tags. The player
  names the hero and the squad, so no line leans on their spelling. The squad is ZEUTH by default.
- A box of dialogue holds three lines, and a battle's holds two. A line is written on one row, and `ventris` breaks it by the
  width of the letters.
- A ship's name takes no `the` when it is called ("Argama, launch!") and takes `the` in running text ("the
  Argama"). A machine the same. Overdevil takes none.
- Library and keyword entries: past tense for what happens in the story, present for what someone or something is.
  Several entries share a paragraph in the Japanese that serves a man and a woman; each has its own pronoun here.
- A condition that is なし is `None`; `No` is kept for the answer to a question.
- Labels are cut short where the field is narrow: `Mor.` morale, `Sqd.` squad (on the unit's page), `Atk. Ctr. Def.
  Evd. Cmb.` on the screen before a battle, `CQB RNG SKL DEF EVD ACC` the pilot's stats, `(LS)` and `(WM)` the landship and
  walker machine forms of a Xabungle ship, `HE` High-Energy, `MG` Machine Gun, `MS`, `MA`.

### Shouts and attack names

- The attack's name in a shout is the name in the weapon list: 「ダブルバーニングファイヤーッ！！」 is
  `"Double Burning Fire!!"`. A stretched vowel is stretched by a few letters, and the name stays readable:
  `"Getterrr Shiiine!!"`.
- A word that has a meaning is translated, a name is not: Matchless Sword, Infinity Punch, Super Heavy Sword.
- （連射）, （乱射）, （散弾） are `(Rapid Fire)`, `(Random Fire)`, `(Scattershot)`.
- くっ is `Ngh!`, ちっ `Tch!`, うっ `Ugh...!`, くそっ `Damn it!`.

### Honorifics and forms of address

- さん, 君, ちゃん are dropped, and nobody says `-san`, `-kun` or `senpai`. What they say is said by the line: a first name
  where the speaker is close, a family name, a rank or `Miss` where they are not.
- 様 is `Lord` or `Lady` with a ruler or a master (Lord Guin, Lady Dianna, Lord Toma; Scirocco's women say Lord
  Paptimus), `Master` for a young lord of a house (Master Toga), `Miss` for a young lady.
- A reply to an order suits who gave it: `sir`, `ma'am`, `miss` or nothing.
- 兄さん, 姉さん between brothers and sisters are the first name, or `Brother` for the Frosts and the Boones, who mean it.

### Ranks

The game puts the navy ranks of the Gundam shows and the armies of the others in one war. All are written as
one army's, as the reference has them for this game, since one man is given orders by the next:

| Japanese | English | note |
| --- | --- | --- |
| 准将 | Brigadier General | Edel. In address: General. |
| 大佐 | Colonel | Ranks are the army's throughout: see the notes. |
| 中佐 | Lt. Colonel |  |
| 少佐 | Major |  |
| 大尉 | Captain | Quattro, Denzel. The navy reading of the same rank is Lieutenant. |
| 中尉 | 1st Lieutenant |  |
| 少尉 | 2nd Lieutenant |  |
| 曹長 | Sergeant Major |  |
| 艦長 | Captain | Of a ship. |
| 隊長 | Captain | Of a squad: Captain in address, Leader in a label. |
| 司令 | Commander |  |
| 長官 | Director | Tsukikage of Blue Fixer; Commander is kept for 司令. |
| 議長 | Chairman | Dullindal. |
| 代表 | Representative | Cagalli. |
| 総統 | Supreme Leader | Gattler of the Aldebaran, Zaider of the Space Revolutionary Army. The dub of the Baldios film says General Gattler. |
| 総裁 | President |  |
| 総帥 | Commander-in-Chief |  |

`Captain` is thus three things (大尉, 艦長, 隊長). When two meet in a scene, 艦長 keeps it, and the officer is
called by name.

## The two heroes

The story is told twice, and `{HERO}` is the speaker's name for both. Most scene files belong to one of them, but
the shared ones hold lines of both, mixed, for the game to choose from. The names do not tell whose line it is; the
Japanese does: 俺, ねえ and だぜ are Rand, 私, です and ます are Setsuko. Look before writing, for their voices have
nothing in common.

- **Rand Travis** (ランド): 27, big, loud, warm, 俺 and お前. A working man's English: short words,
  `ain't` now and then, swears mildly. He calls himself **The Heat** and hates his old name, **The Crusher**. His
  trade is Repairman, never mechanic; his firm is Beater Service; his shout is 大解体, `Big Teardown`. Asakim
  calls him The Heat or The Wounded Lion. He calls Mel's father 親方, `Chief`.
- **Setsuko Ohara** (セツコ): 19, a second lieutenant, 私, です and ます to nearly everyone. Polite, exact, unsure of herself;
  whole sentences, few contractions when she reports, more when she is hurt. She never whines. Call sign
  `Star 3` (スター３). Asakim calls her The Sorrowful Maiden.
- **Mel Beater** calls Rand ダーリン, always `Darling`, and herself his `honey`. She is 16 and keeps the firm's books: quick, cheeky.
- **Denzel Hammer** (Star 1, the Chief) and **Toby Watson** (Star 2) are Setsuko's team, Glory Star. Toby
  says {HERO}ちゃん and 少年: `kid`, `sweetheart`.

## How they speak

Rough stays rough: nothing is softened and nothing is censored. てめえ, 野郎, クソ, 馬鹿 and threats keep their
force (`you bastard`, `shit`, `damn`); cruelty from the villains stays cruel. What a line does not say is not
made worse either.

| who | voice |
| --- | --- |
| Koji (甲児) | 俺; hot-headed teenager, first to charge. Slang, short lines, no malice. |
| Tetsuya (鉄也) | 俺; a professional and proud of it. Cool, dry, blunt; cracks only under pressure. |
| Duke (デューク) | 僕; a prince in exile. Gentle and formal, hard as steel to the Vega. |
| Ryoma (竜馬) | 俺; the upright captain. Clean, earnest orders. |
| Hayato (隼人) | 俺, ねえ, だぜ; the sardonic one. Clipped, ironic. |
| Benkei (弁慶) | 俺; easy-going bruiser who loves baseball and hates fighting. |
| Toshiya (闘志也) | 俺, ぜ, ねえ; a brawler with a big heart. Loud and friendly. |
| Julie (ジュリィ) | 俺 but polite; the educated wit of the Sigma team. |
| Kiraken (キラケン) | ワシ, じゃ; a country bear. Hearty, rustic, old-fashioned. |
| Teral (テラル) | 私, 我ら; a noble commander. Measured, solemn. |
| Kei (桂) | 俺; a flirt who never stops talking. Light, playful, modern. |
| Olson (オルソン) | 俺; the same age once, now older. Dry, tired, military. |
| Marin (マリン) | 俺; bitter exile, serious, quick to anger over his home. |
| Raita (雷太) | 俺, てめえ; hot-tempered fighter, first to insult Marin and first to back him. |
| Aphrodia (アフロディア) | 私; ice-cold officer; です and ます only to her superiors. |
| Kappei (勝平) | 俺, ねえ, ぜ, かよ; a cocky kid of twelve. Never sounds adult. |
| Uchuta (宇宙太) | 俺, だぜ; the cynic of the three, older than his years. |
| Heizaemon (兵左衛門) | 我々, ワシ; the old head of the family. Grave and courteous. |
| Banjo (万丈) | 僕, 君; a dashing showman. Elegant, amused, deadly to the Meganoids. |
| Jiron (ジロン) | 俺, だろ; plain-spoken and stubborn, never gives up; easily mocked. |
| Elchi (エルチ) | あたし, わよ; bossy captain with taste. Quick temper. |
| Kamille (カミーユ) | 俺, 僕 when shaken; sharp, touchy, says what he thinks to superiors. |
| Quattro (クワトロ) | 私; calm, elegant, evasive. Never says who he is. |
| Bright (ブライト) | 私, 我々; the captain. Dry orders, tired patience. |
| Amuro (アムロ) | 俺, 君; the veteran. Quiet, kind, plain. |
| Scirocco (シロッコ) | 私; silky, superior, polite as an insult. |
| Haman (ハマーン) | 私, 貴様; imperious. Cold formal sentences. |
| Loran (ロラン) | 僕, です, ます; gentle and polite to everyone, even in battle. |
| Dianna (ディアナ) | 私; a queen. Serene, formal, never contracted. |
| Ghingnham (ギンガナム) | 我, 小生; theatrical warrior, roars and quotes, enjoys himself. |
| Harry (ハリー) | 私; polished guardsman with odd turns of phrase, wholly loyal. |
| Sochie (ソシエ) | あたし; spoiled, brave, says it straight. |
| Garrod (ガロード) | 俺, ぜ; a street kid. Fast, cheerful slang. |
| Tiffa (ティファ) | 私; few words, simple and exact, in a low voice. |
| Jamil (ジャミル) | 私, 我々; stern captain with a past. Economical. |
| Shagia (シャギア) | 我々; the elder Frost. Cold courtesy, always `we`. |
| Shinn (シン) | 俺; angry young soldier. Bites, then regrets; です to officers through his teeth. |
| Athrun (アスラン) | 俺; serious and torn. Correct, a little stiff. |
| Kira (キラ) | 僕, 君; soft-spoken and sad; firm without raising his voice. |
| Cagalli (カガリ) | 私, だぞ; a blunt princess. Talks like a soldier. |
| Dullindal (デュランダル) | 私, 君; velvet reason. Long balanced sentences, never a raised voice. |
| Lunamaria (ルナマリア) | あたし; lively, teasing, a good soldier. |
| Gainer (ゲイナー) | 僕, です; a shy gamer; shouts what he should not when he is in the cockpit. |
| Gain (ゲイン) | 俺; a worldly gun for hire. Relaxed, courteous to women, dry. |
| Asuham (アスハム) | 私, 貴様; stiff aristocrat with an obsession. Pompous. |
| Kashmir (カシマル) | 私, わよ; prissy, sing-song, cruel to staff. Camp in speech, not a joke about him. |
| Roger (ロジャー) | 私, 君; the Negotiator. Suave, wordy, precise; a gentleman's rules. |
| Dorothy (ドロシー) | 私; flat, literal statements. `You're a louse, Roger Smith.` |
| Angel (エンジェル) | 私; cool and mocking, hides everything. |
| Beck (ベック) | 俺様; a loud crook with vanity. Gangster slang. |
| Toga (斗牙) | 僕; innocent and eerily calm; does not know what others feel. |
| Eiji (エイジ) | 俺, てめえ; foul-mouthed, warm, always the first to object. |
| Sandman (サンドマン) | 私; grand and mysterious, every line a proclamation. |
| Luna (琉菜) | あたし; bright, jealous, honest. |
| Apollo (アポロ) | 俺, てめえ; half wild. Crude, hungry, no manners at all. |
| Silvia (シルヴィア) | あたし; a princess with a temper; sweet only to her brother. |
| Sirius (シリウス) | 私; vain aristocrat, speaks of beauty. |
| Fudo (不動) | 私, お前; riddles in a commanding voice. Leave them as riddles. |
| Toma (頭翅) | 私; archaic, languid, in love with a man twelve thousand years dead. Old words, no contractions. |
| Renton (レントン) | 俺, です; fourteen, breathless, embarrassed. Rambles in thought. |
| Eureka (エウレカ) | 私, だよ; simple, quiet, a little off. Short sentences. |
| Holland (ホランド) | 俺, ねえ; cool on the outside, a bully when afraid. Swears. |
| Talho (タルホ) | あたし; sharp-tongued, worldly, later kinder. |
| Anemone (アネモネ) | あたし; manic: sweet, then vicious, in one line. |
| Dewey (デューイ) | 私, 我々; cultivated fanatic. Calm, quoting, cold. |
| Dominic (ドミニク) | 僕, 私 on duty; a decent officer who worries. |
| Asakim (アサキム) | 僕, 君; soft and courteous while he kills. Always `you` as to a friend. |
| Edel (エーデル) | 私; gracious です, ます as the general; 私, お前 and screaming when crossed. |
| Schlan (シュラン) | 私, 僕; the cultured one of Chimera. Smooth, faintly mocking. |
| Lowen (レーベン) | 自分, 俺; a correct young officer; raving when it is about Edel or women. |
| Ziene (ツィーネ) | 私, だよ; hard and sultry; gives herself wholly to Asakim. |
| Jie (ジエー) | ワシ, のねん, にゃ; a dirty old clown of a scientist. Silly endings (`...yessiree`, `meow`), pop references. |
| The Edel (ジ・エーデル) | ボク, 君; the clown unmasked. Gleeful, childish, monstrous in his good humor. |

More, settled as the stages were written:

- Speak without contractions: Roger, Quinstein, Teral, Dianna and Kihel, Harry, Scirocco, Haman, Edel, Sandman,
  Lacus, Guin, Sirius, Shagia, Dewey, Asakim; Rey mostly; Schlan until he drops the mask; Lowen as long as he reports.
- Rough, dropping letters: Rand, Apollo, Toshiya, Holland, Boss, Katokk, Sweatson, Corin, Yassaba. Kiraken and Heizaemon
  rustic (`ye`, `'em`).
- Stellar is childlike and speaks of herself by name. Jie Bel puts `meow`, `yessiree` and `Uhyo hyo!` into what he says.
  Butcher laughs `Hoooh ho ho ho!`.
- Renton says `Miss {HERO}` to Setsuko and `{HERO}` to Rand; so does Lowen. Mel calls Rand `Darling`, her father `Papa`.

## Names easily got wrong

The third column has other spellings: some are in older releases or on wikis, some are only what the sound suggests.

| Japanese | English | not | status |
| --- | --- | --- | --- |
| ハイザック | Hi-Zack | Hizack | reference |
| ヨウラン・ケント | Yolant Kent | Youlan | official |
| カミーユ・ビダン | Kamille Bidan | Camille | official |
| ギルバート・デュランダル | Gilbert Dullindal | Durandal | official |
| イザーク・ジュール | Yzak Jule | Joule | official |
| ネオ・ロアノーク | Neo Lorrnoke | Roanoke | official |
| ステラ・ルーシェ | Stellar Loussier | Stella Loussier | official |
| アンドリュー・バルトフェルド | Andrew Waltfeld | Waldfeld | official |
| デューク・フリード | Duke Fleed | Duke Fried | reference |
| サラ・ザビアロフ | Sarah Zabiarov | Sara | official |
| レコア・ロンド | Reccoa Londe | Reccoa Rondo | official |
| ランド・トラビス | Rand Travis | Land | reference |
| メール・ビーター | Mel Beater | Mail | reference |
| ツィーネ・エスピオ | Ziene Espio | Xine | reference |
| アサキム・ドーウィン | Asakim Dowen | Dowin | reference |
| レーベン・ゲネラール | Lowen General | Leben | reference |
| バルゴラ・グローリー | Virgola Glory | Valgora | reference |
| シュロウガ | Shurouga | Shulawga | reference |
| カイメラ | Chimera | Kaimera | reference |
| ガンレオン | Gunleon | Ganleon | reference |
| オルソン・Ｄ・ヴェルヌ | Olson D. Verne | Orson | reference |
| シュバルツバルト | Schwarzwald | Schwaltz Walt | reference |
| ホランド | Holland | Novak | reference |
| パラス・アテネ | Pallas Athene | Palace Athene | official |
| ゲンガナム | Genganam | Ghingnham (the family) | official |

Two persons share a spelling in the Japanese and not here: サラ is Sara Kodama (King Gainer) or Sarah Zabiarov (Zeta
Gundam) or Sara Tyrell (Gundam X); レイ is Rey Za Burrel (SEED Destiny) or Ray Beams (Eureka Seven).

強化人間 is `Cyber-Newtype` for Zeta Gundam's people and in general talk, and `enhanced human` for the Earth Alliance's soldiers
in SEED Destiny. 前大戦 is `the last war`. 新地球連邦 is the New Earth Federation, 新連邦 the New Federation.

## Terms of this story

| Japanese | English | status | note |
| --- | --- | --- | --- |
| ＺＥＵＴＨ | ZEUTH | official |  |
| 新地球連邦 | New Earth Federation | reference |  |
| カイメラ | Chimera | reference |  |
| グローリー・スター | Glory Star | reference |  |
| ビーター・サービス | Beater Service | reference |  |
| 多元世界 | Multiverse | ours | The mixed world of the game. Not Multi-Dimensional World. |
| 多元世紀 | Multiverse Century | ours |  |
| ブレイク・ザ・ワールド | Break the World | reference |  |
| セカンド・ブレイク | Second Break | ours | The second breaking of the world. |
| 時空震動弾 | Space/Time Oscillation Bomb | reference |  |
| 時空破壊 | Dimension Crash | reference | As in the stage title. |
| 時空崩壊 | Space-Time Collapse | ours |  |
| 時空修復 | Space-Time Repair | ours |  |
| 時空制御 | Space-Time Control | ours |  |
| 特異点 | Singularity | reference | Two licensed releases of Orguss used other words (Differentiated Idioblast; Idiosyncratic Point): Wikipedia quotes both and gives Singularity as the proper one. |
| 大特異点 | Great Singularity | ours |  |
| 次元力 | Dimensional Power | ours |  |
| 源理の力 | Power of the Origin | ours | The Edels' word for what others call the Dimensional Power (次元力). A later game calls it Origin Law. |
| 次元境界線 | Dimensional Boundary | ours |  |
| 相克界 | Conflict Zone | ours | The torn layer above the mixed world, which cuts the ground off from space; also a name for the mixed world itself. |
| スフィア | Sphere | reference |  |
| 傷だらけの獅子 | The Wounded Lion | reference |  |
| 悲しみの乙女 | The Sorrowful Maiden | reference |  |
| 太極 | Great Ultimate | ours | The power behind the Spheres (taikyoku, the taiji of Chinese thought). Nothing in English was found for this game; later games of the series speak of an Origin Law, which is another word. |
| ガナリー・カーバー | Gunnery Carver | reference |  |
| 黒歴史 | Black History | reference | The official site prints Dark History; Black History is the older form, the game's own Latin title of the piece of music, and the reference's. |
| 堕天翅 | Shadow Angel | reference |  |
| 翅無し | Wingless | reference | What the Shadow Angels call people; one or many. |
| 賢人会議 | Sage Council | reference | The reference also prints Council of the Wise. |
| 塔州連邦 | United Federation of Predgio Towers | reference | In speech: the United Federation, the Federation. |
| クダンの限界 | Limit of Questions | reference |  |
| 司令クラスター | Command Cluster | reference |  |
| 百鬼帝国 | Hyakki Empire | reference |  |
| ベガ星連合軍 | Vega Star Alliance | ours | Also スカルムーン連合, Skullmoon Alliance. |
| スカルムーン連合 | Skullmoon Alliance | ours |  |
| アプリリウス同盟 | Aprilius Alliance | ours |  |
| シベ鉄 | Siberian Railway | reference | The short form of シベリア鉄道; "the Railway" in speech. |
| エクソダス | Exodus | reference |  |
| メモリー | Memories | official | The lost past of Paradigm City: always with a capital there. |
| トリニティエネルギー | Trinity Energy | reference |  |
| ムーンレィス | Moonrace | official |  |

## The series

| Japanese | English | short | status |
| --- | --- | --- | --- |
| マジンガーＺ | Mazinger Z |  | official |
| グレートマジンガー | Great Mazinger |  | official |
| ＵＦＯロボ グレンダイザー | UFO Robo Grendizer |  | reference |
| ゲッターロボＧ | Getter Robo G |  | reference |
| 宇宙大帝ゴッドシグマ | Space Emperor God Sigma | God Sigma | reference |
| 超時空世紀オーガス | Super Dimension Century Orguss | Orguss | reference |
| 宇宙戦士バルディオス | Space Warrior Baldios | Baldios | reference |
| 無敵超人ザンボット３ | Invincible Super Man Zambot 3 | Zambot 3 | official |
| 無敵鋼人ダイターン３ | Invincible Steel Man Daitarn 3 | Daitarn 3 | official |
| 戦闘メカ ザブングル | Combat Mecha Xabungle | Xabungle | reference |
| 機動戦士 Ｚガンダム | Mobile Suit Zeta Gundam | Zeta Gundam | official |
| ∀ガンダム | Turn A Gundam |  | official |
| 機動新世紀 ガンダムＸ | After War Gundam X |  | reference |
| 機動戦士 ガンダムＳＥＥＤ ＤＥＳＴＩＮＹ | Mobile Suit Gundam SEED Destiny | Gundam SEED Destiny | official |
| ＯＶＥＲＭＡＮキングゲイナー | Overman King Gainer | King Gainer | reference |
| ＴＨＥ ビッグオー | The Big O |  | official |
| ＴＨＥ ビッグオー Ｓｅｃｏｎｄ Ｓｅａｓｏｎ | The Big O Second Season | The Big O II | reference |
| 超重神グラヴィオン | Super Heavyweight God Gravion | Gravion | reference |
| 超重神グラヴィオン ツヴァイ | Super Heavyweight God Gravion Zwei | Gravion Zwei | ours |
| 創聖のアクエリオン | Genesis of Aquarion | Aquarion | reference |
| 交響詩篇 エウレカセブン | Eureka Seven |  | official |
| オリジナル | Original |  | reference |
| バンプレストオリジナル | Banpresto Original |  | reference |
| 機動戦士ガンダム 逆襲のシャア | Mobile Suit Gundam: Char's Counterattack | Char's Counterattack | official |

## Menus

The words of the English games are used where the thing is the same: spirit commands, stats, skills, parts.
The commands follow Super Robot Wars 30 and its neighbours and not the older fan names.

| Japanese | English | status |
| --- | --- | --- |
| 精神コマンド | Spirit Command | official |
| 気力 | Morale | official |
| 資金 | Credits | official |
| 撃墜数 | Kills | official |
| ＳＲポイント | SR Point | reference |
| 小隊 | Squad | ours |
| 小隊攻撃 | Squad Attack | ours |
| トライチャージ | Tri-Charge | ours |
| トライ・フォーメーション | Tri Formation | ours |
| センター・フォーメーション | Center Formation | ours |
| ワイド・フォーメーション | Wide Formation | ours |
| マップ兵器 | MAP Weapon | ours |
| 強化パーツ | Power Parts | official |
| 装甲 | Armor | official |
| 運動性 | Mobility | official |
| 照準値 | Sight | official |
| 射程 | Range | official |
| 格闘 | CQB | official |
| 射撃 | RNG | official |
| 技量 | SKL | official |
| 防御 | DEF | official |
| 回避 | EVD | official |
| 命中 | ACC | official |
| 味方フェイズ | Player Phase | official |
| 敵フェイズ | Enemy Phase | official |
| インターミッション | Intermission | reference |
| バザー | Bazaar | reference |

### Spirit commands

感応 Attune, 集中 Focus, 必中 Bullseye, 直感 Intuition, ひらめき Flash, 不屈 Persist, 鉄壁 Wall, 根性 Vigor, ド根性 Guts, 幸運 Fortune, 努力 Gain, てかげん Mercy, 狙撃 Snipe, 直撃 Pierce (reference), 加速 Accel, 迅速 Dash (reference), 熱血 Valor, 魂 Soul, 覚醒 Zeal, 愛 Love, 勇気 Bravery, 気合 Spirit, 気迫 Drive, 激励 Rouse, 偵察 Scan, 分析 Analyze, 脱力 Daunt, かく乱 Disrupt, 信頼 Trust, 友情 Faith, 絆 Bonds, 祝福 Bless, 応援 Cheer, 補給 Resupply, 希望 Wish, ？？？？ ???? (ours).

## Names

As the lists have them; `*` marks a name worded or spelled for this pack, with no source for its English.

### Characters

**Mazinger Z**
兜甲児 Koji Kabuto; 弓さやか Sayaka Yumi; 兜シロー Shiro Kabuto; 弓弦之助 Gennosuke Yumi; のっそり博士 Dr. Nossori; せわし博士 Dr. Sewashi.

**Great Mazinger**
剣鉄也 Tetsuya Tsurugi; 炎ジュン Jun Hono; ボス Boss; ヌケ Nuke; ムチャ Mucha.

**UFO Robo Grendizer**
宇門大介 Daisuke Umon; デュークフリード Duke Fleed; 牧葉ひかる Hikaru Makiba; マリア・グレース・フリード Maria Grace Fleed; 宇門源蔵 Genzo Umon; 牧葉団兵衛
Danbei Makiba; 牧葉吾郎 Goro Makiba; 恐星大王ベガ Great King Vega; ガンダル司令 Commander Gandal*; ルビーナ Rubina.

**Getter Robo G**
流竜馬 Ryoma Nagare; 神隼人 Hayato Jin; 車弁慶 Benkei Kuruma; 早乙女ミチル Michiru Saotome; 早乙女博士 Dr. Saotome; 早乙女元気 Genki Saotome;
ブライ大帝 Emperor Burai; ヒドラー元帥 Marshal Hidler; グラー博士 Dr. Gura; 鉄甲鬼 Tekkoki; 独眼鬼 Dokuganki; 牛剣鬼 Gyukenki.

**God Sigma**
壇闘志也 Toshiya Dan; ジュリィ野口 Julie Noguchi; 吉良謙作 Kensaku Kira*; 春日理恵 Rie Kasuga; ミナコ・マルチーノ Minako Martino; マルチーノ Martino;
風見博士 Dr. Kazami; テラル Teral; リラ Lira*; ジーラ Jeela; リーツ Leats; ガガーン Gagan; ダルトン Dalton; メサ Mesa; ジェーン野口 Jane Noguchi*;
壇太一郎 Taichiro Dan*.

**Orguss**
桂木桂 Kei Katsuragi; シャイア・トーブ Shaya Thoov; ミムジィ・ラース Mimsy Laaz; モーム Mome; マーイ Maaie; リーア Lieea; ジャビー Jabby; リーグ Leeg;
スレイ Slay; ゴーヴ Gorv; パプティ Papty; 大尉 Captain*; ティナ・ヘンダーソン Tina Henderson; アテナ・ヘンダーソン Athena Henderson; オルソン・Ｄ・ヴェルヌ Olson
D. Verne; ロベルト Roberto; ヘンリー・スタイガー Henry Staiger; マニーシャ・トーブ Maneesha Thoov; 総裁 President*; ウェズリィ Wesley*.

**Baldios**
マリン・レイガン Marin Reigan; ジャック・オリバー Jack Oliver; 北斗雷太 Raita Hokuto; ジェミー星野 Jamie Hoshino; 月影剛士 Takeshi Tsukikage;
エラ・クインシュタイン Ella Quinstein; デビット・ウェイン David Wayne*; ローザ・アフロディア Rosa Aphrodia; ゼオ・ガットラー Zeo Gattler; ネグロス Negros;
キャリン・フリック Callin Flick*; トリノミアス三世 Trinomias III.

**Zambot 3**
神勝平 Kappei Jin; 神江宇宙太 Uchuta Kamie; 神北恵子 Keiko Kamikita; 神北兵左衛門 Heizaemon Kamikita; 神源五郎 Gengoro Jin; 神一太郎 Ichitaro
Jin; 神梅江 Umee Jin; 神花江 Hanae Jin*; 千代錦 Chiyonishiki; 香月真吾 Shingo Kozuki; 浜本 Hamamoto*; アキ Aki; ミチ Michi; キラー・ザ・ブッチャー
Killer the Butcher; バレター Baretta; ギッザー Gizzar; コンピュータードール第８号 Computer Doll No. 8*.

**Daitarn 3**
破嵐万丈 Banjo Haran; ギャリソン時田 Garrison Tokida; 三条レイカ Reika Sanjo; 戸田突太 Totta Toda; ビューティフル・タチバナ Beautiful Tachibana.

**Xabungle**
ジロン・アモス Jiron Amos; エルチ・カーゴ Elchi Cargo; コトセット・メムマ Kotsett Memuma; ファットマン・ビッグ Fatman Big; ラグ・ウラロ Rag Uralo; ブルメ Blume;
ダイク Daiku; チル Chill; ビリン・ナダ Birin Nada; マリア・マリア Maria Maria; メディック・ヘルト Medic Held; ティンプ・シャローン Timp Sharon; キッド・ホーラ Kid
Horla; ゲラバ・ゲラバ Geraba Geraba; グレタ・カラス Greta Karas; アーサー・ランク Arthur Rank.

**Zeta Gundam**
カミーユ・ビダン Kamille Bidan; クワトロ・バジーナ Quattro Bajeena; アムロ・レイ Amuro Ray; ブライト・ノア Bright Noa; トーレス Torres; サエグサ Saegusa;
エマ・シーン Emma Sheen; レコア・ロンド Reccoa Londe; アポリー・ベイ Apolly Bay; ファ・ユイリィ Fa Yuiry; カツ・コバヤシ Katz Kobayashi; ジェリド・メサ Jerid
Messa; カクリコン・カクーラー Kacricon Cacooler; ライラ・ミラ・ライラ Lila Milla Rira; ブラン・ブルターク Buran Blutarch; ベン・ウッダー Ben Wooder;
ロザミア・バタム Rosamia Badam; フォウ・ムラサメ Four Murasame; マウアー・ファラオ Mouar Pharaoh; ヤザン・ゲーブル Yazan Gable; ダンケル・クーパー Dunkel
Cooper; ラムサス・ハサ Ramsus Hasa; サラ・ザビアロフ Sarah Zabiarov; パプテマス・シロッコ Paptimus Scirocco; バスク・オム Bask Om; ジャマイカン・ダニンガン
Jamaican Daningan; ジャミトフ・ハイマン Jamitov Hymem; ガディ・キンゼー Gady Kinsey; ウォン・リー Wong Lee; ブレックス・フォーラ Blex Forer; ヘンケン・ベッケナー
Henken Bekkener; アストナージ・メドッソ Astonaige Medosso; ハヤト・コバヤシ Hayato Kobayashi; カイ・シデン Kai Shiden; ベルトーチカ・イルマ Beltorchika
Irma; ハマーン・カーン Haman Karn; ミネバ・ラオ・ザビ Mineva Lao Zabi.

**Turn A Gundam**
ロラン・セアック Loran Cehack; ローラ・ローラ Laura Rolla; キエル・ハイム Kihel Heim; ディアナ・ソレル Dianna Soriel; ミラン・レックス Miran Rex; ソシエ・ハイム
Sochie Heim; メシェー・クン Miashei Kune; コレン・ナンダー Corin Nander; ジョゼフ・ヨット Joseph Yaht; シド・ムンザ Sid Munzer; グエン・サード・ラインフォード
Guin Sard Rhineford; ミハエル・ゲルン Michael Gern; ギャバン・グーニー Gavane Goonny; リリ・ボルジャーノ Lily Borjarno; ホレス・ニーベン Horace Niven;
ハリー・オード Harry Ord; ミーム・ミドガルド Meme Midgard; テテス・ハレ Teteth Halleh; フィル・アッカマン Phil Ackman; ポゥ・エイジ Poe Aijee; ギム・ギンガナム Gym
Ghingnham; スエッソン・ステロ Sweatson Stero; メリーベル・ガジット Merrybell Gadget; アグリッパ・メンテナー Agrippa Maintainer; キース・レジェ Keith
Laijie; フラン・ドール Fran Doll.

**After War Gundam X**
ガロード・ラン Garrod Ran; ティファ・アディール Tiffa Adill; ジャミル・ニート Jamil Neate; サラ・タイレル Sara Tyrell; トニヤ・マーム Toniya Malme; シンゴ・モリ
Shingo Mori; ウィッツ・スー Witz Sou; ロアビィ・ロイ Roybea Loy; エニル・エル Ennil El; キッド・サルサミル Kid Salsamille; テクス・ファーゼンバーグ Techs
Farzenberg; パーラ・シス Pala Sys; シャギア・フロスト Shagia Frost; オルバ・フロスト Olba Frost; ランスロー・ダーウェル Lancerow Dawell; カトック・アルザミール
Katokk Alzamille; ザイデル・ラッソ Seidel Rasso; フィクス・ブラッドマン Fixx Bloodman; カリス・ノーティラス Carris Nautilus; ルチル・リリアント Lucille
Liliant; アイムザット・カートラル Aimzat Kartral; アベル・バウアー Abel Bauer.

**Gundam SEED Destiny**
シン・アスカ Shinn Asuka; レイ・ザ・バレル Rey Za Burrel; ルナマリア・ホーク Lunamaria Hawke; タリア・グラディス Talia Gladys; アーサー・トライン Arthur Trine;
メイリン・ホーク Meyrin Hawke; ヨウラン・ケント Yolant Kent; ヴィーノ・デュプレ Vino Dupre; アレックス・ディノ Alex Dino; アスラン・ザラ Athrun Zala; キラ・ヤマト
Kira Yamato; カガリ・ユラ・アスハ Cagalli Yula Athha; マリュー・ラミアス Murrue Ramius; アーノルド・ノイマン Arnold Neumann; ダリダ・ローラハ・チャンドラⅡ世
Dalida Lolaha Chandra II; ミリアリア・ハウ Miriallia Haw; ラクス・クライン Lacus Clyne; アンドリュー・バルトフェルド Andrew Waltfeld; マーチン・ダコスタ
Martin DaCosta; コジロー・マードック Kojiro Murdoch; ユウナ・ロマ・セイラン Yuna Roma Seiran; ウナト・エマ・セイラン Unato Ema Seiran; トダカ Todaka;
レドニル・キサカ Ledonir Kisaka; ギルバート・デュランダル Gilbert Dullindal; イザーク・ジュール Yzak Jule; ディアッカ・エルスマン Dearka Elthman; ハイネ・ヴェステンフルス
Heine Westenfluss; ミーア・キャンベル Meer Campbell; ロード・ジブリール Lord Djibril; ネオ・ロアノーク Neo Lorrnoke; ムウ・ラ・フラガ Mu La Flaga;
スティング・オークレー Sting Oakley; アウル・ニーダ Auel Neider; ステラ・ルーシェ Stellar Loussier; イアン・リー Ian Lee; マユ・アスカ Mayu Asuka; サトー Sato;
ババ Baba; ジョセフ・コープランド Joseph Copeland.

**King Gainer**
ゲイナー・サンガ Gainer Sanga; ゲイン・ビジョウ Gain Bijou; サラ・コダマ Sara Kodama; ベロー・コリッシュ Bello Korissha; ヒューズ・ガウリ Hughes Gauli;
アデット・キスラー Adette Kistler; アナ・メダイユ Ana Medaiyu; リンクス Linxes*; ママドゥ・アザフ Mamado Azaf; リュボフ・スメッタナ Lioubov Smettana;
ガッハ・ウィンゲル Gach Wigel; ペルハァ・ペイ Pelhar Pey; シトラン・ビィ Citran Vie; マンマン・ドウットン Manman Douton; ミイヤ・ラウジン Meeya Laujin;
ルブル・ウォン・ダラ Louvre Won Dara; メダイユ公 Duke Medaiyu; コナ・マダヤ Cona Madaya; ヤッサバ・ジン Yassaba Jin; ケジナン・ダッド Kejinan Datto;
エンゲ・ガム Enge Gam; ジャボリ・マリエーラ Jaboli Mariela; カシマル・バーレ Kashmir Valle; アスハム・ブーン Asuham Boone; ザッキ・ブロンコ Zakki Bronco;
カリン・ブーン Karin Boone; キッズ・ムント Kizz Munt; マルチナ・レーン Martina Lane; シンシア・レーン Cynthia Lane; エイファ Eifa*.

**The Big O**
ロジャー・スミス Roger Smith; Ｒ．ドロシー・ウェインライト R. Dorothy Wayneright; ノーマン・バーグ Norman Burg; ダン・ダストン Dan Dastun; エンジェル Angel;
ジェイソン・ベック Jason Beck; Ｔボーン T-Bone; ダヴ Dove; シュバルツバルト Schwarzwald; アレックス・ローズウォーター Alex Rosewater; ゴードン・ローズウォーター Gordon
Rosewater; Ｒ・Ｄ R.D.; ビッグ・イヤー Big Ear.

**The Big O II**
アラン・ゲイブリエル Alan Gabriel; ヴェラ・ロンシュタット Vera Ronstadt.

**Gravion**
天空侍斗牙 Toga Tenkuji; 紅エイジ Eiji Shigure; 城琉菜 Luna Gusuku; ミヅキ・立花 Mizuki Tachibana; エィナ Eina; リィル Leele; クライン・サンドマン Klein
Sandman; レイヴン Raven; テセラ Tesera; チュイル Tuile; マリニア Marinia; ブリギッタ Brigitta; アーニャ Anya; セシル Cecile; クッキー Cookie; トリア
Thoria; アレックス・スミス Alex Smith; ウィリアム・ウォーレス・フィッツジェラルド William Wallace Fitzgerald*; ロロット Lolotte.

**Gravion Zwei**
ジーク・エリクマイヤー Zieg Erickmaier*; 紅アヤカ Ayaka Shigure; フェイ・シンルー Faye Xin Lu; ハンス Hans*; イワン Ivan*; ジョゼ Jose*; ヒューギ・ゼラバイア
Hugi Zeravire; ルフィーラ Lufira.

**Aquarion**
アポロ Apollo; シルヴィア・ド・アリシア Silvia de Alisia; シリウス・ド・アリシア Sirius de Alisia; 紅麗花 Reika Kou; ピエール・ヴィエラ Pierre Vieira;
ジュン・リー Jun Lee; つぐみ・ローゼンマイヤー Tsugumi Rosenmeier; リーナ・ルーン Rena Rune; グレン・アンダーソン Glen Anderson; クロエ・クーリック Chloe Klick;
クルト・クーリック Kurt Klick; 不動ＧＥＮ Gen Fudo; ジャン・ジェローム・ジョルジュ Jean-Jerome Jorge; ソフィア・ブラン Sophia Belin; バロン Baron; 頭翅＜トーマ＞
Toma; 音翅＜オトハ＞ Otoha; 夜翅＜ヨハネス＞ Johannes; 両翅＜モロハ＞ Moroha; 練翅＜レンシ＞ Renshi; 剛翅＜ゴウシ＞ Goshi; 双翅＜フタバ＞ Futaba; 智翅＜シルハ＞
Shiruha; 詩翅＜シリウス＞ Sirius; アポロニアス Apollonius; セリアン Celiane.

**Eureka Seven**
レントン・サーストン Renton Thurston; エウレカ Eureka; ホランド Holland; マシュー Matthieu; ヒルダ Hilda; ストナー Stoner; タルホ・ユーキ Talho Yuki; ハップ
Hap; ケンゴウ Ken-Goh; ムーンドギー Moondoggie; ギジェット Gidget; ジョブス Jobs; ウォズ Woz; ミーシャ Mischa; ゴンジイ Gonzy; メーテル Maeter; リンク
Linck; モーリス Maurice; アクセル・サーストン Axel Thurston; アドロック・サーストン Adrock Thurston; ダイアン・サーストン Diane Thurston; ユルゲンス Jurgens;
ドミニク・ソレル Dominic Sorel; デューイ・ノヴァク Dewey Novac; アネモネ Anemone; チャールズ・ビームス Charles Beams; レイ・ビームス Ray Beams; グレッグ・ベア・イーガン
Greg Bear Egan; モリタ Morita; ティプトリー Tiptory; ノルブ Norb; サクヤ Sakuya; ソニア・ワカバヤシ Sonia Wakabayashi; ガリバー Gulliver; アゲハ隊
Ageha Squad; コーダ Coda; クゼミ Kuzemi; ブラヤ Braya.

**This game**
セツコ・オハラ Setsuko Ohara; デンゼル・ハマー Denzel Hammer; トビー・ワトソン Toby Watson; ランド・トラビス Rand Travis; メール・ビーター Mel Beater;
シエロ・ビーター Cielo Beater; エーデル・ベルナル Edel Bernal; ジ・エーデル・ベルナル The Edel Bernal; ジエー・ベイベル Jie Babel; レーベン・ゲネラール Lowen
General; シュラン・オペル Schlan Opel; ツィーネ・エスピオ Ziene Espio; アサキム・ドーウィン Asakim Dowen.

### Ships

科学要塞島 Science Fortress Island; ビッグオクト Big Octo; 戦闘空母 Battle Carrier*; エルダー戦艦 Eldar Battleship; バンドック Bandock; キング・ビアル
King Beal; グローマ Glomar; チラム攻撃空母 Chiram Battle Carrier; エマーン艦 Emaan Ship; アイアン・ギアー（ＬＳ） Iron Gear (LS); アイアン・ギアー（ＷＭ）
Iron Gear (WM); ギア・ギア（ＬＳ） Gear Gear (LS); ギア・ギア（ＷＭ） Gear Gear (WM); アーガマ Argama; ラーディッシュ Radish; サラミス改 Salamis Kai;
ガルダ級 Garuda-class; アレキサンドリア Alexandria; ドゴス・ギア Dogosse Giar; エンドラ Endra; グワダン Gwadan; ソレイユ Soleil; アルマイヤー Almaiya;
フリーデン Freeden; エスペランサ Esperansa; ミネルバ Minerva; ガーティ・ルー Girty Lue; アークエンジェル Archangel; エターナル Eternal; ナスカ級 Nazca-class;
ゴンドワナ級 Gondwana-class; ドレイク級 Drake-class; アガメムノン級 Agamemnon-class; 月光号 Gekko-Go; 塔州連邦軍空中戦艦 United Federation
Battleship*; 銀河号 Ginga-Go; ビアルⅠ世 Beal I*; ビアルⅡ世 Beal II*; ビアルⅢ世 Beal III*; シャトル Shuttle*; バッハクロン Bachclon; グランフォートレス
Gran Fortress*; 白鳥号 Hakucho-Go*.

### Keywords, organisations and places of the scenes

宇宙科学研究所 Space Science Laboratory; 恐竜帝国 Dinosaur Empire; アルデバロン Aldebaran; 相克界 Conflict Zone*; イノセント Innocent; アーサー
Arthur; カシム・キング Kashim King; ティターンズ Titans; エゥーゴ AEUG; カラバ Karaba; サイド３ Side 3; コントリズム Contolism*; ジオン・ズム・ダイクン Zeon
Zum Deikun; ミリシャ Militia; ゲンガナム Genganam; フォートセバーン Fort Severn; ナチュラル Natural; コーディネイター Coordinator; ブルーコスモス Blue
Cosmos; ロゴス Logos; プラント PLANT; プラント評議会議長 PLANT Supreme Council Chairman*; ＦＡＩＴＨ FAITH; パトリック・ザラ Patrick Zala; ザフト
ZAFT; アーモリーワン Armory One; アプリリウス Aprilius; 地球連合 Earth Alliance; オーブ Orb; ウズミ Uzumi; モルゲンレーテ社 Morgenroete; オーブ防衛戦
Battle of Orb*; 第２次ヤキン・ドゥーエ攻防戦 Second Battle of Jachin Due*; ラウ・ル・クルーゼ Rau Le Creuset; ユニウス条約 Junius Treaty; エクステンデッド
Extended; ブロックワード Block Word*; エビデンス・ゼロワン Evidence 01*; エクソダス Exodus; シベリア鉄道 Siberian Railway; オーバーマンバトル Overman
Battle*; オーバーコート Overcoat; スカブコーラル Scub Coral; トラパー Trapar; サマー・オブ・ラブ Summer of Love; リフ Lifting; ウィール Wheel; ＳＯＦ SOF;
ヴォダラク Vodarac; ジョン・ヘンリ John Henry*; ＵＮ UN*; グローリー・スター Glory Star; ムーンレィス Moonrace; シベ鉄 Siberian Railway; セント・レーガン
Saint Regan; 新連邦 New Federation*; 新地球連邦 New Earth Federation; 新地球連邦軍 New Earth Federation Forces; 地球連邦 Earth
Federation; 地球連邦軍 Earth Federation Forces; 連邦軍 Federation Forces; 連合軍 Alliance Forces; 大西洋連邦 Atlantic Federation; 百鬼帝国
Hyakki Empire; ベガ星連合軍 Vega Star Alliance*; スカルムーン連合 Skullmoon Alliance*; 賢人会議 Sage Council; アプリリウス同盟 Aprilius
Alliance*; 塔州連邦 United Federation of Predgio Towers; トレゾア技研 Tresor Laboratories*; ディアナ親衛隊 Dianna's Royal Guard*;
パラダイム社 Paradigm Corporation; ユニオン Union; オーブ連合首長国 United Emirates of Orb*; クライン派 Clyne Faction; ジュール隊 Jule Team;
シベリア鉄道警備隊 Siberian Railway Guard; エルダー軍 Eldar Army*; アルデバロン軍 Aldebaran Army; 革命軍 Revolutionary Army; 宇宙革命軍 Space
Revolutionary Army; イングレッサ・ミリシャ Inglessa Militia; ルジャーナ・ミリシャ Luzianna Militia; ガイゾック Gaizok; ザビ家 Zabi Family; ギンガナム家
House of Ghingnham*; アメリア Ameria; イングレッサ Inglessa; ルジャーナ Luzianna; ビシニティ Vicinity; ボストニア Bostonia*; マウンテンサイクル Mountain
Cycle; 冬の宮殿 Winter Palace; コペルニクス Copernicus; オノゴロ Onogoro; ガルナハン Gulnahan; ローエングリンゲート Lohengrin Gate; グレートウォール Great
Wall; シウダデス・デル・シエロ Ciudades del Cielo; 約束の地 Promised Land; ランビアス Llambias; Ｓ−１星 S-1; フリード星 Planet Fleed; ビアル星 Planet
Beal; スカルムーン Skullmoon; 要塞アルゴル Fortress Algol*; アルゴル Algol*; カテズ Katez*; ルテチウム Lutetium*; ポート・タルキウス Port Tarkius*;
インダス Indus*; ムセイオン Museion*; オルファン Orphan*; ロンドン・イマ London IMA; ガリア大陸 Gallia Continent*; アメリア大陸 Amerian Continent*;
都市ユニット City Unit*; セカンド・ブレイク Second Break*; パルジファル Parsifal; 黒歴史 Black History; 堕天翅 Shadow Angel; 天翅 Angel; 創聖合体
Genesis Union*; 機械天使 Mechanical Angel; 太陽の翼 Solar Wing; 神話獣 Mythical Beast; 生命の樹 Tree of Life; 過去生 Past Life*;
強攻型アクエリオン Assault Type Aquarion; 多元世界 Multiverse*; 多元世紀 Multiverse Century*; 時空破壊 Dimension Crash; ブレイク・ザ・ワールド Break
the World; 時空振動弾 Space/Time Oscillation Bomb; 時空震動弾 Space/Time Oscillation Bomb; 時空震動 Space/Time Oscillation; 時空崩壊
Space-Time Collapse*; 時空修復 Space-Time Repair*; 時空制御 Space-Time Control*; 時空制御装置 Space-Time Control Device*; 時空制御技術
Space-Time Control Technology*; 時空転移 Space-Time Shift*; 特異点 Singularity; 大特異点 Great Singularity*; 次元力 Dimensional
Power*; 次元境界線 Dimensional Boundary*; 亜空間 Subspace; 並行世界 Parallel World*; スフィア Sphere; 傷だらけの獅子 The Wounded Lion; 悲しみの乙女
The Sorrowful Maiden; ガナリー・カーバー Gunnery Carver; バインド・スペル Bind Spell; エルゴ・エンド Ergo End*; コンパク・ドライヴ Compac Drive;
アミタドライヴ Amita Drive; コーラリアン Coralian; 司令クラスター Command Cluster; クダンの限界 Limit of Questions; リフボード Ref Board; スカブ Scub;
ゼラバイア Zeravire; グランディーヴァ Gran Diva; ジェノサイドロンシステム Genocidron System; 重力子 Graviton; オーバーマン Overman; シルエットマシン Silhouette
Machine; シルエット・マシン Silhouette Machine; シルエット・エンジン Silhouette Engine; シルエットマンモス Silhouette Mammoth; ピープル People*;
ウォーカーマシン Walker Machine; ランドシップ Landship; ブルーストーン Blue Stone*; シビリアン Civilian*; 交易ポイント Trading Point*; 大変動 Great
Cataclysm*; 光子力 Photon Power; 超合金ニューＺ Super Alloy New-Z*; 円盤獣 Saucer Beast; ベガ獣 Vega Beast; ゲッター線 Getter Rays; 百鬼ロボ
Hyakki Robot*; 百鬼一族 Hyakki Clan; トリニティエネルギー Trinity Energy; コスモザウルス Cosmosaurus; ビッグウイング Big-Wing; メカブースト Mecha Boost;
人間爆弾 Human Bomb; イオンエンジン Ion Engine*; 地球洪水作戦 Operation Earth Flood*; パルサバーン Pulsar Burn; モビルスーツ Mobile Suit; モビルアーマー
Mobile Armor; スペースノイド Spacenoid; アースノイド Earthnoid; サイコミュ Psycommu; 一年戦争 One Year War; コロニー Colony; コロニー落とし Colony
Drop; ミノフスキー粒子 Minovsky Particles; グリプス Gryps; ターンタイプ Turn Type*; Ｇビット G-Bits; ファーストニュータイプ First Newtype; フラッシュシステム
Flash System; サテライトシステム Satellite System; マイクロウェーブ Microwave; 第７次宇宙戦争 7th Space War; デスティニープラン Destiny Plan;
セカンドステージシリーズ Second Stage Series; レクイエム Requiem; ジェネシス GENESIS; ネオジェネシス Neo-GENESIS; フェイズシフト Phase Shift; メテオブレイカー
Meteor Breaker; ボギーワン Bogey One; ユニウスセブン Junius Seven; スーパーコーディネイター Ultimate Coordinator; ミーティア METEOR; メガデウス
Megadeus; アンドロイド Android; メモリー Memories; ネゴシエイション Negotiation*; アゲハ構想 Ageha Plan; 太極 Great Ultimate*; ザ・ヒート The Heat*;
フリーダム Freedom; ジャスティス Justice; インパルス Impulse; デスティニー Destiny; タイプゼロ Type Zero; 異星人 Alien*; 地球人 Earthling*; 統治者 Ruler*;
新世界 New World*; 前大戦 The Last War*; エレメントスクール Element School; ＧＳコンバット GS Combat*; コンバット・アクション Combat Action*; デバイス
Device*; 大解体 Big Teardown*; 公国軍 Principality Forces*; 中央政府 Central Government*; ザ・クラッシャー The Crusher; 源理の力 Power of
the Origin*; 所有者 Bearer*.

## Seen on screen

In PCSX2, from power-on, with the pack built into the game:

- the title menu's texts, the choice of scenario, the choice of hero, the hero's profile and the name entry;
- the prologue, the first scenes of stage 1, and its map: the menus, the objective, the situation, the list of units, the
  squad's panel, the pages of a unit (pilot, unit, weapons), the question at the end of a phase;
- the screen before a battle, and battles of stage 1 with lines of one and of two rows;
- the library: a robot, a character and a keyword;
- the tutorial (stage 501): its opening scene, the window of a keyword, the button signs in the lines, the help of the
  dialogue, the whole first lesson, the windows of conditions, squad names.

**Not seen**, only built: every other stage and battle line, the intermission with its menus, shops and squad editor, the
save screens, the end of a stage, the choice between two routes, the scenario chart, the four names of weapon marks that the
game draws a picture into (`program.3429568` to `program.3429664`, which must keep their three wide blanks), the staff roll, the
endings.

Pictures with words drawn into them are the game's and stay as they are: the library's menu, the labels of the
hero's screen, the names on the world map, the banners of the tutorial's lessons and of attacks on one enemy.

## Open

Names a reader may want otherwise. The first is what is written now; a change goes through every file.

1. **Hi-Zack** or Hizack. The official Gundam site now prints Hizack only; Hi-Zack is the older spelling.
2. **Black History** or Dark History. The official site has Dark History; the game itself letters a piece of music
   "Black History".
3. **Gilbert Dullindal** or Durandal. The official site against Wikipedia and the fan wikis. The same question holds for
   Yzak Jule (Joule), Dearka Elthman (Elsman), Stellar Loussier (Stella) and Neo Lorrnoke (Roanoke).
4. The names of this game's own people and machines have no official English: **Virgola Glory** (Valgora), **Shurouga**
   (Shulawga), **Mel Beater** (Mail), **Ziene Espio** (Xine), **Lowen General** (Leben), **Chimera** (Kaimera).
5. **Holland**'s family name: the wikis print Novak, the show's own site letters Novac; his brother is Dewey Novac here.
6. **Schwarzwald** or Schwaltz Walt, as the show letters it.
7. **Duke Fleed** or Duke Fried, and UFO Robo Grendizer or UFO Robot Grendizer.
8. **Singularity** for 特異点, where two licensed releases of Orguss wrote Differentiated Idioblast and Idiosyncratic Point.
9. **Great Ultimate** for 太極. 源理の力 is the Power of the Origin; オリジン・ロー is Origin Law, as in the later games.
10. **Multiverse** for 多元世界, or Multiple Dimension World.
11. **Matchless Sword**, Super Heavy Sword: translated, or left as Musoken, Chojuken as they are heard.
12. **Repairman** for 修理屋, Rand's trade, or mechanic, fixer.
13. **Ranks of one army**: Captain Quattro, where the official Gundam pages use the navy's Lieutenant.
14. **Supreme Leader** for 総統, or Führer; and United Federation of Predgio Towers for 塔州連邦, or Tower State Federation.

To be looked at on the screen:

- The game cuts some long shouts into two lines, one shown after the other (Emma 93 and 94, Reccoa 80 and 81, Jamil 18 and 19,
  Reika 54 and 55, Talho 52 and 53, Renton 62 and 63, by their order in the files of battle lines). The English is cut in
  the same place, so the second is half a sentence.

### Kept as the game has them

- The game names some things in two ways, and so does the pack: ポイント・ヨップ and ヨップ・ポイント are Point Yop and Yop Point.
- Stage 500 is an unused earlier draft of the tutorial, and stage 901 a test of the developers. Both are translated, since the
  text is in the game. Where stage 500 leaves blanks for a picture of a button, the pack writes START.

### Names without a source

Spelled by the sound or worded for this pack, and not confirmed by any page read:

- in the scenes: Charlet Feriebe, Wubbus, Crie, Ponte Presse, Fansy, Katez, Port Tarkius, Museion;
- in the battle lines: Hipheavy and Bluewon (airplanes), Hyper Boil, Psycho Hit, Harmonica Cannon, Wind God, Divine shift,
  Baharuk Swell, Beater Killer Move, Boom-Boom Spanner, `Lion's Roar! Hyperflame Blast!!`, `God Stiiing!`. Schwarzwald's garbled German is
  written `Du musst fortgehen...!`;
- in the staff roll: the readings of the staff's names, which the game gives in kanji;
- in the library: Minifo, Scarlet Mobile, Dr. Hida, Synthesized Steel G, World Alliance, Chaotic Space-Time Century,
  Free Space Army, Greta Gary, Toron, Needler, Duke Pilwitz, Wise Company, Heavy Metal Unit, Mightiest God
  Combination, Mythical Type Aquarion, Tojo Academy, Kochoki, Jimushiki, Hakkotsuki, Jiraiki, Seaforce, Lotbird, Time
  Ship, Senate, Cosmo Factory, Shota, Lunch, Trinity Engine, Mozuku tribe, space-time conversion device, Vee and Rome,
  Eslina, Tran garrison, World Broadcasting, Kingdom of Bird, Sunbridge University, Neld, Vacuum Box, Special Combat
  Unit, Merciless Commandment, Unified Council, Garo, Himalar Mountains, Harman, Silver Shark, super-warped space,
  Kazuyuki, Kiiro, Kimiko, Jin Fisheries, Nozaki, people of Planet Gaizok, Meganoid, Don Zauser, Haran Foundation,
  Beauty Tourism, Miss Inter-Beauty, Giran, Gear Gear, Lord Arthur's Personal Guard, Solt, Katakam, Leg, Green Noa,
  homo abyss, Temptation, Edward, Shinta, Qum, Fraw, Bosnia, Augusta Institute, Hickory, Chairman Melanie, Kennedy,
  Letz, Kikka, Dozle Zabi, Qubeley, Second Neo Zeon War, Maba tribe, Jalopy, the Flat, Willghem, Winter Castle,
  Berlene, Nocis Chronicle, Twins Synchronicity, peace council, Freeden III, L System, Operation L, Sea Vulture,
  Government Reconstruction Committee, Al Da Flaga, Final Plus, Reverend Malchio, Caridad, Tolle, Clyne Faction,
  Mendel, Takemikazuchi, beam deflection station, Arzachel, Gaela, Art Duke, Operations Chief of Ice, Lord White Lily,
  the wild rose, Out of Dome, R. Instro, Griffon, Soldano, Michael Seebach, Paradigm Press, the Speakeasy, boogie,
  Behemoth, Proto Gran Diva, Book of Genesis, Element Change System, Lopez, Mana-Mana, Holy Angel, Guardian Angel,
  Elder Sage Wing, Strength Wing, Little Angel, Information Wing, Kagome Operation, Contorado, James Darren Emerson,
  Intelligence Section 7, artificial human.
