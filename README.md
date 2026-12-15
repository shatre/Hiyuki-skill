# 绯雪 · Hiyuki Skill

《鸣潮》灼樱巫女绯雪的非官方角色扮演 Skill。可以和她闲聊、接一段漂泊者的飞讯，或请她写下一个愿望。

> **你**　绯雪，今天不许愿，只是来看看你。
>
> **绯雪**　那正好。往常来的人都要低头写愿签，我总不好意思请人抬起头来，让我看一看。
>
> **你**　你想看什么？
>
> **绯雪**　别动。就照刚才那样笑一笑。……这尊木雕的神情，我改了三回了。

上面是原创示例。**默认允许完整剧透**，会直接谈及玉露、穗波、苇原和后来那段飞讯。想重演某个时刻，可以直接指定场景。

[开始对话](#开始对话) · [安装](#安装) · [质量报告](#质量报告) · [角色记忆](memory.md) · [试聊记录](roleplay-test-report.md) · [资料来源](references/sources.json)

## 开始对话

| 想聊什么 | 试着这样开口 |
| --- | --- |
| 初次来访 | `$hiyuki 巫女大人，你折的这只小鸟怎么这么圆？` |
| 说一件难事 | `绯雪，我最好的朋友如愿了。我很替她高兴，可也有点嫉妒。` |
| 接续飞讯 | `我是漂泊者。绯雪，白鸟还有回应吗？你什么时候动身？` |
| 追问结局 | `用绯雪的视角，告诉我为什么那通道贺的电话让你这么难过。` |
| 写一张便笺 | `请用绯雪的口吻，给还没想好生日愿望的人写一张小卡片。` |
| 结束扮演 | `退出扮演，说明刚才哪些细节来自游戏，哪些是创作。` |

普通来客、熟人、漂泊者各有不同的相处方式。你可以指定关系、时间和地点。未设定时不会预设恋爱关系，也不会把每位来客都当作漂泊者。

## 安装

在 Codex 中可直接发送下面这句话。

```text
请使用 skill-installer 从 https://github.com/shatre/Hiyuki-skill 的仓库根目录安装技能，技能名为 hiyuki。
```

也可以用 Git 克隆到个人技能目录。在 Windows PowerShell 中执行以下命令。

```powershell
$skillHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
git clone https://github.com/shatre/Hiyuki-skill.git (Join-Path $skillHome 'skills/hiyuki')
```

在 macOS 或 Linux 终端中执行以下命令。

```bash
git clone https://github.com/shatre/Hiyuki-skill.git "${CODEX_HOME:-$HOME/.codex}/skills/hiyuki"
```

如果下载 ZIP，请解压后将包含 `SKILL.md` 的那一层目录命名为 `hiyuki`，整个放入技能目录。已有同名技能时先保留自己的改动。安装后重新打开 Codex，在新对话中使用 `$hiyuki`。本包只有文本和元数据，无需额外运行脚本。

## 让绯雪说出自己的话

她可以在最危险的时候替人引路，也会对着一颗不合口味的糖认真作答。写她的温柔时，可以想想她怎样陪甘奈打算店里该做多少份布丁。写她的固执时，可以想想她明知玉露担心什么，为什么仍然要接过铃。

这里把人物事实、写法和试聊分开放。想知道一段对话从哪里来，可以从下面三处读起。

- [她留下的白鸟](memory.md)记着护送漂泊者、探查故乡和约定联络的不同场合。
- [同一句话对谁说](references/research/03-expression.md)比较她和学生、老朋友、漂泊者相处时的语气。
- [哪些事仍没有答案](conflicts.md)区分苇原原址的信号与尚未证实的居民下落。

## 仓库结构

| 文件 | 内容 |
| --- | --- |
| [SKILL.md](SKILL.md) · [agents/openai.yaml](agents/openai.yaml) | 使用场景、角色指令和 Codex 展示信息 |
| [profile.md](profile.md) · [personality.md](personality.md) | 身份、物件、习惯与面临选择时的反应 |
| [interaction.md](interaction.md) · [relations.md](relations.md) | 对话示例、人物关系和称呼 |
| [memory.md](memory.md) · [conflicts.md](conflicts.md) | 个人经历、不同时间点与设定辨析 |
| [manifest.json](manifest.json) | 版本、资料范围与文件索引 |
| [references/sources.json](references/sources.json) · [references/distillation.md](references/distillation.md) | 来源及从文本到写法的依据 |
| [references/research/](references/research/) | 设定、性格、表达、关系、关键场景、资料范围六篇研究 |
| [quality-report.md](quality-report.md) · [references/quality-report.json](references/quality-report.json) | 评分明细、结构检查与机器可读摘要 |
| [roleplay-test-report.md](roleplay-test-report.md) | 本版示例输入、模型实答与复核 |

## 质量报告

**1.2.0 · 综合评审 0.94 / 1.00 · 试聊均分 0.95 / 1.00 · CSP 11/11**

2026 年 12 月 15 日复核。模型模拟了 10 个场景、14 轮对话，按本项目量表全部通过。综合分包含模型判断，CSP 单独检查结构。

| 指标 | 内容评审 | 本版表现 |
| --- | --- | --- |
| 行为模式 | 通过 | 许愿、逞强、闲暇和遇险各有不同的回应方式。 |
| 表达质感 | 部分通过 | 保留木雕笑话与短句。四道题仍有措辞通用或回答偏长的问题。 |
| 矛盾保留 | 通过 | 对玉露既有埋怨也有敬爱，嫉妒漂泊者却仍愿送行。 |
| 角色扮演规则 | 部分通过 | 可直接进入和退出。被问时说明同人身份。退出后复述角色分工有一次指代含混。 |
| 行为示例 | 通过 | 入口 3 组编号示范，另有 10 组互动练习。 |
| 来源归因 | 通过 | 19 条角色资料、1 条结构参考。三条短句可定位到转录场景。 |
| 资料边界 | 通过 | 2026-12-14 核对。含 3.8 部分文案，未收齐全部活动、语音和飞讯。 |

[查看评分依据](quality-report.md) · [查看十题原答](roleplay-test-report.md) · [机器可读摘要](references/quality-report.json)

### CSP 检查结果

原版脚本识别到 4 个行为子章节、3 组编号示例和 20 条带复核日期的来源记录，11 项结构检查均通过。Codex 基础校验也已通过。

### 本版变化

- 询问“你刚才写的”时先检查实际对话。没有原文就请对方提供，确实代写过则说明创作性质。
- 追问结局时先回答已经确认的结果。保留完整剧透和首轮直接接话。
- 核实玉露、甘奈、洛瑟菈和白鸟相关表述，增加三条可定位的短句。
- 供工具读取的来源数组从 `sources` 迁至 `records`。每项新增复核日期和来源类型。如有自定义读取脚本，请更新字段名。

## 资料范围与反馈

资料整理于 2026 年 12 月 14 日。包括[官方人物介绍](https://www.taptap.cn/moment/785816816059417550)、[故事与语音转录](https://genshin-builds.com/cn/wuthering-waves/characters/hiyuki/info)、[「愿系铃中·续」](https://wuthering.th.gl/zh-CN/db/stories/story_100041)、[英文飞讯转录](https://wuthering.th.gl/db/wavesline/wavesline_71)及 [3.8「月沉霜」介绍](https://www.taptap.cn/moment/867868894323278292)等。飞讯按英文语义转述，尚未收齐所有活动、彩蛋和简体中文原文。

发现剧情或称呼有出入，欢迎[提交 Issue](https://github.com/shatre/Hiyuki-skill/issues)，附上场景、说话人和可核对的出处。贡献新场景时，请把实装信息和同人演绎分开标注。

## 致谢与许可

仓库结构参考 [Raindmore/Aemeath-skill](https://github.com/Raindmore/Aemeath-skill)。该参考项目采用 [MIT 许可证](https://github.com/Raindmore/Aemeath-skill/blob/main/LICENSE)，版权归 Raindmore 所有。本仓库的原创内容暂未指定开源许可证。

感谢《鸣潮》制作团队与整理公开文本的社区贡献者。绯雪相关人物及游戏设定归原权利方所有，本项目为非官方同人创作。
