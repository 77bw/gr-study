# 双轨制 Git 工作流设计

## 背景

- 个人独立开发，AI 主写代码
- 混合项目类型（实验 + 产品）
- Git 入门级用户

## 双轨制

### 实验轨（快速）

```
写代码 → /smart-commit → /git-quick（push）
```

直接在 main 上操作，适合学习、实验、demo 项目。

### 产品轨（安全）

```
/git-feature → 开发 → /smart-commit（多次）→ /git-pr → merge
```

用 feature 分支隔离开发，通过 PR 合并，适合正式项目。

## 命令清单

| 命令 | 用途 | 轨道 |
|------|------|------|
| `/smart-commit` | 分析 diff，自动生成 commit message 并提交 | 通用 |
| `/git-quick` | smart-commit + push 到当前分支 | 实验轨 |
| `/git-feature` | 从 main 创建 feature 分支 | 产品轨 |
| `/git-pr` | 推送分支 + 创建 GitHub PR | 产品轨 |
| `/git-sync` | 拉取远程最新代码 | 通用 |

## Commit Message 规范

格式：`类型: 简短说明`

类型：
- `feat`: 新功能
- `fix`: 修复
- `docs`: 文档
- `refactor`: 重构
- `chore`: 杂项

## 分支命名规范

- `feature/功能名`
- `fix/问题名`
