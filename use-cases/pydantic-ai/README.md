# Pydantic AI 上下文工程模板

一个使用 Pydantic AI 构建生产级 AI agent 的全面模板，包含上下工程最佳实践、工具集成、结构化输出和全面的测试模式。

## 🚀 快速开始 - 复制模板

**2 分钟内开始：**

```bash
# 克隆上下文工程仓库
git clone https://github.com/coleam00/Context-Engineering-Intro.git
cd Context-Engineering-Intro/use-cases/pydantic-ai

# 1. 将此模板复制到你的新项目
python copy_template.py /path/to/my-agent-project

# 2. 导航到你的项目
cd /path/to/my-agent-project

# 3. 使用 PRP 工作流开始构建
# 用你想创建的 agent 填写 PRPs/INITIAL.md

# 4. 根据你的详细需求生成 PRP（生成后验证 PRP！）
/generate-pydantic-ai-prp PRPs/INITIAL.md

# 5. 执行 PRP 创建你的 Pydantic AI agent
/execute-pydantic-ai-prp PRPs/generated_prp.md
```

如果你不使用 Claude Code，只需告诉你的 AI 编程助手使用 .claude/commands 中的 generate-pydantic-ai-prp 和 execute-pydantic-ai-prp 斜杠命令作为提示。

## 📖 这个模板是什么？

此模板提供了使用验证的上下工程工作流构建复杂 Pydantic AI agent 所需的一切。它结合了：

- **Pydantic AI 最佳实践**：具有工具、结构化输出和依赖注入的类型安全 agent
- **上下工程工作流**：验证的 PRP（产品需求提示词）方法论
- **可用示例**：完整的 agent 实现，你可以学习和扩展

## 🎯 PRP 框架工作流

此模板使用 3 步上下工程工作流构建 AI agent：

### 1. **定义需求**（`PRPs/INITIAL.md`）
从清晰地定义你的 agent 需要做的事情开始：
```markdown
# 客户支持 Agent - 初始需求

## 概述
构建一个智能的客户支持 agent，可以处理查询、
访问客户数据并适当升级问题。

## 核心需求
- 带有上下文和记忆的多轮对话
- 客户身份验证和账户访问
- 账户余额和交易查询
- 支付处理和退款处理
...
```

### 2. **生成实施计划**
```bash
/generate-pydantic-ai-prp PRPs/INITIAL.md
```
这将创建一个全面的"产品需求提示词"文档，包括：
- Pydantic AI 技术研究和最佳实践
- 带有工具和依赖的 agent 架构设计
- 带有验证循环的实施路线图
- 安全模式和生产考虑

### 3. **执行实施**
```bash
/execute-pydantic-ai-prp PRPs/your_agent.md
```
这将基于 PRP 实施完整的 agent，包括：
- 带有适当模型提供商配置的 agent 创建
- 带有错误处理和验证的工具集成
- 带有 Pydantic 验证的结构化输出模型
- 使用 TestModel 和 FunctionModel 的全面测试

## 📂 模板结构

```
pydantic-ai/
├── CLAUDE.md                           # Pydantic AI 全局开发规则
├── copy_template.py                    # 模板部署脚本
├── .claude/commands/
│   ├── generate-pydantic-ai-prp.md     # agent 的 PRP 生成
│   └── execute-pydantic-ai-prp.md      # agent 的 PRP 执行
├── PRPs/
│   ├── templates/
│   │   └── prp_pydantic_ai_base.md     # agent 的基础 PRP 模板
│   └── INITIAL.md                      # 示例 agent 需求
├── examples/
│   ├── basic_chat_agent/               # 简单的对话 agent
│   │   ├── agent.py                    # 带有记忆和上下文的 agent
│   │   └── README.md                   # 使用指南
│   ├── tool_enabled_agent/             # 带有外部工具的 agent
│   │   ├── agent.py                    # 网络搜索 + 计算器工具
│   │   └── requirements.txt            # 依赖项
│   └── testing_examples/               # 全面的测试模式
│       ├── test_agent_patterns.py      # TestModel、FunctionModel 示例
│       └── pytest.ini                  # 测试配置
└── README.md                           # 本文件
```

## 🤖 包含的 Agent 示例

### 1. 主 Agent 参考（`examples/main_agent_reference/`）
**规范参考实现**展示正确的 Pydantic AI 模式：
- 基于环境的配置，使用 `settings.py` 和 `providers.py`
- email 和 research agent 之间的清晰分离
- 正确的文件结构，分离 prompts、tools、agents 和 Pydantic models
- 带有外部 API（Gmail、Brave 搜索）的工具集成

**关键文件：**
- `settings.py`：使用 pydantic-settings 的环境配置
- `providers.py`：带有 `get_llm_model()` 的模型提供商抽象
- `research_agent.py`：多工具 agent，带有网络搜索和邮件集成
- `email_agent.py`：用于 Gmail 草稿创建的专用 agent

### 2. 基本聊天 Agent（`examples/basic_chat_agent/`）
演示核心模式的简单对话 agent：
- **基于环境的模型配置**（遵循 main_agent_reference）
- **默认字符串输出**（除非需要，否则不使用 `result_type`）
- 系统提示词（静态和动态）
- 带有依赖注入的对话记忆

**关键功能：**
- 简单的字符串响应（不是结构化输出）
- 基于设置的配置模式
- 对话上下文跟踪
- 清晰、最少化的实现

### 3. 工具启用 Agent（`examples/tool_enabled_agent/`）
具有工具集成功能的 agent：
- **基于环境的配置**（遵循 main_agent_reference）
- **默认字符串输出**（没有不必要的结构）
- 网络搜索和计算工具
- 错误处理和重试机制

**关键功能：**
- `@agent.tool` 装饰器模式
- 用于依赖注入的 RunContext
- 工具错误处理和恢复
- 来自工具的简单字符串响应

### 4. 结构化输出 Agent（`examples/structured_output_agent/`）
**新增**：展示何时使用 `result_type` 进行数据验证：
- **基于环境的配置**（遵循 main_agent_reference）
- **带有 Pydantic 验证的结构化输出**（特定需要时）
- 带有统计工具的数据分析
- 专业报告生成

**关键功能：**
- 演示 `result_type` 的正确用法
- 业务报告的 Pydantic 验证
- 带有数值统计的数据分析工具
- 何时使用结构化与字符串输出的清晰文档

### 5. 测试示例（`examples/testing_examples/`）
Pydantic AI agent 的全面测试模式：
- TestModel 用于快速开发验证
- FunctionModel 用于自定义行为测试
- Agent.override() 用于测试隔离
- Pytest fixtures 和异步测试

**关键功能：**
- 无 API 成本的单元测试
- Mock 依赖注入
- 工具验证和错误场景测试
- 集成测试模式

## 📚 其他资源

- **官方 Pydantic AI 文档**：https://ai.pydantic.dev/
- **上下工程方法论**：见主仓库 README

## 🆘 支持与贡献

- **问题**：报告模板或示例的问题
- **改进**：贡献额外的示例或模式
- **问题**：询问 Pydantic AI 集成或上下工程

此模板是更大上下工程框架的一部分。查看主仓库了解更多上下工程模板和方法论。

---

**准备好构建生产级 AI agent 了吗？** 从 `python copy_template.py my-agent-project` 开始并遵循 PRP 工作流！🚀
