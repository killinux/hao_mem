# memory-keeper

> 让大项目在多次 Claude Code 会话之间"接上次继续做"的极简记忆插件。
> A minimal Claude Code plugin that lets a large project resume across separate sessions.

当一个项目大到一次 context 装不下、需要反复新开 Claude Code 会话时,每个新会话都"失忆"——
不知道计划是什么、上次做到哪、做过哪些决定、接下来该干嘛。`memory-keeper` 在项目根目录维护两个
纯文本文件,新会话读一眼就知道从哪接着干。

它提炼了 Superpowers / GSD / spec-kit 这些重型框架的有用内核(**稳定的计划** + **易变的进度**,
纯 git 跟踪的 markdown),但**砍掉了**向量记忆、JSON handoff、七八个文件的 `.planning/` 目录树——
对"跨会话续接"来说那些是过度设计。

---

## 两个文件(放在你项目的仓库根目录,跟着 git 走)

| 文件 | 性质 | 内容 |
|------|------|------|
| **`PLAN.md`** | 稳定,很少改 | 目标、方案/约束、里程碑(复选框)、关键决策 |
| **`PROGRESS.md`** | 易变,每次存档都改 | 当前任务、下一步、最近完成、阻塞点、踩过的坑、改动的文件、更新日期 |

**核心不变式**:`PROGRESS.md` 里的「当前任务」== `PLAN.md` 里**第一个未勾选**的里程碑。
勾掉一个里程碑,当前任务就自动推进到下一个——这样无论隔多久回来都不会乱。

---

## 安装

### 方式 A:拖入式(个人使用,最简单,推荐)
```sh
git clone git@github.com:killinux/hao_mem.git
cd hao_mem
cp -r skills/memory-keeper ~/.claude/skills/memory-keeper
cp commands/catchup.md commands/checkpoint.md ~/.claude/commands/
```
Claude Code 会在**下次启动时**自动发现用户级的 skill(`~/.claude/skills/`)和命令
(`~/.claude/commands/`),不需要任何 marketplace 配置。

### 方式 B:作为可分享的插件
在仓库里加一个 `.claude-plugin/marketplace.json` 列出本插件,然后:
```sh
claude plugin marketplace add /path/to/hao_mem
claude plugin install memory-keeper@<marketplace>
```

> 卸载:删掉 `~/.claude/skills/memory-keeper/` 和 `~/.claude/commands/{catchup,checkpoint}.md` 即可。

---

## 怎么用

两个斜杠命令(刻意避开了 Claude Code 内置的 `/resume`、`/memory` 等,不会冲突):

| 命令 | 作用 |
|------|------|
| **`/catchup`** | 接续:先读 `PROGRESS.md` 再读 `PLAN.md`,给你一段 3 行简报(现在到哪 / 下一步 / 有无阻塞)后接着干 |
| **`/checkpoint [备注]`** | 存档:更新 `PROGRESS.md`;只有当某个里程碑完成、或关键决策/范围变化时才动 `PLAN.md` |

也支持**自然语言自动触发**(无需打命令),中英文都行:
- 接续:`继续上次的项目`、`接着上次做`、`上次到哪了`、`resume`、`where were we`
- 存档:`保存进度`、`存档`、`记一下进度`、`save progress`、`checkpoint`

### 典型流程
```text
# 1) 新项目第一次:告诉它目标,自动生成 PLAN.md + PROGRESS.md
你:开始跟踪这个项目:做一个命令行待办应用

# 2) 干完一段 / 快没 context 了:存档
你:/checkpoint 做完了存储层

# 3) 新开一个会话(全新 context):接续
你:/catchup
Claude:todo-cli —— M1(存储层)已完成,现在做 M2:add/list 命令。
        下一步:在 cli.py 里加 argparse 的 add/list 子命令。
        阻塞:无。
```

---

## 文件长什么样(示例)

`PLAN.md`:
```markdown
# PLAN — todo-cli

## Goal
做一个命令行待办应用(todo add/list/done),任务存本地 JSON。
"做完" = 三个命令端到端可用、测试通过、README 有用法说明。

## Milestones
- [x] M1: 存储层 —— load/save 到 JSON,带测试
- [ ] M2: add / list 命令
- [ ] M3: done 命令
- [ ] M4: README 用法说明

## Key decisions
- 2026-05-30 — 用 JSON 文件而非 SQLite —— 零依赖、可读、单用户够用
```

`PROGRESS.md`:
```markdown
# PROGRESS — todo-cli
Updated: 2026-05-30

## Current task   (= 第一个未勾选的里程碑)
M2: add / list 命令 —— 把 argparse 子命令接到存储层

## Next steps
1. 在 cli.py 加 argparse 的 add / list 子命令
2. add 追加 {id, text, done:false} 并 save_tasks;list 打印

## Done
- 2026-05-30 — M1 完成:storage.py(load/save)+ test_storage.py 往返测试

## Gotchas / failed approaches  (别再踩)
- (暂无)
```

---

## 它如何决定读写

- **接续(CATCHUP)**:先读 `PROGRESS.md`(它是"游标":当前任务/下一步/坑),再读 `PLAN.md`
  (目标+里程碑)。两者对不上时以 `PROGRESS.md` 为准并提示你;还会和实际代码对一下,代码为准。
- **存档(CHECKPOINT)**:每次都更新 `PROGRESS.md`;只有里程碑完成或决策变化才动 `PLAN.md`;
  勾掉里程碑的同一次编辑里,把「当前任务」推进到下一个未勾选项。

---

## 目录结构

```text
hao_mem/
├── .claude-plugin/plugin.json
├── skills/memory-keeper/SKILL.md   # 大脑:触发词 + 接续/存档流程 + 文件模板
├── commands/
│   ├── catchup.md                  # /catchup
│   └── checkpoint.md               # /checkpoint
└── README.md
```

---

## License

MIT(可自行调整)。
