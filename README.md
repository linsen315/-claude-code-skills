# Dev Toolkit

为 Claude Code 打造的开箱即用技能包。

## 安装

### 项目级（推荐）

将 `.claude/` 目录复制到你的项目根目录：

```bash
cp -r .claude /path/to/your-project/
```

`cd` 进该项目后，Claude Code 自动加载技能。

### 全局可用

```bash
cp .claude/skills/* ~/.claude/skills/
```

## 已有技能

### git-analyzer — Git 仓库深度分析器

不用记任何 git 命令，用大白话就能分析仓库。

| 你说的话 | 它做的事 |
|----------|----------|
| "分析这个仓库" | 分支状态、最近提交、未提交文件一览 |
| "谁在提交代码" | 贡献者排名、增删行数、每日提交趋势 |
| "找出热点文件" | 变更最频繁的 TOP15 文件，识别 bug 热点 |
| "生成 changelog" | 按 feat/fix/refactor 自动分类的变更日志 |
| "检查分支健康" | 哪些分支可清理、哪些落后远程 |
| "全面分析仓库" | 一次性跑完以上所有模式 |

## 目录结构

```
.
├── README.md
├── CLAUDE.md
└── .claude/
    └── skills/
        └── git-analyzer.md    # Git 分析器技能定义
```

## 自己加技能

在 `.claude/skills/` 下新建 `.md` 文件，格式如下：

```markdown
---
name: my-skill
description: 一句话描述这个技能做什么
triggers:
  - 触发词1
  - 触发词2
---

# 技能标题

你是xxx专家。根据用户请求执行以下操作...
```

技能会在对话中自动匹配触发词激活，不需要手动调用。
