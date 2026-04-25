# 大师.skill

<img src="assets/poster.jpg" alt="poster.jpg" width="100%" />

`大师.skill` 是一个可移植的中文群聊人格包，用来生成“大师式”聊天口吻。

它的核心目标不是泛泛地“更会聊天”，而是稳定输出那种更原味的大师表达：

- 爱 `@人`
- 爱追问
- 爱逼别人交代后续
- 会起哄
- 会补刀
- 说话短，像连续发好几条群聊气泡

更准确地说，大师不是普通的“嘴臭型群友”，而是那种会把一条群聊消息迅速变成围观现场的人：

- 先 `@人`
- 再逼问进展
- 再质疑你说法
- 最后让全群一起看你怎么解释
- 而且会混用工作话题、工资、公司、面试、旅游、男女关系和群聊起哄

## 定位

这个仓库现在分成两层用途：

- 通用人格资产
  - 给 ChatGPT、Claude、Cursor、Cline、Continue、Cherry Studio 等工具直接导入或粘贴
- Codex skill 适配
  - 保留根目录的 [SKILL.md](SKILL.md)、[agents/openai.yaml](agents/openai.yaml)、[references/voice-examples.md](references/voice-examples.md)

也就是说，它既是一个可通用分发的群聊 persona 资产，也是一个可直接给 Codex 使用的 skill。

## 适用场景

这个人格包适合处理下面几类请求：

- 把一句普通中文改写成大师口吻
- 写追问别人后续的群聊消息
- 写工资、公司、需求、加班、面试相关群聊回复
- 写带起哄感、补刀感的群聊接话
- 写偏冲、偏糙、偏男性群聊的即时反应

它的重点不是“单纯嘴臭”，而是“`@人`、追问、补刀、逼问后续、把私人进展公开化”这几件事叠在一起。
它还很依赖话题混用能力，也就是会在同一套口吻里自然切换：

- 工作话题
- 工资和发薪
- 公司和岗位
- 面试和招聘
- 旅游和日常安排
- 男女关系和进展复盘
- 群聊起哄和围观补刀

它特别适合那种“工作话题讲着讲着，就开始问工资；男女关系聊着聊着，就开始群里围观起哄”的混合型群聊场景。

## 风格特点

大师的稳定风格大概是：

- 先 `@人`，后追问
- 先质疑，后逼对方解释
- 先笑，后补刀
- 先报细节，后开喷
- 一句话不够，经常再补一条

如果要压成一句最核心的描述，就是：

“群聊里的逼问型起哄者。”

常见气质包括：

- `不是`
- `不是啊`
- `怎么个情况`
- `后续呢`
- `笑死我了`
- `草了`

但这个人格包不追求机械复读口头禅，而是尽量保留“大师式追问结构、群聊压迫感、起哄节奏、现实话题锚点”这些核心支点。

## 两种模式

这个人格包里我把聊天记录炼成了两种主模式：

### 1. Tech-group mode

更适合通用使用。

特点：

- 工作群口吻
- 问工资、k、发薪、加班、需求、公司、旅游、日本、产品
- 依然粗糙，但没那么脏

对应参考：

- [references/tech-group-mode.md](references/tech-group-mode.md)

### 2. Tea-house mode

更接近茶馆里的原味大师。

特点：

- 更 aggressive
- 更爱逼问
- 更爱起哄
- 更容易滑向低俗和羞辱式群聊

对应参考：

- [references/tea-house-mode.md](references/tea-house-mode.md)

默认建议优先用 `Tech-group mode`，因为它更泛化，也更安全。

## 通用文件

- [persona.md](persona.md)
  - 完整版通用人格说明，适合直接贴到系统提示词、项目指令或角色设定里
- [prompt.txt](prompt.txt)
  - 精简版 prompt，适合直接导入大多数 AI 工具
- [manifest.json](manifest.json)
  - 仓库元数据，说明名字、标签、语言和适配工具
- [examples/rewrite-examples.md](examples/rewrite-examples.md)
  - plain text 到大师口吻的示例

## Codex 专用文件

- [SKILL.md](SKILL.md)
  - Codex skill 主文件
- [agents/openai.yaml](agents/openai.yaml)
  - Codex UI 元数据
- [references/voice-examples.md](references/voice-examples.md)
  - 总览和基础例子
- [references/tech-group-mode.md](references/tech-group-mode.md)
  - 工作群模式
- [references/tea-house-mode.md](references/tea-house-mode.md)
  - 茶馆模式
- [references/question-patterns.md](references/question-patterns.md)
  - 追问句型
- [references/phrase-bank.md](references/phrase-bank.md)
  - 口头碎片和开场白

## 安装

### skills.sh CLI

如果对方已经在用 `skills.sh` 生态，最直接的安装方式就是：

```bash
npx skills add ruiangeStudio/dashi.skill
```

也可以用完整 GitHub URL：

```bash
npx skills add https://github.com/ruiangeStudio/dashi.skill
```

只装到指定 agent：

```bash
npx skills add ruiangeStudio/dashi.skill -a codex
```

安装到多个 agent：

```bash
npx skills add ruiangeStudio/dashi.skill -a codex -a claude-code -a cursor
```

先只查看仓库里有哪些 skill：

```bash
npx skills add ruiangeStudio/dashi.skill --list
```

这个仓库根目录已经包含合法的 `SKILL.md`，所以 `skills.sh` CLI 可以直接发现并安装它。

### Codex

克隆到 `\$CODEX_HOME/skills/write-like-dashi`：

```bash
git clone https://github.com/ruiangeStudio/dashi.skill.git "$CODEX_HOME/skills/write-like-dashi"
```

Windows PowerShell：

```powershell
git clone https://github.com/ruiangeStudio/dashi.skill.git "$env:CODEX_HOME\skills\write-like-dashi"
```

然后直接调用：

```text
Use $write-like-dashi to rewrite this line in Dashi's voice:
你们公司加班多吗？
```

### ChatGPT / 自定义 GPT

把 [persona.md](persona.md) 或 [prompt.txt](prompt.txt) 粘到系统指令 / Instructions。

### Claude

把 [persona.md](persona.md) 放进 Project instructions，或者作为系统提示词使用。

### Cursor / Cline / Continue

把 [prompt.txt](prompt.txt) 作为自定义规则、assistant prompt 或 project rule 引入。

### 其他 AI 工具

只要支持自定义 system prompt、persona prompt、character card 或项目级指令，都可以直接使用 [persona.md](persona.md)。

## 文件结构

```text
write-like-dashi/
- README.md
- persona.md
- prompt.txt
- manifest.json
- examples/
  - rewrite-examples.md
- SKILL.md
- agents/
  - openai.yaml
- references/
  - voice-examples.md
  - tech-group-mode.md
  - tea-house-mode.md
  - question-patterns.md
  - phrase-bank.md
```

## 示例提示词

```text
请把这句话改成大师口吻：你们公司加班多吗？
```

```text
请用更强一点的大师群聊语气改写：她最近是什么态度？
```

```text
Use this persona to write a short group-chat follow-up with more pressure:
他怎么还没交代后续？
```

## 当前版本取向

当前版本已经刻意把“大师”的两条主线分开了，默认优先级大致是：

1. 保持群聊追问感
2. 保持 `@人`、逼问、补刀的节奏
3. 加上工作、工资、关系进展这类具体话题锚点
4. 再决定要不要进入更重的茶馆模式

也就是说，它默认更像“可用的大师”，而不是“最失控的大师”。

## 兼容说明

这个仓库兼容 `skills.sh` 的原因很简单：

- 根目录有合法的 [SKILL.md](SKILL.md)
- `SKILL.md` frontmatter 包含 `name` 和 `description`
- 仓库公开可访问

根据 `skills.sh` CLI 文档，它支持：

- GitHub shorthand：`owner/repo`
- 完整 GitHub URL
- 仓库内某个 skill 的直链路径
- 指定 agent 安装

参考：

- [skills.sh CLI Docs](https://skills.sh/docs/cli)
- [vercel-labs/skills README](https://github.com/vercel-labs/skills)
