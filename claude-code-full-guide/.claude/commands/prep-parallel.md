# 为并行 Claude Code agent 初始化并行 git worktree 目录

## 变量
功能名称：$ARGUMENTS
并行工作树数量：$ARGUMENTS

## 执行这些命令
> 使用 Batch 和 Task 工具并行执行循环

- 创建一个新目录 `trees/`
- 对于 NUMBER_OF_PARALLEL_WORKTREES 中的 i
  - 运行 `git worktree add -b FEATURE_NAME-i ./trees/FEATURE_NAME-i`
  - 运行 `cd trees/FEATURE_NAME-i`，`git ls-files` 进行验证
  - 运行 `git worktree list` 验证所有工作树已正确创建
