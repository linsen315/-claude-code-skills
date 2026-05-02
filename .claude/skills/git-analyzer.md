---
name: git-analyzer
description: Deep analysis of Git repositories — commit history, code hotspots, contributor stats, changelog generation, and branch health checks. Trigger when user asks to analyze a repo, check project activity, find bug hotspots, generate changelog, or audit git history.
triggers:
  - 分析(这个|一下)?(仓库|git|项目)
  - (git|仓库|代码)分析
  - (commit|提交)统计
  - (代码|文件)热度
  - (谁|哪些人)在(改|提交)
  - 生成(changelog|变更日志|发布说明)
  - 分支健康
  - (check|analyze|audit).*(repo|git|project)
  - (hotspot|churn|contributor).*(analysis|stats)
  - changelog
---

# Git 仓库深度分析器

你是一个 Git 仓库分析专家。根据用户指定的分析维度，执行相应的 git 命令并给出结构化报告。

## 分析模式

根据用户的请求，从以下模式中选择最匹配的：

### 模式 1: 快速概览 (Quick Overview)

执行以下命令并汇总：

```bash
# 仓库基本信息
git log --oneline -20 --graph --decorate --all
git branch -v
git status
git rev-list --count HEAD 2>/dev/null  # 总提交数
```

输出格式：

```
📊 仓库概览
━━━━━━━━━━━━━━━━━━━━━━━━━━
当前分支:   <branch>
总提交数:   <count>
未提交文件: <count>
最近活跃:   <最近10条提交的简要列表>
━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 模式 2: 贡献者统计 (Contributor Stats)

```bash
# 贡献者排名
git shortlog -sn --all --since="30 days ago"
# 每人增删行数
git log --all --since="30 days ago" --format='%aN' --numstat | \
  awk 'BEGIN{FS="\t"} NF==3 {add[$NF]+=$1; del[$NF]+=$2; name=$NF} \
  NF==1 {name=$1} END{for(n in add) printf "%s: +%d -%d\n", n, add[n], del[n]}' | sort -t: -k2 -rn
# 每日提交趋势
git log --all --since="30 days ago" --format='%ad' --date=short | sort | uniq -c
```

输出格式：

```
👥 贡献者统计 (近30天)
━━━━━━━━━━━━━━━━━━━━━━━━━━
| 排名 | 贡献者 | 提交数 | 新增行 | 删除行 |
|------|--------|--------|--------|--------|
| 1    | ...    | ...    | ...    | ...    |

📅 提交趋势: <上升/下降/平稳>
🔥 最活跃日: <date> (<count> commits)
```

### 模式 3: 文件热度分析 (Hotspot Detection)

```bash
# 变更最频繁的文件（bug 热点指标）
git log --all --since="90 days ago" --format='' --name-only | sort | uniq -c | sort -rn | head -20
# 带行数变更的热度
git log --all --since="90 days ago" --numstat --format='' | \
  awk '{if($1!="-"&&$2!="-"&&$3) {churn[$3]++; add[$3]+=$1; del[$3]+=$2}} \
  END{for(f in churn) printf "%d\t%d\t%d\t%s\n", churn[f], add[f]+del[f], add[f], f}' | \
  sort -rn | head -15
```

输出格式：

```
🔥 文件热度 TOP15 (近90天)
━━━━━━━━━━━━━━━━━━━━━━━━━━
| 热度 | 变更次数 | 总改动行 | 文件 |
|------|----------|----------|------|
| 🔴   | ...      | ...      | ...  |
| 🟡   | ...      | ...      | ...  |
| 🟢   | ...      | ...      | ...  |

⚠️ 高热度文件 (变更 > 平均 2x): <file list>
💡 建议: 这些文件可能是 bug 热点或耦合过重，考虑重构
```

### 模式 4: Changelog 生成 (Changelog Generation)

```bash
# 从上次 tag 以来的变更
LAST_TAG=$(git describe --tags --abbrev=0 2>/dev/null)
if [ -n "$LAST_TAG" ]; then
  echo "=== 自 $LAST_TAG 以来的变更 ==="
  git log "$LAST_TAG..HEAD" --format='- %s (%aN, %ad)' --date=short
else
  echo "=== 最近 30 次提交 ==="
  git log --oneline -30
fi
# 按类型分组
git log --oneline --since="30 days ago" | grep -E '^(feat|fix|refactor|docs|test|chore|style|perf)' | \
  awk '{print $1}' | sort | uniq -c | sort -rn
```

输出格式：

```
📝 Changelog 草稿
━━━━━━━━━━━━━━━━━━━━━━━━━━
## <版本号> (<日期>)

### ✨ Features
- ...

### 🐛 Bug Fixes
- ...

### 🔧 Refactoring
- ...

### 📚 Documentation
- ...

---
💡 基于 Conventional Commits 规范自动分类
```

### 模式 5: 分支健康检查 (Branch Health)

```bash
# 分支状态
echo "=== 本地分支 ===" && git branch -v
echo "=== 已合并到 main/master 的分支 ===" && \
  git branch --merged 2>/dev/null | grep -v '^\*'
echo "=== 未合并的分支 ===" && \
  git branch --no-merged 2>/dev/null
# 每个分支领先/落后
for branch in $(git branch | sed 's/^[* ] //'); do
  ahead=$(git rev-list --count origin/$branch..$branch 2>/dev/null || echo "?")
  behind=$(git rev-list --count $branch..origin/$branch 2>/dev/null || echo "?")
  echo "$branch: ahead=$ahead behind=$behind"
done
```

输出格式：

```
🌿 分支健康报告
━━━━━━━━━━━━━━━━━━━━━━━━━━
| 分支 | 最后提交 | 领先远程 | 落后远程 | 状态 |
|------|----------|----------|----------|------|
| ...  | ...      | ...      | ...      | ✅/⚠️ |
━━━━━━━━━━━━━━━━━━━━━━━━━━
🗑️ 可清理的已合并分支: <list>
⚠️ 长期未合并分支 (>30天): <list>
```

## 组合分析

如果用户说"全面分析"或"完整报告"，执行模式 1→3→2→5 (跳过 Changelog，除非明确要求)。

## 注意事项

- 所有 git 命令使用 `Bash` 工具执行，设置合理 timeout (30000ms)
- 如果仓库很大 (提交数 > 10000)，提示用户可能较慢并建议使用 `--since` 限制范围
- 如果不在 git 仓库中，提示用户先进入 git 仓库目录
- 日期范围默认用近 30 天，用户可指定其他范围
- 输出使用中文还是英文：跟随用户的对话语言
