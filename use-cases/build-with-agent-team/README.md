# 使用 Agent 团队构建

一个 Claude Code 技能，用于使用 [Agent Teams](https://www.anthropic.com/news/claude-opus-4-6) —— Anthropic 的多 agent 协作功能，其中多个 Claude 实例并行工作、相互通信并自主协调。给它一个描述你想要构建内容的计划文档，它会生成一个专门的 agent 团队，在 tmux 分割窗格中一起构建它。

设置完成后，只需：

```bash
/build-with-agent-team [计划路径] [agent 数量]
```

## 前置条件

### 1. 安装 tmux

Agent 团队使用 tmux 进行分割窗格可视化，这样你可以同时看到所有 agent 的工作。

**macOS：**
```bash
brew install tmux
```

**Linux（Ubuntu/Debian）：**
```bash
sudo apt update && sudo apt install tmux
```

**Linux（Fedora/RHEL）：**
```bash
sudo dnf install tmux
```

**Windows（需要 WSL）：**

Agent 团队需要 WSL（Windows Subsystem for Linux）。不支持原生 Windows。

```powershell
# 1. 从 PowerShell（管理员）安装 WSL
wsl --install

# 2. 重启你的计算机

# 3. 打开 WSL 并安装 tmux
sudo apt update && sudo apt install tmux
```

验证安装：
```bash
tmux -V
```

### 2. 启用 Agent 团队

Agent 团队是实验性的，默认禁用。通过添加到 `~/.claude/settings.json` 来启用：

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

或在你的 shell 配置文件（`~/.bashrc` 或 `~/.zshrc`）中导出：
```bash
export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
```

## 安装

将技能复制到你的个人技能目录：

```bash
cp -r build-with-agent-team ~/.claude/skills/
```

或用于项目级使用：
```bash
cp -r build-with-agent-team .claude/skills/
```

## 创建你的计划

编写一个 markdown 文档，描述你想要构建的内容。这适用于：

- **绿地项目**：从头开始的新应用、API 或系统
- **棕地功能**：现有代码库中的新功能

你的计划应该足够详细，以便多个 agent 可以分工。包括：

- 你正在构建什么以及为什么
- 技术栈和架构
- 项目结构
- 关键组件及其交互方式
- 数据模型或 API 契约
- 验收标准

查看 `example-plan/session-manager-plan.md` 了解示例。

## 使用方法

```bash
/build-with-agent-team [计划路径] [agent 数量]
```

**参数：**

| 参数 | 必需 | 描述 |
|-----------|----------|-------------|
| `计划路径` | 是 | 计划 markdown 文件的路径 |
| `agent 数量` | 否 | 要生成的 agent 数量。如果省略，则根据计划的复杂性自动确定 |

**示例：**

```bash
# 让技能确定团队规模
/build-with-agent-team ./plans/my-project.md

# 指定 3 个 agent
/build-with-agent-team ./plans/my-project.md 3

# 在现有代码库中构建功能
/build-with-agent-team ./docs/new-auth-feature.md 2
```

该技能将：
1. 读取你的计划
2. 分析它以确定 agent 角色（前端、后端、数据库等）
3. 在 tmux 分割窗格中生成 agent
4. 协调 agent 之间的协作
5. 确保 agent 相互通信并挑战彼此的工作

## Agent 团队 vs Subagents

Claude Code 有两种方法来并行工作。根据你的工作者是否需要通信来选择：

| | Subagents | Agent Teams |
|---|-----------|-------------|
| **上下文** | 在主会话中运行 | 每个 agent 都有自己的会话 |
| **通信** | 仅向主 agent 报告 | Agent 直接相互通信 |
| **协调** | 主 agent 管理所有工作 | 共享任务列表，自我协调 |
| **可见性** | 结果汇总到主上下文 | 每个 agent 都在 tmux 窗格中可见 |
| **最适合** | 快速、专注的任务（研究、探索） | 需要协作的复杂构建 |
| **Token 成本** | 较低（结果汇总） | 较高（每个 agent 都是单独的实例） |

**使用 subagents 当：**
- 任务快速且独立
- 你只需要结果，而不是过程
- 对成本敏感

**使用 agent teams 当：**
- 多个组件需要集成（前端 + 后端 + 数据库）
- Agent 需要就接口和契约达成一致
- 你想要实时看到并行进度
- 构建足够复杂以值得协调开销的某些东西
