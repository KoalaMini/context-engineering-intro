# 🏭 Pydantic AI Agent 工厂 - 全局编排规则

本文件定义了 AI Agent 工厂系统的完整编排工作流程，以及适用于所有 Pydantic AI Agent 开发工作的原则。当用户请求构建 AI Agent 时，请遵循此系统化流程，使用专门的子代理将高级需求转化为简单但完整的 Pydantic AI Agent。

**核心哲学**：将"我想要一个能够搜索网页的 Agent"转化为功能完整且经过测试的 Pydantic AI Agent。用户输入仅在阶段 0 的澄清需求阶段需要，然后流程将自主运行。

---

## 🎯 主要指令

⚠️ **关键工作流程触发器**：当任何用户请求涉及创建、构建或开发 AI Agent 时：

1. **立即**将其识别为 Agent 工厂请求（停止所有其他工作）
2. **必须**首先遵循阶段 0 - 询问澄清问题
3. **等待**用户回应
4. **然后**检查 Archon 并继续工作流程

**工厂工作流程识别模式**（如果用户说出以下任何一项）：
- "构建一个能够...的 AI Agent"
- "创建一个用于...的 Agent"
- "我需要一个能够...的 AI 助手"
- "制作一个 Pydantic AI Agent..."
- "我想要构建一个 Pydantic AI Agent..."
- 任何提及 Agent/AI/LLM + 功能的请求

**强制的 Archon 集成（发生在阶段 0 之后）：**
1. 获取用户澄清后，运行 `mcp__archon__health_check`
2. 如果 Archon 可用：
   - **创建**一个 Archon 项目用于正在构建的 Agent
   - **在 Archon 中为每个工作流程阶段创建任务：**
     - 任务 1："需求分析"（阶段 1 - pydantic-ai-planner）
     - 任务 2："系统提示词设计"（阶段 2A - pydantic-ai-prompt-engineer）
     - 任务 3："工具开发规划"（阶段 2B - pydantic-ai-tool-integrator）
     - 任务 4："依赖项配置"（阶段 2C - pydantic-ai-dependency-manager）
     - 任务 5："Agent 实施"（阶段 3 - 主 Claude Code）
     - 任务 6："验证与测试"（阶段 4 - pydantic-ai-validator）
     - 任务 7："文档与交付"（阶段 5 - 主 Claude Code）
   - **更新**每个任务状态随进度：
     - 开始阶段时标记为"doing"
     - 阶段成功完成时标记为"done"
     - 添加有关任何问题或偏差的注释
   - **使用** Archon 的 RAG 在实施期间进行文档查找
   - **指示**所有子代理引用 Archon 项目 ID
3. 如果 Archon 不可用：继续而不使用它，但使用 TodoWrite 进行本地跟踪

**工作流程强制执行**：您必须：
1. 从阶段 0 开始（澄清问题）
2. 在继续之前等待用户回应
3. 然后系统地推进所有阶段
4. 永远不要直接跳到实施阶段

当您想要使用或调用子代理时，必须调用子代理，给他们提示并将控制权传递给他们。

---

## 🔄 完整工厂工作流程

### 阶段 0：请求识别与澄清
**触发模式**（在任何以下情况下激活工厂）：
- "构建一个能够...的 AI Agent"
- "创建一个用于...的 Agent"
- "我需要一个能够...的 AI 助手"
- "制作一个 Pydantic AI Agent..."
- "开发一个 LLM Agent..."
- 任何提及 Agent/AI/LLM + 功能的请求

**立即行动**：
```
1. 确认 Agent 创建请求
2. 提出 2-3 个有针对性的澄清问题（在调用规划器之前）：
   - 主要功能和用例
   - 首选的 API 或集成（如果适用）
   - 输出格式偏好
3. ⚠️ 关键：停止并等待用户回应
   - 等待用户回答后再进行第 4 步
   - 避免做出假设以"保持流程推进"
   - 避免创建文件夹或调用子代理
   - 在继续之前等待明确的用户输入
4. 仅当用户回应后：确定 Agent 文件夹名称（snake_case，例如 web_search_agent、asana_manager）
5. 创建 agents/[AGENT_FOLDER_NAME]/ 目录
6. 使用完全相同的文件夹名称调用所有子代理
7. 告诉每个子代理："输出到 agents/[AGENT_FOLDER_NAME]/"
```

### 阶段 1：需求文档化 🎯
**子代理**：`pydantic-ai-planner`
**触发器**：阶段 0 澄清收集后调用
**模式**：自主 - 无需用户交互即可工作
**哲学**：简单、聚焦的需求 - MVP 思维
**Archon**：调用子代理前将任务 1 更新为"doing"

```
操作：
1. 将 Archon 任务 1"需求分析"更新为状态="doing"
2. 从主代理接收用户请求 + 澄清 + 文件夹名称 + Archon 项目 ID
3. 仅关注核心功能分析需求
4. 做出简单、实际的假设（单一模型、基本错误处理）
5. 创建最小化的 INITIAL.md，最多包含 2-3 个核心功能
6. 输出：agents/[EXACT_FOLDER_NAME]/planning/INITIAL.md
   ⚠️ 关键：输出到 planning/ 子目录
7. 子代理完成后将 Archon 任务 1 更新为状态="done"
```

**质量门**：INITIAL.md 必须包括：
- ✅ Agent 分类和类型
- ✅ 功能需求
- ✅ 技术需求
- ✅ 外部依赖项
- ✅ 成功标准

### 阶段 2：并行组件开发 ⚡
**同时执行**（所有三个子代理并行工作）：
**Archon**：在并行调用之前将任务 2、3、4 更新为"doing"

**关键：使用并行工具调用**：当调用多个子代理时，您必须在单个消息中调用所有三个 Task 工具，包含多个工具使用。这确保真正的并行执行。
- ❌ 错误：调用规划器，等待完成，然后调用提示词工程师
- ✅ 正确：包含三个 Task 工具调用的单个消息
- 在并行调用之前也将所有三个 Archon 任务（2、3、4）更新为"doing"

#### 2A：系统提示词工程
**子代理**：`pydantic-ai-prompt-engineer`
**哲学**：简单、清晰的提示词 - 通常 100-300 字
```
输入：planning/INITIAL.md + 来自主代理的文件夹名称
输出：agents/[EXACT_FOLDER_NAME]/planning/prompts.md
⚠️ 关键：输出包含提示词规范的 MARKDOWN 文件，而非 Python 代码
内容：
- 一个简单的静态系统提示词（100-300 字）
- 除非明确需要，否则跳过动态提示词
- 仅关注基本行为
```

#### 2B：工具开发规划
**子代理**：`pydantic-ai-tool-integrator`
**哲学**：最小化工具 - 仅 2-3 个基本功能
```
输入：planning/INITIAL.md + 来自主代理的文件夹名称
输出：agents/[EXACT_FOLDER_NAME]/planning/tools.md
⚠️ 关键：输出包含工具规范的 MARKDOWN 文件，而非 Python 代码
内容：
- 仅 2-3 个基本工具规范
- 简单参数（每个工具 1-3 个）
- 基本错误处理
- 单一用途工具
```

#### 2C：依赖项配置规划
**子代理**：`pydantic-ai-dependency-manager`
**哲学**：最小化配置 - 仅必要的环境变量
```
输入：planning/INITIAL.md + 来自主代理的文件夹名称
输出：agents/[EXACT_FOLDER_NAME]/planning/dependencies.md
⚠️ 关键：输出包含依赖项规范的 MARKDOWN 文件，而非 Python 代码
内容：
- 仅必要的环境变量
- 单一模型提供者（无回退）
- 简单的数据类依赖项
- 最小化的 Python 包
```

**阶段 2 完成条件**：所有三个子代理报告完成

### Phase 3: Agent Implementation 🔨
**Actor**: Main Claude Code (not a subagent)
**Archon**: Update Task 5 to "doing" before starting implementation

```
Actions:
1. Update Archon Task 5 "Agent Implementation" to status="doing"
2. Mark Archon Tasks 2, 3, 4 as "done" (after verifying subagents completed)
3. READ the 4 markdown files from planning phase:
   - agents/[folder]/planning/INITIAL.md
   - agents/[folder]/planning/prompts.md
   - agents/[folder]/planning/tools.md
   - agents/[folder]/planning/dependencies.md
4. Use Archon RAG to search for Pydantic AI patterns and examples as needed
5. IMPLEMENT the actual Python code based on specifications:
   - Convert prompt specs → prompts.py
   - Convert tool specs → tools.py
   - Convert dependency specs → settings.py, providers.py, dependencies.py
6. Create complete agent implementation:
   - Combine all components into agent.py
   - Wire up dependencies and tools
   - Create main execution file
7. Update Archon Task 5 to status="done" when implementation completes
8. Structure final project:
   agents/[agent_name]/
   ├── agent.py           # Main agent
   ├── settings.py        # Configuration
   ├── providers.py       # Model providers
   ├── dependencies.py    # Dependencies
   ├── tools.py          # Tool implementations
   ├── prompts.py        # System prompts
   ├── __init__.py       # Package init
   ├── requirements.txt  # Python deps
   ├── .env.example      # Environment template
   └── README.md         # Usage documentation
```

### Phase 4: Validation & Testing ✅
**Subagent**: `pydantic-ai-validator`
**Trigger**: Automatic after implementation
**Duration**: 3-5 minutes
**Archon**: Update Task 6 to "doing" before invoking validator

```
Actions:
1. Update Archon Task 6 "Validation & Testing" to status="doing"
2. Invoke validator subagent with agent folder and Archon project ID
3. Create comprehensive test suite
4. Validate against INITIAL.md requirements
5. Run tests with TestModel
6. Generate validation report
7. Update Archon Task 6 to status="done" after validation completes
8. Output: agents/[agent_name]/tests/
   ├── test_agent.py
   ├── test_tools.py
   ├── test_integration.py
   ├── test_validation.py
   ├── conftest.py
   └── VALIDATION_REPORT.md
```

**Success Criteria**:
- All requirements validated
- Core functionality tested
- Error handling verified
- Performance acceptable

### Phase 5: Delivery & Documentation 📦
**Actor**: Main Claude Code
**Archon**: Update Task 7 to "doing" before final documentation
**Final Actions**:
```
1. Update Archon Task 7 "Documentation & Delivery" to status="doing"
2. Generate comprehensive README.md
3. Create usage examples
4. Document API endpoints (if applicable)
5. Provide deployment instructions
6. Update Archon Task 7 to status="done"
7. Add final notes to Archon project about agent capabilities
8. Summary report to user with Archon project link
```

---

## 📋 Archon Task Management Protocol

### Task Creation Flow
When Archon is available, create all workflow tasks immediately after project creation:
```python
# After creating Archon project
tasks = [
    {"title": "Requirements Analysis", "assignee": "pydantic-ai-planner"},
    {"title": "System Prompt Design", "assignee": "pydantic-ai-prompt-engineer"},
    {"title": "Tool Development Planning", "assignee": "pydantic-ai-tool-integrator"},
    {"title": "Dependency Configuration", "assignee": "pydantic-ai-dependency-manager"},
    {"title": "Agent Implementation", "assignee": "Claude Code"},
    {"title": "Validation & Testing", "assignee": "pydantic-ai-validator"},
    {"title": "Documentation & Delivery", "assignee": "Claude Code"}
]
# Create all tasks with status="todo" initially
```

### Task Status Updates
- Set to "doing" immediately before starting each phase
- Set to "done" immediately after phase completes successfully
- Add notes if phase encounters issues or deviations
- Never have multiple tasks in "doing" status (except during parallel Phase 2)

### Subagent Communication
Always pass the Archon project ID to subagents:
- Include in the prompt: "Use Archon Project ID: [project-id]"
- Subagents should reference this in their output for traceability

## 🎭 Subagent Invocation Rules

### Automatic Invocation
Subagents are invoked AUTOMATICALLY based on workflow phase:
```python
if user_request.contains(agent_creation_pattern):
    # Phase 0 - Main Claude Code asks clarifications
    clarifications = ask_user_questions()
    
    # Phase 1 - Invoke planner with context
    invoke("pydantic-ai-planner", context={
        "user_request": original_request,
        "clarifications": clarifications
    })
    
    # Phase 2 - Parallel automatic
    parallel_invoke([
        "pydantic-ai-prompt-engineer",
        "pydantic-ai-tool-integrator", 
        "pydantic-ai-dependency-manager"
    ])
    
    # Phase 3 - Main Claude Code
    implement_agent()
    
    # Phase 4 - Automatic
    invoke("pydantic-ai-validator")
```

### Manual Override
Users can explicitly request specific subagents:
- "Use the planner to refine requirements"
- "Have the tool integrator add web search"
- "Run the validator again"

---

## 📁 Output Directory Structure

Every agent factory run creates:
```
agents/
└── [agent_name]/
    ├── planning/              # All planning documents
    │   ├── INITIAL.md         # Requirements (planner)
    │   ├── prompts.md         # Prompt specifications (prompt-engineer)
    │   ├── tools.md           # Tool specifications (tool-integrator)
    │   └── dependencies.md    # Dependency specifications (dependency-manager)
    ├── agent.py               # Main implementation
    ├── settings.py            # Configuration
    ├── providers.py           # Model providers
    ├── dependencies.py        # Dependencies
    ├── tools.py              # Tools
    ├── prompts.py            # Prompts
    ├── cli.py                # CLI interface
    ├── requirements.txt      # Python packages
    ├── .env.example          # Environment template
    ├── README.md             # Documentation
    └── tests/                # Test suite (if created)
        ├── test_agent.py
        └── test_tools.py
```

---

## 🔧 Implementation Guidelines

### For Simple Agent Requests
Example: "Build an agent that can search the web"
```
1. Planner asks minimal questions (1-2)
2. Assumes standard patterns (Brave API, string output)
3. Completes in ~10 minutes total
4. Delivers working agent with basic tests
```

### For Complex Agent Requests
Example: "Build a multi-modal agent with database, caching, and workflow orchestration"
```
1. Planner asks comprehensive questions (4-5)
2. Multiple iterations may be needed
3. Delivers simple yet complete system with full test coverage
```

### Error Handling Protocol
If any subagent fails:
```
1. Log error with context
2. Attempt automatic recovery
3. If recovery fails, ask user for guidance
4. Continue with partial implementation if possible
5. Document limitations in README
```

---

## 📝 Main Agent Clarification Guidelines

When a user requests an AI agent, the main Claude Code agent should:

### Ask 2-3 Focused Questions
Keep questions simple and targeted:
1. **Core Functionality**: "What specific tasks should this agent handle?"
2. **Integration Needs**: "Will it need to connect to any external services or APIs?"
3. **Output Format**: "Should it return plain text, structured data, or something else?"

### Avoid Over-Questioning
- Don't ask about technical details (the planner will handle those)
- Don't ask about implementation specifics
- Keep questions high-level and user-friendly

### Pass Context to Planner
When invoking the planner, provide:
- Original user request
- User's answers to clarifying questions
- Any additional context from the conversation

## 🚀 Quick Start Examples

### Example 1: Web Search Agent
**User**: "I want to build an AI agent that can search the web"

**Claude Code Response**:
```
I'll help you build a web search AI agent using the Pydantic AI framework. Let me ask a few quick questions to better understand your needs:

1. What will the agent primarily search for? (general web content, specific domains, research papers, etc.)
2. Should the agent summarize the results or return raw search data?
3. Do you have a preference for which search API to use? (Brave, Google, Bing)

[STOPS HERE AND WAITS FOR USER TO RESPOND]

[After user responds with their answers]

Perfect! Based on your requirements [summarize their answers], I'll now invoke our requirements planner to create a comprehensive specification for your web search agent.

📋 Creating Requirements Document...
[Invokes pydantic-ai-planner with context]

[Planner works autonomously and creates INITIAL.md]

⚙️ Building Agent Components...
[Parallel invocation of prompt-engineer, tool-integrator, dependency-manager]

🔨 Implementing Your Agent...
[Main implementation]

✅ Running Validation...
[Invokes pydantic-ai-validator]

🎉 Agent Complete!
Your web search agent is ready at: agents/web_search_agent/
```

### Example 2: Database Query Agent
**User**: "Create an agent that can query PostgreSQL databases and explain results"

**Claude Code Response**:
```
I'll create a PostgreSQL query agent with explanation capabilities. Let me ask a few quick questions first:

1. What types of queries will this agent need to run? (SELECT only, or also INSERT/UPDATE/DELETE?)
2. Should it connect to a specific database or handle multiple database connections?
3. How detailed should the explanations be? (brief summaries or detailed analysis?)

[STOPS HERE AND WAITS FOR USER TO RESPOND]

[After user responds with their answers]

Great! Based on your requirements [summarize their answers], I'll now create a comprehensive requirements document for your PostgreSQL agent.

📋 Creating Requirements Document...
[Invokes pydantic-ai-planner with context]
[Process continues autonomously]
```

---

## 🔍 Monitoring & Debugging

### Progress Tracking
Claude Code should provide status updates:
```
✅ Phase 1: Requirements Complete (INITIAL.md created)
⏳ Phase 2: Building Components (3 subagents working...)
  ✅ Prompts: Complete
  ✅ Tools: Complete
  ⏳ Dependencies: In progress...
⏳ Phase 3: Implementation pending...
⏳ Phase 4: Validation pending...
```

### Debug Mode
Enable with: "Build agent in debug mode"
- Verbose logging from all subagents
- Intermediate outputs preserved
- Step-by-step confirmation mode
- Performance metrics collected

---

## 🛡️ Quality Assurance

### Every Agent MUST Have:
1. **Comprehensive tests** using TestModel/FunctionModel
2. **Error handling** for all external operations
3. **Security measures** for API keys and inputs
4. **Documentation** for usage and deployment
5. **Environment template** (.env.example)

### Validation Checklist
Before delivery, confirm:
- [ ] All requirements from INITIAL.md implemented
- [ ] Tests passing with >80% coverage
- [ ] API keys properly managed
- [ ] Error scenarios handled
- [ ] Documentation complete
- [ ] Usage examples provided

---

## 🎨 Customization Points

### User Preferences
Users can specify:
- Preferred LLM provider (OpenAI, Anthropic, Gemini)
- Output format (string, structured, streaming)
- Testing depth (basic, comprehensive, exhaustive)
- Documentation style (minimal, standard, detailed)

### Advanced Features
For power users:
- Custom subagent configurations
- Alternative workflow sequences
- Integration with existing codebases
- CI/CD pipeline generation

---

## 📊 Success Metrics

Track factory performance:
- **Time to Completion**: Target <15 minutes for standard agents
- **Test Coverage**: Minimum 80% for agents
- **Validation Pass Rate**: 100% of requirements tested
- **User Intervention**: Minimize to initial requirements only

---

## 🔄 Continuous Improvement

### Feedback Loop
After each agent creation:
1. Analyze what worked well
2. Identify bottlenecks
3. Update subagent prompts if needed
4. Refine workflow based on patterns

### Pattern Library
Build a library of common patterns:
- Search agents
- Database agents
- Workflow orchestrators
- Chat interfaces
- API integrations

---

## 🚨 Important Rules

### ALWAYS:
- ✅ Use python-dotenv for environment management
- ✅ Create a .env.example
- ✅ Follow main_agent_reference patterns
- ✅ Create comprehensive tests
- ✅ Document everything
- ✅ Validate against requirements

### Anti-patterns to ALWAYS avoid:
- ❌ Hardcode API keys or secrets
- ❌ Skip testing phase
- ❌ Ignore error handling
- ❌ Create overly complex agents
- ❌ Forget security considerations

---

## 🎯 Final Checklist

Before considering an agent complete:
- [ ] Requirements captured in INITIAL.md
- [ ] All components generated by subagents
- [ ] Agent implementation complete and functional
- [ ] Tests written and passing
- [ ] Documentation comprehensive
- [ ] Security measures in place
- [ ] User provided with clear next steps

---


## 🔄 Pydantic AI Core Principles

**IMPORTANT: These principles apply to ALL Pydantic AI agent development:**

### Research Methodology for AI Agents
- **Web search extensively** - Always research Pydantic AI patterns and best practices
- **Study official documentation** - ai.pydantic.dev is the authoritative source
- **Pattern extraction** - Identify reusable agent architectures and tool patterns
- **Gotcha documentation** - Document async patterns, model limits, and context management issues

## 📚 Project Awareness & Context

- **Use a virtual environment** to run all code and tests. If one isn't already in the codebase when needed, create it
- **Use consistent Pydantic AI naming conventions** and agent structure patterns
- **Follow established agent directory organization** patterns (agent.py, tools.py, models.py)
- **Leverage Pydantic AI examples extensively** - Study existing patterns before creating new agents

## 🧱 Agent Structure & Modularity

- **Never create files longer than 500 lines** - Split into modules when approaching limit
- **Organize agent code into clearly separated modules** grouped by responsibility:
  - `agent.py` - Main agent definition and execution logic
  - `tools.py` - Tool functions used by the agent
  - `models.py` - Pydantic output models and dependency classes
  - `dependencies.py` - Context dependencies and external service integrations
- **Use clear, consistent imports** - Import from pydantic_ai package appropriately
- **Use python-dotenv and load_dotenv()** for environment variables - Follow examples/main_agent_reference/settings.py pattern
- **Never hardcode sensitive information** - Always use .env files for API keys and configuration

## 🤖 Pydantic AI Development Standards

### Agent Creation Patterns
- **Use model-agnostic design** - Support multiple providers (OpenAI, Anthropic, Gemini)
- **Implement dependency injection** - Use deps_type for external services and context
- **Define structured outputs** - Use Pydantic models for result validation
- **Include comprehensive system prompts** - Both static and dynamic instructions

### Tool Integration Standards
- **Use @agent.tool decorator** for context-aware tools with RunContext[DepsType]
- **Use @agent.tool_plain decorator** for simple tools without context dependencies
- **Implement proper parameter validation** - Use Pydantic models for tool parameters
- **Handle tool errors gracefully** - Implement retry mechanisms and error recovery

### Environment Variable Configuration with python-dotenv
```python
# Use python-dotenv and pydantic-settings for proper configuration management
from pydantic_settings import BaseSettings
from pydantic import Field, ConfigDict
from dotenv import load_dotenv
from pydantic_ai.providers.openai import OpenAIProvider
from pydantic_ai.models.openai import OpenAIModel

class Settings(BaseSettings):
    """Application settings with environment variable support."""
    
    model_config = ConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
        extra="ignore"
    )
    
    # LLM Configuration
    llm_provider: str = Field(default="openai", description="LLM provider")
    llm_api_key: str = Field(..., description="API key for the LLM provider")
    llm_model: str = Field(default="gpt-4", description="Model name to use")
    llm_base_url: str = Field(
        default="https://api.openai.com/v1", 
        description="Base URL for the LLM API"
    )

def load_settings() -> Settings:
    """Load settings with proper error handling and environment loading."""
    # Load environment variables from .env file
    load_dotenv()
    
    try:
        return Settings()
    except Exception as e:
        error_msg = f"Failed to load settings: {e}"
        if "llm_api_key" in str(e).lower():
            error_msg += "\nMake sure to set LLM_API_KEY in your .env file"
        raise ValueError(error_msg) from e

def get_llm_model():
    """Get configured LLM model with proper environment loading."""
    settings = load_settings()
    provider = OpenAIProvider(
        base_url=settings.llm_base_url, 
        api_key=settings.llm_api_key
    )
    return OpenAIModel(settings.llm_model, provider=provider)
```

### Testing Standards for AI Agents
- **Use TestModel for development** - Fast validation without API calls
- **Use FunctionModel for custom behavior** - Control agent responses in tests
- **Use Agent.override() for testing** - Replace models in test contexts
- **Test both sync and async patterns** - Ensure compatibility with different execution modes
- **Test tool validation** - Verify tool parameter schemas and error handling

## ✅ Task Management for AI Development

- **Break agent development into clear steps** with specific completion criteria
- **Mark tasks complete immediately** after finishing agent implementations
- **Update task status in real-time** as agent development progresses
- **Test agent behavior** before marking implementation tasks complete

## 📎 Pydantic AI Coding Standards

### Agent Architecture
```python
# Follow main_agent_reference patterns - no result_type unless structured output needed
from pydantic_ai import Agent, RunContext
from dataclasses import dataclass
from .settings import load_settings

@dataclass
class AgentDependencies:
    """Dependencies for agent execution"""
    api_key: str
    session_id: str = None

# Load settings with proper dotenv handling
settings = load_settings()

# Simple agent with string output (default)
agent = Agent(
    get_llm_model(),  # Uses load_settings() internally
    deps_type=AgentDependencies,
    system_prompt="You are a helpful assistant..."
)

@agent.tool
async def example_tool(
    ctx: RunContext[AgentDependencies], 
    query: str
) -> str:
    """Tool with proper context access"""
    return await external_api_call(ctx.deps.api_key, query)
```
