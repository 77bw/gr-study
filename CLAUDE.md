# gr-study 项目规范

## Git 工作流：双轨制

### 实验轨（学习/实验项目）
- 直接在 main 分支开发
- 用 `/smart-commit` 提交，`/git-quick` 一键提交并推送

### 产品轨（正式功能）
- 用 `/git-feature` 创建 feature 分支
- 开发过程中用 `/smart-commit` 提交
- 完成后用 `/git-pr` 创建 PR 合并到 main

### Commit 规范
- 格式：`类型: 中文说明`
- 类型：feat / fix / docs / refactor / chore
- 示例：`feat: 新增用户登录功能`、`docs: 更新 Git 指导文档`

### 分支命名
- 新功能：`feature/功能名`
- 修复：`fix/问题名`
