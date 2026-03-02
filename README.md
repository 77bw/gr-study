# gr-study

个人 Git 学习与实践项目，搭配 AI（Claude Code）实现高效的 Git 工作流。

## 项目目的

- 学习和实践 Git 核心操作
- 搭建一套适合「个人开发 + AI 协作」的 Git 工作流
- 记录 Git 学习笔记和最佳实践

## 工作流：双轨制

根据项目类型切换不同的 Git 流程：

### 实验轨（快速迭代）

适合学习、实验、demo 项目，直接在 main 分支操作。

```
改代码 → /smart-commit → /git-quick → 搞定
```

### 产品轨（安全可控）

适合正式功能开发，通过 feature 分支 + PR 合并。

```
/git-feature → 开发 → /smart-commit → /git-pr → merge
```

## 自定义命令

| 命令 | 用途 |
|------|------|
| `/smart-commit` | 分析 diff，自动生成规范 commit message 并提交 |
| `/git-quick` | 一键提交 + 推送到远程（实验轨） |
| `/git-feature` | 从 main 创建 feature 分支（产品轨） |
| `/git-pr` | 推送分支并创建 GitHub PR（产品轨） |
| `/git-sync` | 拉取远程最新代码 |

## Commit 规范

格式：`类型: 中文说明`

| 类型 | 用途 | 示例 |
|------|------|------|
| feat | 新功能 | `feat: 新增用户登录功能` |
| fix | 修复 | `fix: 修复首页加载异常` |
| docs | 文档 | `docs: 更新 README` |
| refactor | 重构 | `refactor: 重构数据处理逻辑` |
| chore | 杂项 | `chore: 更新依赖配置` |

## 项目结构

```
gr-study/
├── .claude/commands/    # Claude Code 自定义命令
├── docs/plans/          # 设计文档
├── CLAUDE.md            # 项目规范
├── git指导.md           # Git 学习笔记
└── README.md
```
