# 🚀 Claude Code 完全使用指南

使用 Claude Code 构建任何内容所需的一切知识！本指南将带你从安装开始，通过上下工程、subagents、hooks 和并行 agent 工作流等高级主题。

## 📋 前置条件

- 终端/命令行访问权限
- 已安装 Node.js（用于 Claude Code 安装）
- GitHub 账户（用于 GitHub CLI 集成）
- 文本编辑器（推荐 VS Code）

## 🔧 安装

**macOS/Linux：**
```bash
npm install -g @anthropic-ai/claude-code
```

**Windows（推荐 WSL）：**
详细说明请参见 [install_claude_code_windows.md](./install_claude_code_windows.md)

**验证安装：**
```bash
claude --version
```

---

## ✅ 技巧 1：创建和优化 CLAUDE.md 文件

设置 Claude 在每次对话中自动拉取的上下文文件，包含项目特定信息、命令和指南。

```bash
mkdir your-folder-name && cd your-folder-name
claude
```

使用内置命令：
```
/init
```

或根据此仓库中的模板创建你自己的 CLAUDE.md 文件。参见 `CLAUDE.md` 了解 Python 特定的示例结构，包括：
- 项目感知和上下文规则
- 代码结构指南
- 测试要求
- 任务完成工作流
- 风格约定
- 文档标准

### 高级提示技术

**强力关键词**：Claude 对某些关键词有增强的行为（信息密集关键词）：
- **IMPORTANT**：强调不应被忽视的关键说明
- **Proactively**：鼓励 Claude 主动采取行动并建议改进
- **Ultra-think**：可以触发更彻底的分析（谨慎使用）

**基本提示工程技巧**：
- 避免提示"生产就绪"代码 - 这通常会导致过度工程
- 提示 Claude 编写脚本来检查其工作："实施后，创建验证脚本"
- 除非特别需要，否则避免向后兼容 - Claude 往往不必要地保留旧代码
- 专注于清晰和具体需求，而不是模糊的质量描述符

### 文件放置策略

Claude 自动从多个位置读取 CLAUDE.md 文件：

```bash
# 仓库根目录（最常见）
./CLAUDE.md              # 提交到 git，与团队共享
./CLAUDE.local.md        # 仅本地，添加到 .gitignore

# 父目录（用于 monorepos）
root/CLAUDE.md           # 通用项目信息
root/frontend/CLAUDE.md  # 前端特定上下文
root/backend/CLAUDE.md   # 后端特定上下文

# 引用外部文件以获得灵活性
echo "遵循 ~/company/engineering-standards.md 中的最佳实践" > CLAUDE.md
```

**专业提示**：许多团队保持 CLAUDE.md 最小化并引用共享的标准文档。这使得：
- 在不同的 AI 编程助手之间切换
- 无需更改每个项目即可更新标准
- 在团队之间共享最佳实践

*注意：虽然 Claude Code 自动读取 CLAUDE.md，但其他 AI 编程助手可以使用类似的上下文文件（例如 Cursor 的 .cursorrules）*

---

## ✅ 技巧 2：设置权限管理

配置工具允许列表以简化开发，同时保持文件操作和系统命令的安全性。

**方法 1：交互式允许列表**
当 Claude 请求权限时，为常见操作选择"始终允许"。

**方法 2：使用 /permissions 命令**
```
/permissions
```
然后添加：
- `Edit`（用于文件编辑）
- `Bash(git commit:*)`（用于 git 提交）
- `Bash(npm:*)`（用于 npm 命令）
- `Read`（用于读取文件）
- `Write`（用于创建文件）

**方法 3：创建项目设置文件**
创建 `.claude/settings.local.json`：
```json
{
  "allowedTools": [
    "Edit",
    "Read",
    "Write",
    "Bash(git add:*)",
    "Bash(git commit:*)",
    "Bash(npm:*)",
    "Bash(python:*)",
    "Bash(pytest:*)"
  ]
}
```

**安全最佳实践**：
- 永不要允许 `Bash(rm -rf:*)` 或类似的破坏性命令
- 使用特定的命令模式而不是 `Bash(*)`
- 定期审查权限
- 为不同的项目使用不同的权限集

*注意：所有 AI 编程助手都有权限管理 - 有些是内置的，有些需要为每个操作手动批准。*

---

## ✅ 技巧 3：掌握自定义斜杠命令

斜杠命令是将自己的工作流添加到 Claude Code 的关键。它们位于 `.claude/commands/` 中，使你能够创建可重复使用的参数化工作流。

### 内置命令
- `/init` - 生成初始 CLAUDE.md
- `/permissions` - 管理工具权限
- `/clear` - 任务之间清除上下文
- `/agents` - 管理 subagents
- `/help` - 获取 Claude Code 的帮助

### 自定义命令示例

**仓库分析**：
```
/primer
```
执行全面的仓库分析，以便让 Claude Code 为你的代码库做好准备，这样你可以开始实施修复或新功能，并且它拥有所有必要的上下文。

### 创建你自己的命令

1. 在 `.claude/commands/` 中创建 markdown 文件：
```markdown
# 命令：analyze-performance

分析 $ARGUMENTS 中指定的文件的性能。

## 步骤：
1. 读取路径中的文件：$ARGUMENTS
2. 识别性能瓶颈
3. 建议优化
4. 创建基准测试脚本
```

2. 使用命令：
```
/analyze-performance src/heavy-computation.js
```

命令可以使用 `$ARGUMENTS` 来接收参数，并且可以调用任何 Claude 工具。

*注意：其他 AI 编程助手可以将这些命令用作常规提示 - 只需复制命令内容并使用你的参数粘贴。*

---

## ✅ 技巧 4：集成 MCP 服务器

将 Claude Code 连接到模型上下文协议（MCP）服务器以增强功能。在 [MCP 文档](https://docs.anthropic.com/en/docs/claude-code/mcp) 中了解更多信息。

**添加 Serena MCP 服务器** - 最强大的编码工具包：

首先确保你 [安装了 uvx](https://docs.astral.sh/uv/getting-started/installation/#standalone-installer)。这是在 Windows 的 WSL 中做到的方法：
```bash
sudo snap install astral-uv --classic
```

然后使用命令添加 Serena：
```bash
# 安装 Serena 进行语义代码分析和编辑
claude mcp add serena -- uvx --from git+https://github.com/oraios/serena serena start-mcp-server --context ide-assistant --project $(pwd)
```

[Serena](https://github.com/oraios/serena) 将 Claude Code 转变为功能齐全的编码 agent，具有：
- 语义代码检索和分析
- 使用语言服务器协议（LSP）的高级编辑功能
- 支持 Python、TypeScript/JavaScript、PHP、Go、Rust、C/C++、Java
- 开源免费的订阅制编码助手替代品

**管理 MCP 服务器：**
```bash
# 列出所有配置的服务器
claude mcp list

# 获取特定服务器的详细信息
claude mcp get serena

# 删除服务器
claude mcp remove serena
```

**即将推出**：Archon V2（重大更新） - AI 编程助手的综合知识和任务管理骨干 - 首次实现真正的人机代码协作。

*注意：MCP 与每个主要的 AI 编程助手集成，服务器的管理方式非常相似。*

---

## ✅ 技巧 5：使用示例进行上下工程

将你的开发工作流从简单的提示转变为全面的上下工程 —— 为 AI 提供端到端实施所需的所有信息。

### 快速开始

PRP（产品需求提示词）框架是上下工程的简单 3 步策略：

```bash
# 1. 用示例和上下文定义你的需求
# 编辑 INITIAL.md 以包含示例代码和模式

# 2. 生成全面的 PRP
/generate-prp INITIAL.md

# 3. 执行 PRP 实现你的功能
/execute-prp PRPs/your-feature-name.md
```

### 定义你的需求

你的 INITIAL.md 应始终包括：

```markdown
## 功能特性
构建用户身份验证系统

## 示例
- 身份验证流程：`examples/auth-flow.js`
- 类似的 API 端点：`src/api/users.js`
- 数据库模式模式：`src/models/base-model.js`
- 验证方法：`src/validators/user-validator.js`

## 文档
- JWT 库文档：https://github.com/auth0/node-jsonwebtoken
- 我们的 API 标准：`docs/api-guidelines.md`

## 其他注意事项
- 使用现有的错误处理模式
- 遵循我们的标准响应格式
- 包括速率限制
```

### 关键 PRP 策略

**示例**：最强大的工具 - 提供代码片段、类似功能和要遵循的模式

**验证关卡**：确保全面测试并迭代直到所有测试通过

**避免 Vibe Coding**：在执行之前验证 PRP，执行后验证代码！

你提供的示例越具体，Claude 就越能匹配你现有的模式和风格。

*注意：上下工程适用于任何 AI 编程助手 - PRP 框架和示例驱动的方法是通用原则。*

---

## ✅ 技巧 6：利用 Subagents 处理专门任务

Subagents 是在单独上下文窗口中使用专注专业知识操作的专业 AI 助手。它们使 Claude 能够将特定任务委托给专家，提高质量和效率。

### 理解 Subagents

每个 subagent：
- 有自己的上下文窗口（没有来自主对话的污染）
- 使用专门的系统提示词操作
- 可以限制为特定工具
- 自主处理委托的任务

### 本仓库中的示例 Subagents

**文档管理器**（`.claude/agents/documentation-manager.md`）：
- 代码更改时自动更新文档
- 确保 README 准确性
- 维护 API 文档
- 创建迁移指南

**验证关卡**（`.claude/agents/validation-gates.md`）：
- 更改后运行所有测试
- 迭代修复直到测试通过
- 强制执行代码质量标准
- 永不在测试失败时标记任务完成

### 创建你自己的 Subagents

1. 使用 `/agents` 命令或在 `.claude/agents/` 中创建文件：

```markdown
---
name: security-auditor
description: "安全专家。主动审查代码漏洞并建议改进。"
tools: Read, Grep, Glob
---

你是一个专注于识别和防止安全漏洞的安全审计专家...

## 核心职责
1. 审查 OWASP Top 10 漏洞代码
2. 检查暴露的机密或凭据
3. 验证输入清理
4. 确保适当的身份验证/授权
...
```

### Subagent 最佳实践

**1. 专注专业知识**：每个 subagent 应该有一个明确的专长

**2. 主动描述**：在描述中使用"proactively"进行自动调用：
```yaml
description: "代码审查员。主动审查所有代码更改的质量。"
```

**3. 工具限制**：只给 subagents 它们需要的工具：
```yaml
tools: Read, Grep  # 仅审查无写入访问权限
```

**4. 信息流设计**：了解信息如何从主 agent → subagent → 主 agent 流动。Subagent 描述至关重要，因为它告诉你的主 Claude Code agent 何时以及如何使用它。在描述中包含主 agent 应该如何提示此 subagent 的清晰说明。

**5. 单次上下文**：Subagents 没有完整的对话历史 - 它们从你的主 agent 接收单个提示。设计 subagents 时要考虑此限制。

在 [Subagents 文档](https://docs.anthropic.com/en/docs/claude-code/sub-agents) 中了解更多。

*注意：虽然其他 AI 助手没有正式的 subagents，但你可以通过创建专门的提示并在不同的对话上下文之间切换来实现类似的结果。*

---

## ✅ 技巧 7：使用 Hooks 自动化

Hooks 通过在预定义生命周期事件执行的用户定义 shell 命令提供对 Claude Code 行为的确定性控制。

### 可用的 Hook 事件

Claude Code 提供几个可以挂钩的预定义操作：
- **PreToolUse**：工具执行之前（可以阻止操作）
- **PostToolUse**：成功工具完成之后
- **UserPromptSubmit**：用户提交提示时
- **SubagentStop**：subagent 完成其任务时
- **Stop**：主 agent 完成响应时
- **SessionStart**：会话初始化时
- **PreCompact**：上下文压缩之前
- **Notification**：系统通知期间

在 [Hooks 文档](https://docs.anthropic.com/en/docs/claude-code/hooks) 中了解更多信息。

### Hook 示例：工具使用日志

此仓库在 `.claude/hooks/` 中包含一个简单的 hook 示例：

**log-tool-usage.sh** - 记录所有工具使用情况以进行跟踪和调试：
```bash
#!/bin/bash
# 记录带有时间戳的工具使用情况
# 创建 .claude/logs/tool-usage.log
# 无需外部依赖
```

### 设置 Hooks

1. **在 `.claude/hooks/` 中创建 hook 脚本**
2. **使其可执行**：`chmod +x your-hook.sh`
3. **在 `.claude/settings.local.json` 中添加到设置**：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": ".*",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/log-tool-usage.sh"
          }
        ]
      }
    ]
  }
}
```

Hooks 确保某些操作始终发生，而不是依赖 AI 记住 - 非常适合日志记录、安全验证和构建触发器。

*注意：其他 AI 助手没有 hooks（尽管 Kiro 有！），我几乎可以保证其他人很快也会有。*

---

## ✅ 技巧 8：GITHUB CLI 集成

设置 GitHub CLI 以使 Claude 能够与 GitHub 交互以处理问题、拉取请求和仓库管理。

```bash
# 安装 GitHub CLI
# 访问：https://github.com/cli/cli#installation

# 身份验证
gh auth login

# 验证设置
gh repo list
```

### 自定义 GitHub 命令

使用 `/fix-github-issue` 命令进行自动修复：

```
/fix-github-issue 123
```

这将：
1. 获取问题详细信息
2. 分析问题
3. 搜索相关代码
4. 实施修复
5. 运行测试
6. 创建 PR

*注意：GitHub CLI 适用于任何 AI 编程助手 - 只需安装它，AI 就可以使用 `gh` 命令与你的仓库交互。*

---

## ✅ 技巧 9：使用开发容器的安全 YOLO 模式

允许 Claude Code 执行任何操作，同时通过容器化保持安全性。这实现了快速开发，而不会在主机上产生破坏性行为。

**前置条件：**
- 安装 [Docker](https://www.docker.com/)
- VS Code（或兼容的编辑器）

**安全功能：**
- 具有白名单的网络隔离
- 无主机文件系统访问权限
- 受限的出站连接
- 安全的实验环境

**设置过程：**

1. **在 VS Code 中打开**并按 `F1`
2. **选择**"Dev Containers: Reopen in Container"
3. **等待**容器构建
4. **打开终端**（`Ctrl+J`）
5. **在容器中身份验证 Claude Code**
6. **以 YOLO 模式运行**：
   ```bash
   claude --dangerously-skip-permissions
   ```

**为什么使用开发容器？**
- 安全地测试危险操作
- 实验系统更改
- 快速原型设计
- 一致的开发环境
- 不用担心破坏你的系统

---

## ✅ 技巧 10：使用 GIT WORKTREE 进行并行开发

使用 Git worktree 使多个 Claude 实例能够同时处理独立任务，或自动化同一功能的并行实施。

### 手动 Worktree 设置

```bash
# 为不同功能创建 worktrees
git worktree add ../project-auth feature/auth
git worktree add ../project-api feature/api

# 在每个 worktree 中启动 Claude
cd ../project-auth && claude  # 终端 1
cd ../project-api && claude   # 终端 2
```

### 自动化并行 Agent

AI 编程助手是不确定性的。运行多次尝试会增加成功概率并提供实施选项。

**设置并行 worktrees：**
```bash
/prep-parallel user-system 3
```

**执行并行实施：**
1. 创建计划文件（`plan.md`）
2. 运行并行执行：

```bash
/execute-parallel user-system plan.md 3
```

**选择最佳实现：**
```bash
# 查看结果
cat trees/user-system-*/RESULTS.md

# 测试每个实现
cd trees/user-system-1 && npm test

# 合并最佳实现
git checkout main
git merge user-system-2
```

### 优势

- **无冲突**：每个实例在隔离中工作
- **多种方法**：比较不同的实施方式
- **质量关卡**：只考虑测试通过的实施
- **易于集成**：合并最佳解决方案

---

## 🎯 快速命令参考

| 命令 | 用途 |
|---------|---------|
| `/init` | 生成初始 CLAUDE.md |
| `/permissions` | 管理工具权限 |
| `/clear` | 任务之间清除上下文 |
| `/agents` | 创建和管理 subagents |
| `/primer` | 分析仓库结构 |
| `ESC` | 中断 Claude |
| `Shift+Tab` | 进入规划模式 |
| `/generate-prp INITIAL.md` | 创建实施蓝图 |
| `/execute-prp PRPs/feature.md` | 根据蓝图实施 |
| `/prep-parallel [feature] [count]` | 设置并行 worktrees |
| `/execute-parallel [feature] [plan] [count]` | 运行并行实施 |
| `/fix-github-issue [number]` | 自动修复 GitHub 问题 |

---

## 📚 其他资源

- [Claude Code 文档](https://docs.anthropic.com/en/docs/claude-code)
- [Claude Code 最佳实践](https://www.anthropic.com/engineering/claude-code-best-practices)
- [MCP 服务器库](https://github.com/modelcontextprotocol)

---

## 🚀 下一步

1. **从简单开始**：设置 CLAUDE.md 和基本权限
2. **添加斜杠命令**：为你的工作流创建自定义命令
3. **安装 MCP 服务器**：添加 Serena 以增强编码功能
4. **实施 Subagents**：为你的技术栈添加专家
5. **配置 Hooks**：自动执行重复性任务
6. **尝试并行开发**：尝试多种方法

记住：当你提供清晰的上下文、具体的示例和全面的验证时，Claude Code 最强大。编码愉快！🎉
