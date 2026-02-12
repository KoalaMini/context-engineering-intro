## 功能特性：

- Pydantic AI Agent，其中包含另一个 Pydantic AI Agent 作为工具
- 主代理的研究 Agent 以及子代理的邮件草稿 Agent
- 与 Agent 交互的 CLI
- 邮件草稿 Agent 使用 Gmail，研究 Agent 使用 Brave API

## 示例：

在 `examples/` 文件夹中，有一个 README 供你阅读，了解示例的全部内容以及如何为上述功能创建文档时构建你自己的 README。

- `examples/cli.py` - 使用此作为模板来创建 CLI
- `examples/agent/` - 通读此处所有文件，了解创建支持不同供应商和 LLM 的 Pydantic AI Agent、处理 Agent 依赖关系以及向 Agent 添加工具的最佳实践

不要直接复制任何这些示例，它们完全是针对不同项目的。但可以用它们作为灵感和最佳实践参考。

## 文档：

Pydantic AI 文档：https://ai.pydantic.dev/

## 其他注意事项：

- 包含一个 .env.example、README，包含设置说明，包括如何配置 Gmail 和 Brave
- 在 README 中包含项目结构
- 虚拟环境已经设置好了必要的依赖项
- 使用 python_dotenv 和 load_env() 处理环境变量
