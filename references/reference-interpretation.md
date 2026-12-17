# 参照解读：歌手 / 歌曲 / 某一段 / 歌词片段

用户的“模糊描述”经常不是形容词，而是**参照**：
- 歌手/乐队：“像周杰伦早期那种感觉”“宇多田光那种”“Aimer 的沙哑女声”
- 某首歌：“像《青のすみか》那种动漫感”“《晴天》那种校园感”
- 某首歌的某一段：“像《X》前奏那段”“我要《Y》副歌爆发那一下”“《Z》间奏那种宿命对答”
- 歌词片段/标题：“就那句‘窗外的天气’那种氛围”

目标：**先正确理解用户指的是什么，再把参照翻译成 ACE Music 能听懂的、不含歌手/歌名的英文声音描述**，并在“说明”里把理解过程讲清楚。

## 总原则

1. **Caption 里永远不写歌手名、乐队名、歌名、原歌词原句**。官方要求写“听得到的声音”，模型对专有名词也不可靠；照搬歌词还有版权问题。
2. 用户提到参照时，必须在“说明”里写一条 **参照解读**：把“你说的 XX”翻译成了哪些曲风/律动/人声/配器/氛围；并说明采用的是“风格参照”还是“翻唱源”。
3. 先判断意图：
   - **风格/氛围参照**（像……的感觉、风格、那种味道）：只借声音特征，写进新歌或改编后的描述；旋律可以全新。
   - **翻唱源**（把《X》改成 YY 风格、翻唱这首歌）：需要音频——上传到 ACE Music → 点“翻唱”转谱 → 拖进“参考歌曲” → 描述只写 YY 新风格；没有任何音频/谱时不要假装能锁定原曲旋律，要明确告诉用户需先上传。
   - **片段参照**（只要某歌某段的某种感觉）：把那一“段”的编曲功能和声音特征写进 caption 的开头/编曲走向，并用歌词标签或 ABC 把它放到合适的位置；不复制原曲的旋律和歌词。
4. 根据动词判断：“改成 / 翻唱 / 用这首歌 / 上传的” → cover； “像……感觉 / 风格 / 那种氛围 / 那种编曲” → 风格参照。仍歧义时默认按**风格参照**并在说明中声明；最多问 1 个关键问题。
5. **不熟就承认**：如果你对某个歌手/歌名没有可靠信息（冷门、独立、小语种、2025 年后的新歌），不要胡编。说明“我对这首没有可靠了解”，请用户给 30–60 秒片段/上传音频，或让用户描述 3 个可听特征（快慢、主要乐器、人声类型）。若用户坚持，就给一个通用近似并在说明里标注这是假设。

## 歌手/乐队参照：六项拆解

用你的音乐知识把歌手/乐队拆成 6 类可听特征，写进 caption：

1. **曲风/年代/地域**：如 early-2000s Mandopop、90s J-pop R&B、80s synth-pop、modern anime J-rock
2. **人声**：性别、音域（low/mid/high register）、音色（breathy / clear / husky / airy / nasal）、唱法（soft / belted / rhythmic / rap-like / melismatic runs）、是否有标志性口吻
3. **主奏乐器/标志性音色**：如 guzheng/pipa accents、Rhodes、punchy piano ostinato、clean electric guitar arpeggios、saw synth lead、orchestral strings
4. **节奏组/律动**：速度感、鼓型（e.g. tight pop-punk drums、half-time、gated drum machine）、bass（melodic slap、driving eighth-note、synth bass）
5. **和声/旋律倾向**：major/minor、七和弦/五声/循环 loop、hook 的节奏或重复方式
6. **制作/混音**：warm analog、clear modern digital、lo-fi tape、spacious reverb、punchy drums

**意译示例**（不是固定标签；遇到具体歌/时期优先按那首歌的实际特征）：

| 用户参照 | 可译成的英文声音特征 |
|---|---|
| 周杰伦早期感觉 | `early-2000s Mandopop mid-tempo, R&B/hip-hop-influenced groove, pentatonic melodies, Chinese instrument accents or warm piano, laid-back male vocal with casual delivery and subtle rap-like phrasing, clean warm production` |
| 宇多田光感觉 | `late-90s/2000s J-pop R&B, warm Rhodes/electric piano, melodic bass, tight programmed drums, intimate soulful female vocal with breathy lower register, lush layered harmonies, polished clean production` |
| Aimer / 沙哑深情女声 | `husky, slightly raspy female alto, restrained verses with emotional crack, soaring but controlled chorus, cinematic band with strings, wide atmospheric mix` |
| YOASOBI / 快节奏动漫感 | `bright upbeat anime J-pop, driving acoustic drums, crisp piano ostinato, clean electric guitar, sparkling synth leads, clear youthful high female vocal, fast melodic delivery` |
| 久石让 / 坂本龙一配乐感 | `cinematic orchestral, lyrical solo piano, warm string swells, gentle woodwinds, restrained dynamics, spacious reverb, nostalgic wistful mood` |
| 王菲 / 空灵女声 | `ethereal airy female vocal in a soft higher register, dreamy pop with shimmering synths, spacious reverb and subtle bass, cool detached delivery` |

如果用户的参照同时包含“谁 + 哪首歌/哪个时期”的冲突（例如“像周杰伦但要有摇滚感”），以**具体那首歌/那段**为优先，再把后者作为叠加修饰写进 caption，并在说明中说明取舍。

## 歌名参照

- **“把《X》改成 YY” / “翻唱《X》”** → 翻唱源：告知用户先在 ACE Music 上传音频（或曲库里已有的歌）→ 点“翻唱”转谱 → 拖进“参考歌曲”；描述只写 YY 新风格、新乐器、新人声、新氛围；不要写歌名、原唱、原风格，不要写“保持原旋律”。BPM/调性/拍号由 ABC 锁定。
- **“像《X》那种感觉 / 风格 / 某段”** → 风格参照：提取 3–6 条听感特征写进描述。不确定这首歌时按上一条“不熟就承认”处理；切勿按歌名望文生义。
- **“《X》的前奏/副歌/间奏那段感觉”** → 片段参照：先用你对这首歌/段落的了解（若有）拆解该段特征，再按下面的片段表落到 caption 和歌词标签里；如果用户上传过这首，注意这是“只借用那段感觉”还是“翻唱整首”——看动词判断。

## 片段参照：每段的功能、声音与落点

| 片段 | 编曲功能 | Caption 用语示例 | 歌词标签 / ABC 落点 |
|---|---|---|---|
| 前奏 Intro | 建立氛围与记忆点 | `sparse solo piano intro`, `brooding string drone opening`, `warm fingerpicked acoustic guitar intro with a memorable motif`, `guzheng arpeggio intro` | `[Intro - Piano & Cello]`；ABC `% intro` |
| 主歌 Verse | 叙事、收敛、较低音区 | `restrained verse with intimate vocal over piano and soft bass`, `sparse verse with fingerpicked guitar` | `[Verse 1 - Sparse Arrangement]` |
| 预副歌 Pre-Chorus | 蓄力、上升、鼓进入 | `rising strings, accelerating drums, snare build and a big stop before the chorus` | `[Pre-Chorus - Build]` |
| 副歌 Chorus | 全编制、hook、高音区、叠和声 | `explosive anthemic chorus with full band, layered harmonies, driving drums and soaring strings` | `[Chorus - Full Band, Stacked Harmonies]` |
| 间奏/独奏 Interlude / Solo | 对比、展示乐手、对答 | `brief instrumental break with a fiery violin-and-piano duel`, `sax solo lifting the interlude` | `[Interlude]` / `[Guitar Solo]` |
| 桥段 Bridge | 转调/节奏变化，收一下再推 | `stripped-back bridge with half-time drums and a big lift into the final chorus` | `[Bridge - Stripped Back, Build]` |
| 尾奏 Outro | 收束、渐弱/淡出 | `returns to solo violin and piano, fading out on a soft chord` | `[Outro - Soft Piano]` |

**片段参照写法**：
- 用户说“副歌要那种爆发”：把该段的乐器、人声、动态、和声堆放写进 caption 的 chorus 部分，并在歌词里用 `[Chorus - Full Band, Stacked Harmonies]` 这类标签把它放到正确位置；其它段落保持收着，不要整首都很满。
- 用户说“前奏那种感觉”：把该段的材质和织体写进 caption 开头 + `[Intro - ...]`；如果新歌没有前奏，可以用“opens with ...”写进描述。
- 用户说“间奏要 XX 那种对决”：写 `instrumental break featuring ...`；若是翻唱/有 ABC，可在对应段落 `V: Ins` 写器乐线条或留白。

**例句**：
- “想要《青のすみか》那种动漫 OP 但更宿命感” → 拆解：`upbeat anime J-pop, driving drums, bright piano/guitar, youthful high female vocal, fast melodic delivery`；叠加宿命感：`dark minor key, orchestral string ostinato, brass, choir, timpani, violin-piano duel in the interlude, controlled ending`；说明写：参照解读 = 动漫 OP 驱动感 + 宿命感元素；描述中没有《青のすみか》或歌手名。
- “像《晴天》前奏那种吉他感觉” → `warm fingerpicked acoustic guitar intro with a memorable melodic motif, sparse and nostalgic, joined later by soft strings and male vocal`；如需整首，把 `sparse fingerpicked acoustic guitar intro` 放 caption 开头，歌词加 `[Intro - Fingerpicked Acoustic Guitar]`；说明中写明只借用了织体，不复制旋律。
- “《疯狂果宝》那种钢琴小提琴宿命对决” → 如果用户是要改编已有上传曲目 → Cover 模式；若只是要那种感觉 → 新歌参照：`Western neoclassical symphonic gothic instrumental with a destined-duel atmosphere: solo violin and concert grand piano trading phrases over string orchestra, harp, harpsichord, pipe organ, timpani and wordless choir; dark minor key, dramatically layered, balanced mix`。

## 说明里的“参照解读”格式

在“说明”第一条或单独一条写：

- **参照解读**：你说的「〈歌手/歌曲/某段〉」→ 我提取的声音特征是：曲风……、人声……、配器/律动……、氛围……；本次按「风格参照 / 片段参照 / 翻唱源」处理；描述里不写歌手和歌名（官方建议写可听的声音，模型对专名也不可靠）。若你其实是想翻唱原曲，请上传音频并用参考歌曲模式。

## 边界

- 不照抄第三方歌曲的歌词或旋律；风格/氛围/编曲手法借鉴是可以的。
- 不要为了显得“懂”而编造某首歌的 BPM、调性或编曲细节；不确定就承认并请用户给片段/上传音频。
- 用户只给歌名且要翻唱，但没上传音频：明确说明 ACE Music Flash 的翻唱需要参考音频经 SheetSage2 转成 ABC 谱；没有谱无法锁定原旋律。
