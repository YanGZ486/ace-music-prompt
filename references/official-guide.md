# ACE Music V1 Flash — 官方指南与手册摘要

来源（2026-12 读取）：
- GitHub 仓库与 README：https://github.com/ACE-Music/ACE-Music-V1-Flash
- 官方提示词指南：https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/docs/PROMPTING.md
- 官方翻唱指南：https://github.com/ACE-Music/ACE-Music-V1-Flash/blob/main/docs/COVER.md
- 应用内文案、源码与 200 条内置示例（`acemusic examples --json`）

## 模型是什么

- 本地运行的开源音乐生成系统；描述 + 可选歌词 → 最长 10 分钟、48 kHz 立体声歌曲，生成同时可流式播放。
- 链路：微调的 **Qwen3.5 2B 循环 Transformer**（plan → 可选 ABC 乐谱 → 每秒 25 个音乐 token）→ **2B DiT + 解码器**（30.72 秒窗口）→ 音频。
- 每个 seed 对同一提示词给出一首不同的歌；复现还要求相同权重、后端、精度和并发。
- 网页/桌面应用、CLI、后台 HTTP API 共用同一套参数与管线。
- 与视频生成无关；不要把它当成歌声合成器（ACE Studio）来介绍。

## 模型实际收到什么

- 两个块：`# Caption`（必填描述）和 `# Lyric`（每行去首尾空格）。
- 描述 + 歌词总计 **≤ 4096 字符**（包含两个标题）。
- 任何语言的描述都可以，但训练示例多为英文；**英文描述 + 歌词用演唱语言**是最稳的组合。
- 模型先写 **plan**（时长、调、拍号、速度、语言，以及它自己对描述的复述/改写），之后的一切跟着 plan 走。
- 歌词为空，或只有 `[Intro]`、`[Guitar Solo]` 这类方括号标签（没有可唱的字）→ 自动视为 `[Instrumental]`（纯音乐）。
- 歌词语言由模型从歌词中检测并记入 plan；内置支持约 30 种语言。

## 描述（Caption / 音乐描述）怎么写

两种官方认可写法，可混用：

1. **段落句**：连贯句子描述听感、编曲走向与高潮。
2. **标签清单**：逗号分隔的短标签，如
   `Retrowave, punch drums, crunch guitars, female expressive vocal, background voices, brass orchestra, saxophone solo, staccato strings`。

**推荐书写顺序（按对听感影响大致排序）：**

1. **曲风/风格**：具体到子类型与年代（如 honky tonk、synthwave、metalcore、bossa nova、80s city pop）；允许融合。
2. **人声**：性别、音区、唱法/气质（如 clear female vocal in a natural mid-range, breathy, belted chorus, male tenor）；纯音乐必须写 `instrumental`。
3. **主奏乐器**：真正扛歌的乐器；不常见乐器只要写清楚名称也能生效。
4. **情绪/能量**：说明全曲变化（如 restrained verses → explosive chorus）。
5. **制作/混音**：lo-fi、干净现代鼓、宽敞空间、黑胶底噪等。
6. **速度**：可写 `96 BPM` 或 `slow ballad tempo`，但文字只是提示；精确值用参数（BPM 字段/`bpm`）。

**长度：**

- 内置示例约 30–600 字符，**中位数约 350 字符**（10 分位约 110，90 分位约 570）。
- 1–2 句具体细节通常够用；过长描述会与歌词抢 4096 字符预算，也会稀释关键词。
- 本 skill 建议输出 **250–550 字符**（最多约 600）。

**要点：**

- 写“听得到的声音”，不要写歌手/歌曲名或“像某某某”。
- 避免自相矛盾（如 `slow, high-energy dance track`）——plan 会按自己的理解消除矛盾，结果不可控。
- 官方文档没有定义负向提示词语法；不要把 `no drums` 等否定词当作强控制手段，最好正面描述你想要的配器与织体。
- 描述语言不限，但英文最安全。

## 歌词格式与标签

- 按段落分组，段落开头用方括号标签。常用：
  `[Intro]`, `[Verse 1]`, `[Verse 2]`, `[Pre-Chorus]`, `[Chorus]`, `[Post-Chorus]`, `[Bridge]`, `[Breakdown]`, `[Instrumental Break]`, `[Guitar Solo]`, `[Interlude]`, `[Final Chorus]`, `[Outro]`。
- 标签后可加破折号和编排说明，这是控制“鼓什么时候进、谁唱、独奏在哪”的最直接方式：
  `[Chorus - Full Band, Stacked Harmonies]`、`[Verse 1 - Whispered Female Vocal, Piano Only]`。
- 只有标签行、下面没有歌词 → 该段为器乐段。
- 反复出现的歌词要编号；**副歌每次回来都要重新写全**，模型不会自动重复。
- 纯音乐也可以用标签写段落顺序，如 `[Intro]` → `[Groove]` → `[Hook]` → `[Breakdown]` → `[Outro]`，并加编排注记。
- 一行一句要唱的词，用歌曲语言；背景和声/即兴词放圆括号，如 `(oh yeah)`；拟声词写出来（`Na na na`、`Whoo-ee!`）。
- 同一段内句子长度尽量相近；过长会被赶着唱。
- 不要写非标签的舞台说明、编号、emoji 等；不要带 LRC 时间戳、作词/作曲署名行。
- 歌词量与时长匹配。未指定时长时，歌词量和段数决定 plan 选的时长（最少 30 秒）；指定 `duration` 时歌词要配得上。3 分钟流行歌典型是两段主歌、预副歌、两三次副歌、桥段。歌词过多会被加快或漏唱，过少会留下长器乐段。
- 4 分钟约 260 秒歌约 400–600 字歌词是常见工作量；注意 4096 字符总上限。

## 参数（覆盖文字描述）

描述里的词语只是建议；下列设置直接写入 plan：

| 设置 | CLI | HTTP API / 网页字段 | 说明 |
|---|---|---|---|
| 长度 | `--duration 180`（秒，最大 600） | `duration`, `max_duration` | 不给由模型决定（最少 30 秒）；模型可能略早结束 |
| 速度 | （plan 字段） | `bpm` | 用数值时才精确 |
| 调性 | （plan 字段） | `keyscale` | 写法如 `B♭ major`、`F# minor` |
| 拍号 | （plan 字段） | `timesignature` | 每小节拍数（3、4、6） |
| 先生成乐谱 | `--abc` | `abc: true` | 先写 ABC 谱再生成 |
| 跟随乐谱 | `--score song.abc` | `score` | 固定旋律/和弦做翻唱或改编 |
| Seed | `--seed 42` | `seed` | 同 seed 不同结果取决于后端/精度/并发 |
| 固定 Plan 描述 | `--plan-caption`、`--plan-caption-file` | `plan_caption` | 用给定描述替换 plan 里模型自写的 caption |
| Plan 描述替换后续提示词 | `--plan-caption-prompt` | `plan_caption_prompt` | plan 之后的阶段也用给定描述替代原 prompt |

采样按阶段（plan / 乐谱 / 音乐）分别配置；默认是经过评测的设置，非实验目的不建议乱改。音乐阶段 temperature 更低更稳、更重复，更高更多样也更容易出错。

- 同一提示词先多试几个 seed，再考虑重写描述。
- `acemusic retake SONG --at 30`：保留前 30 秒、用新 seed 重写后半段，适合开头好而后段崩的歌。

## 翻唱（Cover）官方行为

- 翻唱保留原曲**旋律与和弦**，其余（曲风、配器、人声、歌词）来自新描述。
- Flash 的流程：依据描述写 plan（plan 中的速度/调性/拍号来自所给乐谱），然后**跟随给定/可编辑的 ABC 乐谱**，不再自己写谱。
- 选择参考：把曲库歌曲拖到 **Reference song / 参考歌曲**；或上传音频、打开歌曲后点 Cover；CSS 参考谱由 SheetSage2 转出（未安装时先安装，权重 CC BY-NC 4.0，仅非商业）。
- SheetSage2 Full 模式输出人声旋律、器乐旋律、和弦名；`--melody-only` 不写和弦，给伴奏更多自由；转谱不一定完美，错误会带进翻唱。
- 翻唱长度等于原曲长度（Flash）。
- 翻唱时描述只写**新的**曲风、人声、乐器、氛围；不要重复原曲风格，不要写“保持原旋律”。
- 网页中：导入或编辑过的乐谱可以点 **Generate audio from this musical score / 生成音频** 从该谱开始翻唱。
- ABC 乐谱可保存为 `.abc`、MIDI、MusicXML，编辑后再作为 `--score` 供给模型，实现“保旋律、换风格”。

## 已知限制 / 行为

- plan 会按自己的方式解决描述中的矛盾，不保证符合原意；因此“plan 固定描述”是本机/桌面版保证描述生效的关键（见 app-field-notes）。
- 歌词太长会被赶着唱或漏唱；太短会留下长器乐段；副歌不会自动重复。
- 生成可能比要求时长略早结束，结果会报告实际长度。
- 描述过长会削弱关键词权重：把**曲风 + 主奏乐器/人声**放最前面，长度控制在示例区间。
- 纯音乐和有唱词的歌走同一管线；没有专门“负面提示词”字段。

## 内置示例的观察（200 条）

- 语言包括 en、zh、ja、ko、es、pt、fr、de、ru、it、th、vi、id、sv、pl、ms、uk、ro、tl、hu、tr、da、cs、hi、nl、sr、af、bg、no、el、instrumental 等，其中 40 条为纯音乐。
- caption 长度中位数约 349 字符，p10 ≈ 109，p90 ≈ 569；有标签清单式也有完整段落式，常见结构是“曲风 + 人声 + 配器 + 情绪/推进 + 制作”。
- 示例歌词大量使用带编排注记的段落标签（`[Verse 1 - ...]`、`[Chorus - ...]`、`[Guitar Solo - ...]`）。
