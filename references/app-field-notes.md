# ACE Music 桌面版 / CLI 实测笔记与调参手册

本文件记录官方文档没写、但在 ACE Music 桌面版（中文界面，v0.2.2 / Flash）与本地源码中确认的行为，以及实测踩坑。优先用于回答“参数怎么调”“为什么没效果/难听”。

## 1. 参数默认值与含义

| 中文界面 / 字段 | 默认 | 可选/范围 | 作用与建议 |
|---|---|---|---|
| 描述 / `caption` | 必填 | 与歌词合计 ≤4096 字符 | 给 plan 的原始描述；建议英文 250–550 字符 |
| 编辑 Plan → 描述 / `plan_caption` | 空 | ≤2048 字符 | **强制**替换 plan 自己写的 caption（见第 2 节） |
| 后续生成也用这段描述替换原提示词 / `plan_caption_prompt` | 关 | 布尔 | plan 之后阶段的用户提示词也用 `plan_caption` |
| 语言 / `language` | 自动 | `zh` `ja` `en` 等 2–3 位码 | 歌词演唱语言；纯音乐自动 `zxx`；日文歌设 `ja`，不要因汉字设 `zh` |
| 歌词 / `lyrics` | 空 | ≤4096 合计 | 空或只有 `[标签]` = 纯音乐；不要带 LRC 时间戳/署名行 |
| 目标长度 / `duration`（秒） | 自动 | 0.08–600 | 翻唱歌长从参考歌曲来；新歌按歌词量与风格设（流行 180–240 秒） |
| 最大长度 / `max_duration` | 空 | ≤600 | 少用；限制上限 |
| BPM / `bpm` | 自动 | 0.08–300 | 精确速度；翻唱时谱面 `Q:1/4=` 才是实际速度，改 BPM 字段不改谱 |
| 调性 / `keyscale` | 自动 | 如 `F major`, `G minor` | 精确调性；翻唱由谱面 `K:` 决定 |
| 拍号 / `timesignature` | 自动 | 3/4/6 等每小节拍数 | 精确拍号；翻唱由谱面 `M:` 决定 |
| Seed / `seed` | -1 随机 | 整数 | 同提示词换 seed 得到不同歌；先试 2–3 个 seed 再重写描述 |
| 一次生成几首 / `batch` | 1 | 1–8 | 建议 2（挑一版），失败/排队时改回 1 |
| 并发 / `concurrency` | 1 | 1–4 | 同时生成几首；显存有限保持 1 |
| DiT 求解器 / `sampler` | `midpoint` | `midpoint` `ab3` `euler16` | 保持默认；`ab3` 可作实验 |
| DiT 推理步数 / `steps` | 16 | 1–100 | 16 快；24–32 细节更稳、每窗约慢 1.5–2 倍；32 是常用上限 |
| DiT 引导强度 / `cfg_scale` | 1.0 | 1–20 | 1.0 = 无引导（默认评测值）；不建议乱加，高值可能更贴描述但增加失真/尖噪 |
| 重算末段 / `redo` | 16 帧 | 12 / 16 / 32 帧 | 流式窗口交界处重算的帧数（1 帧=0.04 s）；越大接缝越平滑、越慢；保持 16，长歌可 32 |
| 乐谱刷新 / `score_batch` | 4 小节 | 4 / 8 小节 | **只影响乐谱面板刷新粒度**（界面解析/重绘频率），不影响音频与旋律；默认 4，页面卡可 8 |
| 流式 / `streaming` | 开 | 布尔 | 开：边生成 token 边按 30.72 秒窗口渲染，首段快；关：整曲 token 完成后一次性 DiT 渲染（整曲显存高，长歌在低显存模式易 OOM）。长歌保持开；2 分钟内可试关，若 OOM 开回 |
| 语言模型精度 / `flash_precision` | `MXFP8` | `MXFP8` `FP8` `INT8` `BF16` `INT4` 等 | 只影响语言模型（Plan/音乐 token），不直接改变音色；本机安装 `lm-mxfp8`，RTX 50 系首选推荐 MXFP8，不要为音质切 INT8 |
| 日文/中文人声要求 | — | — | 描述写 `female vocal ... natural Japanese pronunciation`；不要让语言代码与歌词语言错配 |
| `fixed_window`（服务启动参数） | 开 | 布尔 | 固定 768 帧窗口；普通使用不动 |
| `loop_depth`（服务） | 2 | 1/2/3 | 语言模型循环次数；默认 2，官方评测 2/3 质量略高但更慢 |
| 模型精度/低显存（启动设置） | 自动 | — | 12 GB 笔记本（如 RTX 5070 Ti Laptop）自动启用低显存：DiT 与解码器轮流上 GPU，音频进程显存上限 4 GiB（`ACEMUSIC_AUDIO_VRAM_GIB`） |

生成速度参考：Flash 在桌面 5070 Ti Laptop、165 BPM 两分钟歌、32 步、流式下约 90–100 秒完成；4 分 20 秒、24 步约 150 秒。整曲单次渲染（关流式）显存吃紧，260 秒歌会 OOM（3.83 GiB 已用、4 GiB 限额）。

## 2. 关键踩坑：Plan 会改写你的描述

Flash 的数据流：`描述 + 歌词` → **Plan 阶段**（CoT 自己写一份 caption、bpm、keyscale、duration、language）→ 乐谱/音乐 token → DiT。

- 若没有设置 `plan_caption`，实际送入音乐阶段与 DiT 的 `condition.caption` 往往是 **Plan 自己重写的英文段落**（`caption_source: "cot"`），不是用户原文。结果就是“我写国风，生成出来却是 Mandopop power ballad”。
- **桌面版正确操作**：
  1. 外层“描述”放你要的英文描述。
  2. 同一段也粘贴到 **“编辑 Plan → 描述”**（这个隐藏框在“预览 Plan / 清空 Plan”下面，占位“自动”）。
  3. 勾选 **“后续生成也用这段描述替换原提示词”**（`plan_caption_prompt`）。
  4. 生成前保持“语言/时长/BPM”等 Plan 字段为期望值（留空=自动）。
  5. 生成后看右侧歌曲“描述”：应以你粘贴的文字开头；日志/会话里 `condition.caption_source` 应为 `given`。
- CLI：`acemusic run "..." --plan-caption-file caption.txt --plan-caption-prompt`；或 `acemusic plan` 写出 plan 文件后编辑、`run --plan plan.json`。
- 即便不强制，Plan 改写通常只保留你描述的开头/前半部分并自由发挥；**想要精确控风必须强制 `plan_caption`**。
- 描述过长（如 1500–2000 字符）会稀释关键词，模型可能只抓住 `piano` 等第一个词并忽略后面的几十种乐器；英文 250–550 字符最稳。Plan 描述框上限 2048 字符。

## 3. 翻唱 / 参考歌曲 / ABC 谱要点

- 桌面版流程：上传歌曲 → 点右侧“翻唱”（转谱，约 10 秒–1 分钟）→ 把曲库里的歌拖到左侧“参考歌曲” → 写描述/歌词 → 点“生成”。转谱缓存于 `outputs/cover-sources/<session>/sheetsage2/`。
- 翻唱锁定来自 ABC 的：**主旋律音高与节奏、和弦进行、速度（`Q:1/4=`）、调性（`K:`）、拍号（`M:`）与段落长度（等于原曲时长）**。描述只控制编曲、音色与演唱。
- **BPM 不变**：封面/翻唱模式在界面改 BPM 字段不会改谱面速度；要真变速，需在乐谱面板改 ABC 的 `Q:1/4=...` 后“应用修改”→“生成音频”，或不用参考曲做新歌。
- **人声高八度 / 发尖 / 电流感**：SheetSage2 的 Vocal 声部常比原曲实际基频高一个八度（谱面 85 个 MIDI 音通常落在原曲上 12 半音）。翻唱时在“参考歌曲 → 人声音区”选 **“降八度（女声 → 男声）”**（`score_octaves=-1`，只把 `V: Vocal` 声部降 12 个半音，伴奏不动）；描述里仍写 `female vocal`。想改调而非改音区可用“升四度/降四度”（`score_semitones=±5`，整谱移调）。
- “参考歌曲”下方下拉选项对应 `score_octaves`（`o1` 升八、`o-1` 降八、`o...` 等）与 `score_semitones`（`s5`/`s-5`）；值在服务端写入谱面，不单独保存参数。
- 转谱的 `V: Ins` 伴奏旋律通常很稀疏（大量 `Z`/休止），所以伴奏层次几乎全靠描述生成。若想加更多写死的器乐线条，需编辑 ABC 的 `V: Ins` 或增加音符。
- 直接放“留白”给模型的技巧：把某个 4 小节块的 `V: Ins` 旋律替换为 `z16|z16|z16|z16|`（保留 `V: Vocal` 的和弦符号），模型会在该处按描述即兴/加花；如果不想要自由独奏（模型容易填成钢琴独奏），就把原旋律填回去或写一段变奏。
- **ABC 基础规则**：
  - 头部 `X:1`、`M:4/4`、`L:1/16`、`Q:1/4=速度`、`K:调` 不动。
  - `V: Vocal` 行安全写法：每小节 `"和弦"z16` 或 `"和弦"旋律音符`；和弦标记都写在这一行。
  - `V: Ins` 行是实际器乐旋律（当前每行 4 小节，每小节合计必须 =16 个 L:1/16 单位）。
  - `V: Vocal` 与紧随的 `V: Ins` 行小节数必须相等；别删小节（否则总时长/对齐会变）。
  - 常见音符示例（`K:Gm`）：`G4 A4 B4 c4 d4 e4 f4 g4`（长音 4=四分），`z16` 整小节休止。
- **无词女声吟唱（vocalise）写法**：在 `V: Vocal` 行的目标小节写长音旋律（如 `"Gm"G8d8|"Gm"e8d8|`），歌词栏填对应的 `啊——` 行数，描述写 `wordless female soprano vocalise on the vowel "ah", no lyrics, ethereal`。纯靠描述写 “wordless choir” 只能得到背景合唱垫底，不一定有独立女声线。
- 改谱后生成：乐谱面板 → ABC 源文粘贴 → “应用修改” → “生成音频”（走 `startSong({score,abc:true,music:true})`，使用的是外层/Plan 描述而非“参考歌曲”下拉框；人声降八度需直接在 ABC 里改音或另走参考）。

## 4. 歌词 / 语言实测

- **日文**：语言字段设 `ja`；`zh` 不会帮日文歌，反而可能按中文读汉字。
- 模型读汉字多音字/非常用读音会出错；日文歌词转**平假名读音版**（保留标点与分行）能明显改善发音。片假名外来语可保留或转平假名。
- 用户常粘贴网易云等 LRC：**必须清理**——去掉每行 `[mm:ss.xxx]` 时间戳、只有时间戳的空行，以及开头 `作词 : xxx` / `作曲 : xxx` 署名行。模型不解析 LRC，这些会当作歌词干扰对齐。
- 中文歌：歌词可直接简化汉字，无需拼音；避免混入说明文字/括号注音。英文/日文混唱可保留目标文字并设好语言。
- 4096 字符上限包含描述+歌词+标题行；描述 500 字符时歌词可放约 3500 字符。
- 空歌词或只有 `[Intro]` 之类标签会被识别为 `[Instrumental]`；纯音乐不要贴歌词。
- 想唱“啊/啦”吟唱：写 `啊——` 等拟声词并放在有 `V: Vocal` 旋律的段落；否则模型可能乱找人声。

## 5. 常见症状 → 原因 → 处理

| 症状 | 最可能原因 | 处理 |
|---|---|---|
| 风格完全跑偏，生成结果描述是一段自己写的英文 | Plan 改写了 caption（未设 `plan_caption`） | 编辑 Plan→描述 + 勾选替换；或 CLI `--plan-caption --plan-caption-prompt`；生成后核对右侧描述 |
| 改了 BPM 字段但歌还是原速 | 翻唱速度写在 ABC `Q:1/4=` | 改谱 Q 或新歌模式 |
| 女声发尖、发虚、像电流声/电音 | 转谱 Vocal 线高八度，模型硬唱高音区 | 人声音区选降八度；描述保留 female vocal；换 seed |
| 后半段变糊、变吵、破音 | 描述结尾要求“full orchestra + choir + organ 大齐奏”等堆叠，后段 RMS 上升 6 dB、raw 峰值 >1.3–1.6 被 soft-clip | 描述改 `consistent loudness, transparent balanced mix, no over-crowded climax`，结尾回到小编制/渐弱；或 `retake --at` 重做后段 |
| 乐器少、单调、像原曲 | 描述太长或只点名 1–2 件乐器；转谱伴奏重复（4 小节 loop 多次） | 描述缩到 250–550 字符、开头写清曲风+乐团编制；多试 seed；改 ABC 给和声/留白/变奏或换新歌模式 |
| 钢琴独奏太多 | 描述反复出现 piano ostinato/solo/cascades，且 ABC 有留白小节 | 删掉 piano 主导措辞、写 `piano stays in the background as soft accompaniment`；把留白的 `V: Ins` 旋律填回 |
| CUDA out of memory | 关闭流式 + 长歌（如 260 秒）+ 低显存 4 GiB 音频上限 | 重新打开流式；一次生成几首改 1；步数降回 16–20；关闭无关显卡程序；不要随意调大显存预算与 LM 抢 12 GB |
| 日语发音怪/漏词 | 未清 LRC 时间戳；汉字读音错；语速太赶；语言设错 | 清时间戳/署名；转平假名读音；按乐句断行；`ja`；歌词量与时长匹配 |
| 想保留主旋律又要改编空间 | 翻唱模式把谱面写死的音全部锁住 | ABC 里保留主题小节、把想自由的段落 `V: Ins` 写 `z16` 留白（配描述），或写变奏音符；换 seed/retake 只改编曲不改旋律 |
| 乐谱刷新没效果 | 它只是界面刷新粒度 | 不动；默认 4 小节 |
| 模型整曲提前结束 | 正常行为（模型略早于要求时长） | 换 seed 或调整歌词量；`duration` 只是上限目标 |
| 纯音乐生成出人声 | 歌词非空，或描述写了 vocal/唱词 | 清空歌词，描述明确 `instrumental, no vocals`（避免把合唱当唯一织体） |

## 6. 本机诊断路径（可选，仅在用户要求排查当前 ACE Music 歌曲时用）

- Windows 默认输出：`D:\Software\CommonSoftware\ACE Music\outputs\versions\<session_id>\session.json`、`events.jsonl`、`audio.f32`（48 kHz 立体声 float32 交错）；转谱在 `outputs\cover-sources\<id>\sheetsage2\`。
- 检查字段：
  - `options.caption`（外层输入） vs `input.plan_caption` / `input.plan_caption_prompt`（Plan 强制描述是否提交）
  - `events.jsonl` 中 `event=="metadata"` 的 `condition.caption` / `condition.caption_source`（`given`=强制生效，`cot`=模型自写，`user_input`=用了输入描述）
  - `options.bpm/keyscale/timesignature/duration/seed/steps/streaming/language`
  - `options.score` 的 `Q:1/4=`、`K:`、`M:`、Vocal 音符范围（判断是否被降八度）
  - `input.lyrics` 开头（是否有 LRC 时间戳）
- 只读排查，不擅自改动用户曲库/文件；给出修改建议即可。
