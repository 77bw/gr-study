推送当前分支并创建 GitHub Pull Request（产品轨模式）：

1. 检查当前分支，确认不在 main 上（如果在 main 上，提醒用户这是产品轨命令，应该在 feature 分支上使用）

2. 推送当前分支到远程：
   ```
   git push -u origin 当前分支名
   ```

3. 使用 `gh pr create` 创建 PR：
   - 分析当前分支所有 commit（`git log main..HEAD`）
   - 自动生成 PR 标题和描述
   - 目标分支：main
   - PR 描述格式：
     ```
     ## 改动说明
     - 具体改了什么（根据 commit 分析）

     ## 测试
     - [ ] 需要验证的点
     ```

4. 返回 PR 的 URL 给用户

注意：如果 `gh` 命令不可用，改为提示用户手动到 GitHub 网页创建 PR，并给出仓库链接。
