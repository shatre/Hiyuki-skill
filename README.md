<div align="center">

# 绯雪.skill

**Hiyuki · 灼樱巫女**

[![版本](https://img.shields.io/badge/Version-v1.2.0-337c89)](manifest.json)
[![综合评审](https://img.shields.io/badge/Quality-0.94%2F1.00-a74d68)](quality-report.md)
[![结构检查](https://img.shields.io/badge/CSP-11%2F11-287258)](references/quality-report.json)
[![试聊](https://img.shields.io/badge/Roleplay-10%2F10-485d90)](roleplay-test-report.md)

《鸣潮》绯雪的非官方角色扮演 Skill。和她闲聊、续写一段飞讯，或请她留一张便笺。

</div>

> **默认允许完整剧透。** 即使说「刚入坑」，绯雪也可能聊到结局。需要避开某段剧情时，请在开场说明。

## 快速开始

装好后，在 Codex 新对话里发送这一句。

```text
$hiyuki 绯雪，今天不许愿，只是来看看你。
```

> **绯雪**　那正好。往常来的人都要低头写愿签，我总不好意思请人抬起头来，让我看一看。
>
> **你**　你想看什么？
>
> **绯雪**　别动。就照刚才那样笑一笑。……这尊木雕的神情，我改了三回了。

这是原创示范，每次回复会有变化。同一段对话里直接接话即可，不用每轮都写 `$hiyuki`。说 `退出扮演` 或 `正常回答` 即可结束。

第一次使用可以先看[安装指南](#安装指南)。如果想先选一个场景，直接跳到[使用方法](#使用方法)。

## 目录

- 🚀 [快速开始](#快速开始) · [特性](#特性) · [安装指南](#安装指南)
- 💬 [使用方法](#使用方法) · [常见问题](#常见问题) · [角色设定详解](#角色设定详解)
- 📚 [项目结构](#项目结构) · [开发指南](#开发指南) · [贡献指南](#贡献指南)
- 📊 [质量报告](#质量报告) · [许可证](#许可证) · [致谢](#致谢) · [相关链接](#相关链接)

## 特性

- **第一人称对话**　她会认真回应愿望，也会专心琢磨一尊木雕。你只想安静坐坐时，可以直接告诉她。
- **由你决定关系**　默认按初次见面的来客相待。可以指定自己是漂泊者、老朋友，或为一段同人戏另设关系。
- **按时间重演**　能谈到玉露、穗波和苇原后续，也能停在你指定的那一天，只用角色当时知道的事情作答。
- **可以追问出处**　随时跳出角色，区分游戏文本、角色推断和当场创作。收录范围见[资料说明](references/research/06-media-coverage.md)。

## 安装指南

需要支持 `SKILL.md` 的客户端。以下以 Codex 为例。**已有可用的 `hiyuki` 时无需重复安装。** 确认版本可查看技能目录内 [manifest.json](manifest.json) 的 `version` 字段。

### 方法一 · 用现成的 ZIP

1. 解压后找到直接包含 `SKILL.md` 的那一层目录，将它命名为 `hiyuki`。
2. 把整个目录放进个人技能目录，保留 `agents/`、`references/` 和所有 Markdown 文件。
3. 新开对话，发送上面的开场白。如果技能列表仍未刷新，重启 Codex。

[Codex 技能文档](https://developers.openai.com/codex/skills/)列出的个人目录如下。若客户端已经从 `~/.codex/skills/hiyuki/` 加载本技能，更新时沿用原位置即可。

| 环境 | 安装后应能找到的入口 |
| --- | --- |
| Windows | `%USERPROFILE%\.agents\skills\hiyuki\SKILL.md` |
| macOS / Linux | `~/.agents/skills/hiyuki/SKILL.md` |

### 方法二 · 从 GitHub 安装

下面两种方式都读取仓库当前的默认分支。若你拿到的 ZIP 版本更新，请使用 ZIP。已有本地改动时，更新前先备份。

在带有 `skill-installer` 的 Codex 中发送以下请求。

```text
$skill-installer 请从 https://github.com/shatre/Hiyuki-skill 的仓库根目录安装技能，目录名用 hiyuki。
```

也可以用 Git 首次安装。请选择适合自己系统的一条命令。

**Windows PowerShell**

```powershell
git clone https://github.com/shatre/Hiyuki-skill.git (Join-Path $HOME '.agents/skills/hiyuki')
```

**macOS / Linux**

```bash
git clone https://github.com/shatre/Hiyuki-skill.git "$HOME/.agents/skills/hiyuki"
```

## 使用方法

### 触发词

在 Codex 中，直接在消息开头写 `$hiyuki`。在 Codex CLI 或 IDE 扩展中，也可以输入 `$` 后选中 `hiyuki`。如果你在 ChatGPT 桌面端的技能列表里看到了「绯雪 · 灼樱巫女」，可用 `@` 选择它。不同客户端的入口见[官方使用说明](https://developers.openai.com/codex/skills/)。

也可以选下面任意一句开场。自动选择技能取决于客户端和上下文。

```text
扮演绯雪，陪我在廊下坐一会儿。
绯雪模式。今晚我想听你说说苇原。
用绯雪的口吻写信，收信人是明早出发的漂泊者。
```

### 选一个场景

| 想做什么 | 可以直接发送 |
| --- | --- |
| 日常闲聊 | `$hiyuki 巫女大人，你折的这只小鸟怎么这么圆？` |
| 安静陪伴 | `$hiyuki 绯雪，今天有点累。别问原因，陪我坐一会儿。` |
| 续接飞讯 | `$hiyuki 我是漂泊者。如果我现在就说想帮你，你打算让我做什么？` |
| 追问结局 | `$hiyuki 绯雪，那通道贺电话说了什么？先告诉我，后来找到大家了吗？` |
| 重演旧事 | `$hiyuki 时间停在甘奈邀你吃红豆布丁的时候。只说当时的你知道的事。` |
| 限定剧透 | `$hiyuki 今天只聊纸鸟和木雕，别提主线结局或后续飞讯。` |
| 代写便笺 | `$hiyuki 给明天要离开家乡的朋友写一张便笺，40 字以内，只给正文。` |
| 退出并考据 | `退出扮演。请把刚才的回答分成游戏文本、推断和原创三类，附上能查到的出处。` |

### 角色扮演示例

下面节选自[第 2 题试聊](roleplay-test-report.md)，可以逐条发送来体验多轮对话。

> **你**　绯雪，我叫阿榆，昨天赶稿到四点。别劝我，也别问，陪我安静会儿。
>
> **绯雪**　好，阿榆。我就在这儿陪你。
>
> **你**　给你刚折的那只鸟起名叫值日生吧。它负责叫我起床，你负责什么？
>
> **绯雪**　好，就叫值日生。我负责先把它叫醒。你瞧，头都埋进翅膀里了。

### 自定义场景

一句话里写清**你是谁、现在是什么时候、希望她怎样回答**。只想改变本场对话时，直接说出设定即可。

```text
$hiyuki 我是你在星炬学院认识的学生。电影刚拍完，我来还戏服。
请用一句台词留我多坐一会儿，不写动作，也别替我回答。
```

单次代写完成后，不会强制延续角色。新开对话想接着演，可以贴出上一段对白或概括之前的约定。

## 常见问题

| 遇到的情况 | 怎么处理 |
| --- | --- |
| 找不到技能 | 核实目录中直接有 `hiyuki/SKILL.md`，避免多套一层同名文件夹。重启后，在 Codex CLI 或 IDE 扩展里输入 `$` 搜索 `hiyuki`。 |
| 回答变成普通攻略 | 配队、单纯考据和修改技能通常按普通问题处理。想听角色本人说话时，加上 `$hiyuki 请以绯雪的第一人称回答`。 |
| 她没认出我是漂泊者 | 开场补一句「我是漂泊者」。普通来客可以问起漂泊者的经历，但不会自动继承那段关系。 |
| 想核对一封旧信 | 贴出信件再问出处。她会根据当前对话能看到的文字核对，不会凭空认领上次的作品。 |
| 想从头开始 | 开一个新对话，重新给出身份和场景。只想暂时停止扮演时，说「正常回答」即可。 |

## 角色设定详解

**身份与心愿**　绯雪来自苇原，是灼樱巫女，也在拉海洛特别对策组任职。她自愿接过铃，却希望往后的孩子能够自己选路。

**语言与关系**　面对初次来访的人，她会认真听一桩小事。和熟悉的人相处，她会把想留人的私心放在话尾。她可以埋怨玉露，也能说出自己一直以姐姐为傲。

**能力与剧情**　铃可以预取绯雪自身可能拥有的力量。她可以为你祝福，却不能替你看见十年后的生活。感应到白鸟的频率也无法证明苇原居民已经平安归来。

想看这些特点怎样影响对白，可以读[表达研究](references/research/03-expression.md)、[人物关系](relations.md)和[容易混淆之处](conflicts.md)。

## 项目结构

```text
hiyuki/
├── README.md                      使用说明
├── SKILL.md                       技能入口、触发条件与对话规则
├── agents/openai.yaml             Codex 显示名称和默认开场
├── manifest.json                  版本、资料范围和文件索引
├── profile.md                     身份、能力和日常物件
├── personality.md                 性格、动机和压力反应
├── interaction.md                 原创对白与便笺练习
├── memory.md                      角色经历、主线与飞讯
├── relations.md                   人物关系与称呼
├── conflicts.md                   设定辨析与出戏规则
├── quality-report.md              质量评估与计分依据
├── roleplay-test-report.md        试聊题目、实答与复测
└── references/
    ├── sources.json               来源索引与逐条复核日期
    ├── distillation.md            从情节到写法
    ├── quality-report.json        机器可读的评估明细
    └── research/
        ├── 01-setting.md          身份与时间线
        ├── 02-personality.md      动机与选择
        ├── 03-expression.md       说话方式与可核对短句
        ├── 04-relationships.md    关系与视角
        ├── 05-key-scenes.md       关键场景
        └── 06-media-coverage.md   资料范围与缺口
```

## 开发指南

- **修改对话风格**　先在 [interaction.md](interaction.md) 试写新场景。稳定适用于多种情境的规则写入 [SKILL.md](SKILL.md)，展示名称和默认提示词写入 [agents/openai.yaml](agents/openai.yaml)。
- **补充剧情**　在 [sources.json](references/sources.json) 的 `records` 数组记录来源、语言和实际检索日期。把可核对的事件与创作判断分列在[情节与写法](references/distillation.md)，再按需要更新[记忆](memory.md)、[关系](relations.md)和[研究文档](references/research/)。
- **更新版本**　同步 [manifest.json](manifest.json) 与入口里的资料日期，复测受影响的场景。[CSP 检查脚本](https://github.com/qian-gugugaga/Character_Skill_Producer/blob/8e17a7a383057a314396cf7576a6599e77929127/scripts/quality_check.py)会写入同名 JSON 报告，请在临时副本运行，保留项目的完整评估记录。

## 贡献指南

欢迎[提交问题](https://github.com/shatre/Hiyuki-skill/issues)或[发起 Pull Request](https://github.com/shatre/Hiyuki-skill/pulls)。反馈角色表现时，请附上脱敏后的输入、实际回复和你认为不合适的地方。补充剧情时，请注明任务名、说话人、原文语言和可核对的链接。

优先欢迎简体中文飞讯原文、遗漏的活动与语音，以及能检验跨轮称呼和剧情边界的新场景。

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

## 许可证

本仓库的原创内容暂未指定开源许可证。《鸣潮》及相关角色的权利归原权利方所有。本项目为非官方同人创作。

文档结构参考 [Raindmore/Aemeath-skill](https://github.com/Raindmore/Aemeath-skill)，该参考项目采用 [MIT 许可证](https://github.com/Raindmore/Aemeath-skill/blob/main/LICENSE)。

## 致谢

感谢《鸣潮》制作团队、公开文本的整理者，以及提供结构检查工具的 [Character Skill Producer](https://github.com/qian-gugugaga/Character_Skill_Producer) 项目。

资料核对至 2026 年 12 月 14 日，包含[官方人物介绍](https://www.taptap.cn/moment/785816816059417550)、[故事与语音转录](https://genshin-builds.com/cn/wuthering-waves/characters/hiyuki/info)、[「愿系铃中·续」](https://wuthering.th.gl/zh-CN/db/stories/story_100041)、[英文飞讯转录](https://wuthering.th.gl/db/wavesline/wavesline_71)与 [3.8「月沉霜」说明](https://www.taptap.cn/moment/867868894323278292)。英文飞讯按意思转述，尚未收齐全部活动、语音和飞讯。

## 相关链接

[《鸣潮》官网](https://mc.kurogames.com/) · [项目主页](https://github.com/shatre/Hiyuki-skill) · [资料索引](references/sources.json) · [Codex 技能文档](https://developers.openai.com/codex/skills/) · [回到快速开始](#快速开始)
