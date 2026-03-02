分析当前所有代码变更（git diff 和 untracked files），然后：

1. 运行 `git status` 查看所有改动
2. 运行 `git diff` 查看具体变更内容（已追踪文件）
3. 查看新增的未追踪文件内容
4. 根据变更内容，自动生成规范的 commit message，格式为：

   ```
   类型: 简短说明
   ```

   类型选择：
   - `feat`: 新增功能
   - `fix`: 修复 bug
   - `docs`: 文档变更
   - `refactor`: 代码重构
   - `chore`: 杂项（配置、依赖等）

5. 将所有变更 `git add .` 并执行 `git commit`
6. 显示提交结果

注意：
- commit message 用中文描述具体改动
- 如果变更涉及多个方面，用最主要的类型
- 不要 push，只做本地提交
