# ACE Music Prompt Skill

一个 ZCode / Agent Skill：把用户给的模糊想法、曲风、歌手/歌曲/某一段参照，变成可直接粘贴到 **ACE Music V1 Flash** 的精确英文音乐描述（caption）、说明和参数建议。

## 内容

- `SKILL.md` — 主工作流与输出模板
- `references/official-guide.md` — ACE Music V1 Flash 官方 README / PROMPTING / COVER 手册摘要
- `references/style-playbook.md` — 模糊词 → 具体曲风、乐器、律动、人声映射；各曲风积木表；描述示例
- `references/reference-interpretation.md` — 歌手 / 歌名 / 某首歌某一段 / 歌词片段的参照解读协议
- `references/app-field-notes.md` — 桌面版 / CLI 参数默认值、实测行为与故障排查（Plan 描述强制、翻唱降八度、ABC 编辑、LRC/假名处理、OOM 等）

## 安装

把 `ace-music-prompt` 整个文件夹放到技能目录：

- 用户级：`~/.agents/skills/ace-music-prompt/` 或 `~/.zcode/skills/ace-music-prompt/`
- 项目级：`<project>/.agents/skills/ace-music-prompt/`

新开 ZCode 会话后自动触发，也可用 `/skill ace-music-prompt` 强制加载。

## 示例

- “帮我用 ACE Music 做一首宿命对决感觉的日系歌，女主唱，别太吵但要燃，中文歌词”
- “把《雨爱》改成 80 年代 City Pop，女声，日文歌词，参数怎么调？”
- “我想要宇多田光那种感觉，但再宿命感一点”
- “把《疯狂果宝》改成小提琴钢琴宿命对决，钢琴独奏太多、后面变糊了怎么办？”

## 说明

- 基于 2026-12 的 ACE Music V1 Flash 官方文档（GitHub `ACE-Music/ACE-Music-V1-Flash`）、内置 200 条示例、桌面版 0.2.2 本地实测与源码行为整理。
- Caption 中不会写入歌手名、歌名或原歌词；参照只用于提取可听的声音特征。
