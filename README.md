# llm-wiki-cc

一个用于 Claude Code 的 skill，帮助你借助大语言模型（LLM）构建和维护个人复利式知识库。

本项目改编自 Astro-Han 的 [karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki)，并在此基础上引入了 Git 原生集成与增量 lint 机制。

## 灵感来源

这个工作流受 [Andrej Karpathy](https://karpathy.ai/) 提出的 **LLM 驱动个人 Wiki** 理念启发：让 LLM 负责写作和维护，人类负责阅读和提问。

核心洞察很简单：与其把每次对话都当作一次性检索（即 "RAG 陷阱"），不如让 LLM 将原始资料**编译**成相互关联的文章，随着时间推移越来越丰富。Wiki 由此成为一个持久、复利的知识资产。

> "The LLM writes and maintains the wiki; the human reads and asks questions."
> — Andrej Karpathy

## 安装

将本仓库复制到 Claude Code 的 skills 目录即可：

```bash
# 全局安装（所有项目可用）
mkdir -p ~/.claude/skills
cp -r llm-wiki-cc ~/.claude/skills/

# 项目本地安装（通过 git 共享给团队）
mkdir -p .claude/skills
cp -r llm-wiki-cc .claude/skills/
```

## 这个 Skill 能做什么

`llm-wiki-cc` 为管理两个目录提供了一套结构化工作流：

- **`raw/`** — 不可变的原始资料。你可以把文章、论文或转录稿丢进去。LLM 只读、不改。
- **`wiki/`** — 编译后的知识文章、交叉引用、目录索引和操作日志。LLM 拥有这一层。

借助这个 skill，Claude Code 可以帮你：

1. **Ingest（摄入）**：将新来源写入 `raw/`，并编译到 `wiki/` 文章中
2. **Query（查询）**：基于你的 wiki 内容综合回答，并附带来源引用
3. **Lint（检查）**：扫描失效链接、缺失交叉引用、孤立页面和事实矛盾

## 架构

```
project-root/
├── raw/
│   └── <topic>/
│       └── YYYY-MM-DD-source-slug.md
├── wiki/
│   ├── index.md          # 全局文章索引
│   ├── log.md            # 只追加的操作日志
│   └── <topic>/
│       └── article.md
└── .last-lint-commit     # 用于增量 lint 的 git 标记文件
```

### 核心特性

- **原生 Git 集成**：每次 ingest、archive 和 lint 都会自动提交，完整记录知识库的演进历史。
- **增量 Lint**：通过 `.last-lint-commit` 标记上次 lint 的 commit，优先只检查期间的变更内容。
- **交叉引用**：文章之间通过 `See Also` 相互链接，形成可浏览的知识图谱。
- **冲突标注**：当新资料与现有文章矛盾时，LLM 会标注分歧并注明来源。

## 快速开始

1. 将该 skill 安装到你的 Claude Code skills 目录。
2. 在项目根目录启动会话，然后说：
   > "把这篇文章加到我的 wiki 里。"
3. Claude 会初始化 `raw/` 和 `wiki/`，摄入来源，编译文章，更新索引，提交变更，并记录日志。
4. 之后你可以随时问：
   > "关于 X 我知道些什么？"
   > "帮我 lint 一下 wiki。"

## 模板

`references/` 文件夹中包含以下模板：

- `raw-template.md` — 原始资料文件格式
- `article-template.md` — 编译后 wiki 文章格式
- `archive-template.md` — 查询归档页面格式
- `index-template.md` — 全局索引格式

## 许可证

MIT © Jesse Chen
