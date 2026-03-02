快速提交并推送（实验轨模式）：

1. 先执行 `/smart-commit` 的完整流程：
   - 分析所有变更
   - 自动生成规范 commit message
   - 执行 git add + commit

2. 然后自动执行 `git push origin` 推送到远程

3. 显示最终结果：提交了什么、推送到了哪个分支

这是实验项目的一键工作流：改完代码 → 运行此命令 → 搞定。
