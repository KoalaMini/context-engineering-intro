# Claude Code Hooks 示例

此目录包含 Claude Code 的示例 hooks，展示如何为你的 AI 编码工作流添加确定性行为。

## 什么是 Hooks？

Hooks 是在 Claude Code 生命周期的特定点执行的用户定义 shell 命令。它们提供对 Claude 行为的控制，确保某些操作始终发生，而不是依赖 AI 选择运行它们。

## 此目录中的文件

1. **format-after-edit.sh** - 一个 PostToolUse hook，在文件编辑后自动格式化代码
2. **example-hook-config.json** - 示例配置，展示如何设置各种 hooks

## 如何使用这些 Hooks

### 选项 1：复制到你的设置文件

从 `example-hook-config.json` 复制 hooks 配置到你的 Claude Code 设置：

**项目特定**（`.claude/settings.json`）：
```bash
# 如果设置文件不存在则创建
touch .claude/settings.json

# 从 example-hook-config.json 添加 hooks 配置
```

**用户级别**（`~/.claude/settings.json`）：
```bash
# 将 hooks 应用于所有 Claude Code 会话
cp example-hook-config.json ~/.claude/settings.json
```

### 选项 2：使用单个 Hooks

1. 将 hook 脚本复制到你的项目：
```bash
cp format-after-edit.sh /your/project/.claude/hooks/
chmod +x /your/project/.claude/hooks/format-after-edit.sh
```

2. 添加到你的 settings.json：
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write|MultiEdit",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/format-after-edit.sh"
          }
        ]
      }
    ]
  }
}
```

## 可用的 Hook 事件

- **PreToolUse**：工具执行之前（可以阻止工具）
- **PostToolUse**：成功工具完成之后
- **UserPromptSubmit**：用户提交提示时
- **SubagentStop**：subagent 完成时
- **Stop**：主 agent 完成响应时
- **Notification**：系统通知期间
- **PreCompact**：上下文压缩之前
- **SessionStart**：会话初始化时

## 创建你自己的 Hooks

1. 编写一个 shell 脚本，用于：
   - 从 stdin 读取 JSON 输入
   - 处理输入
   - 返回 JSON 输出（空 `{}` 表示成功）
   - 可以返回 `{"action": "block", "message": "reason"}` 来阻止操作

2. 使其可执行：
```bash
chmod +x your-hook.sh
```

3. 使用适当的匹配器和事件添加到 settings.json

## 安全性考虑

- Hooks 执行任意 shell 命令
- 始终验证和清理输入
- 使用完整路径以避免 PATH 操作
- 对文件操作要小心
- 在部署之前彻底测试 hooks

## 调试 Hooks

使用调试标志运行 Claude Code 以查看 hook 执行：
```bash
claude --debug
```

这将显示：
- 触发哪些 hooks
- 每个 hook 的输入/输出
- 任何错误或问题

## 与 Subagents 集成

示例配置包括一个与 validation-gates subagent 集成的 hook，展示了 hooks 和 subagents 如何协同工作以实现更强大的开发工作流。
