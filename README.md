# TaCZ 视频动作与音效还原 Skill

我把自己制作的 TaCZ 枪包和制作过程中积累的经验交给 Codex，由 Codex 整理并实现了这个 Skill。它让支持多模态分析的 AI 对照参考视频，识别换弹、检视、拔枪等动作，把关键姿态映射到已有的 Blockbench 骨骼，并让声音跟上动作。

**[直接下载技能包](./tacz-video-motion-win64.zip?raw=true)** · [阅读技能说明](./SKILL.md)

## 怎么用

1. 解压后把整个 tacz-video-motion 目录交给支持本地工具的 AI，或将它放入助手的技能目录。其他助手也可以直接阅读 SKILL.md。
2. 配套工具使用 Windows x64 和 CPython 3.10。进入技能目录，在独立环境中运行 `python -m pip install -r requirements.txt`。
3. 提供有权使用的视频、目标 .bbmodel 和对应的 TaCZ 动画或脚本。可以这样向助手提出要求。

> 对照这段视频制作检视动画。先列出接触帧、声音起点和看不清的动作，再把关键帧写进 BB 副本。保留旧动画，给我一份 TaCZ 动画和音效差分。

工具提供逐帧图片、声音起点候选、可编辑的动画副本和音效资源。动作识别和遮挡推断需要 AI 结合画面判断。实际效果仍需在 Blockbench 和游戏中复核。

本仓库仅发布技能说明和可下载的闭源工具包，不含枪包工程、视频或工具源码。

**SHA-256** `6a2edd92ddc4b153c65427fed711f3dfce430a3d5877c64936bcb9d882cdf388`
