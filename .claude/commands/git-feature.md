创建新的 feature 分支（产品轨模式）：

请问用户要开发什么功能，然后：

1. 确保当前在 main 分支上：`git checkout main`
2. 拉取最新代码：`git pull origin main`
3. 根据用户描述的功能，创建分支，命名规范：
   - 新功能：`feature/功能名`（用英文短横线连接，如 `feature/user-login`）
   - 修复：`fix/问题名`（如 `fix/login-error`）
4. 切换到新分支：`git checkout -b 分支名`
5. 告诉用户：当前已在新分支上，可以开始开发

提示用户：
- 开发过程中用 `/smart-commit` 提交代码
- 开发完成后用 `/git-pr` 创建 PR
