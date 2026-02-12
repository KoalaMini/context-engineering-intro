# 并行任务版本执行

## 变量
功能名称：$ARGUMENTS
要执行的计划：$ARGUMENTS
并行工作树数量：$ARGUMENTS

## 说明

我们将创建 NUMBER_OF_PARALLEL_WORKTREES 个新的 subagents，它们使用 Task 工具并行创建同一功能的 N 个版本。

确保阅读 PLAN_TO_EXECUTE。

这使我们能够并行构建相同的功能，以便我们可以独立测试和验证每个 subagent 的更改，然后选择最佳的更改。

第一个 agent 将在 trees/<FEATURE_NAME>-1/ 中运行
第二个 agent 将在 trees/<FEATURE_NAME>-2/ 中运行
...
最后一个 agent 将在 trees/<FEATURE_NAME>-<NUMBER_OF_PARALLEL_WORKTREES>/ 中运行

trees/<FEATURE_NAME>-<i>/ 中的代码将与当前分支中的代码相同。它将被设置并准备好供你端到端构建该功能。

每个 agent 将在其各自的工作区中独立实施 PLAN_TO_EXECUTE 中详述的工程计划。

当 subagent 完成其工作时，让 subagent 在其各自工作区的根目录中报告包含其最终更改的综合 `RESULTS.md` 文件。

确保 agent 不运行任何测试或其他代码 - 仅专注于代码更改。
