# 带有 GitHub OAuth 的 MCP 服务器 - 实施指南

本指南提供了使用 Node.js、TypeScript 和 Cloudflare Workers 构建带有 GitHub OAuth 身份验证的 MCP（Model Context Protocol）服务器的实施模式和标准。关于构建什么，请参阅 PRP（产品需求提示词）文档。

## 核心原则

**重要：您必须在所有代码更改和 PRP 生成中遵循这些原则：**

### KISS（保持简单）

- 简单性应该是设计的关键目标
- 尽可能选择直接的解决方案而非复杂方案
- 简单的解决方案更容易理解、维护和调试

### YAGNI（您不会需要它）

- 避免基于推测构建功能
- 仅在需要时实施功能，而不是在您预期它们可能在将来有用时

### 开闭原则

- 软件实体应该对扩展开放，对修改封闭
- 设计系统，以便新功能可以以最小的现有代码更改添加

## 包管理与工具

**关键：本项目使用 npm 进行 Node.js 包管理，使用 Wrangler CLI 进行 Cloudflare Workers 开发。**

### 基本 npm 命令

```bash
# 从 package.json 安装依赖项
npm install

# 添加依赖项
npm install package-name

# 添加开发依赖项
npm install --save-dev package-name

# 移除包
npm uninstall package-name

# 更新依赖项
npm update

# 运行 package.json 中定义的脚本
npm run dev
npm run deploy
npm run type-check
```

### 基本 Wrangler CLI 命令

**关键：对所有 Cloudflare Workers 开发、测试和部署使用 Wrangler CLI。**

```bash
# 身份验证
wrangler login          # 登录 Cloudflare 账户
wrangler logout         # 从 Cloudflare 注销
wrangler whoami         # 检查当前用户

# 开发与测试
wrangler dev           # 启动本地开发服务器（默认端口 8787）

# 部署
wrangler deploy        # 部署 Worker 到 Cloudflare
wrangler deploy --dry-run  # 测试部署而不实际部署

# 配置与类型
wrangler types         # 从 Worker 配置生成 TypeScript 类型
```

## 项目架构

**重要：这是一个带有 GitHub OAuth 身份验证的 Cloudflare Workers MCP 服务器，用于安全的数据库访问。**

### 当前项目结构

```
/
├── src/                          # TypeScript 源代码
│   ├── index.ts                  # 主 MCP 服务器（标准）
│   ├── index_sentry.ts          # 启用 Sentry 的 MCP 服务器
│   ├── simple-math.ts           # 基础 MCP 示例（无身份验证）
│   ├── github-handler.ts        # GitHub OAuth 流程实现
│   ├── database.ts              # PostgreSQL 连接和实用程序
│   ├── utils.ts                 # OAuth 辅助函数
│   ├── workers-oauth-utils.ts   # 基于 Cookie 的批准系统
│   └── tools/                   # 工具注册系统
│       └── register-tools.ts    # 集中式工具注册
├── PRPs/                        # 产品需求提示词
│   ├── README.md
│   └── templates/
│       └── prp_mcp_base.md
├── examples/                    # 示例工具创建 + 注册 - 切勿编辑或从此文件夹导入
│   ├── database-tools.ts        # Postgres MCP 服务器的示例工具，展示工具创建和注册的最佳实践
│   └── database-tools-sentry.ts # Postgres MCP 服务器的相同工具，但包含用于生产监控的 Sentry 集成
├── wrangler.jsonc              # 主 Cloudflare Workers 配置
├── wrangler-simple.jsonc       # 简单数学示例配置
├── package.json                # npm 依赖项和脚本
├── tsconfig.json               # TypeScript 配置
├── worker-configuration.d.ts   # 生成的 Cloudflare 类型
└── CLAUDE.md                   # 本实施指南
```

### 关键文件用途（始终在此添加新文件）

**主要实施文件：**

- `src/index.ts` - 生产 MCP 服务器，包含 GitHub OAuth + PostgreSQL
- `src/index_sentry.ts` - 同上，包含 Sentry 监控集成

**身份验证与安全：**

- `src/github-handler.ts` - 完整的 GitHub OAuth 2.0 流程
- `src/workers-oauth-utils.ts` - HMAC 签名 Cookie 批准系统
- `src/utils.ts` - OAuth 令牌交换和 URL 构建辅助程序

**数据库集成：**

- `src/database.ts` - PostgreSQL 连接池、SQL 验证、安全

**工具注册：**

- `src/tools/register-tools.ts` - 集中式工具注册系统，导入并注册所有工具

**配置文件：**

- `wrangler.jsonc` - 主 Worker 配置，包含 Durable Objects、KV、AI 绑定
- `wrangler-simple.jsonc` - 简单示例配置
- `tsconfig.json` - Cloudflare Workers 的 TypeScript 编译器设置

## 开发命令

### 核心工作流程命令

```bash
# 设置和依赖项
npm install                  # 安装所有依赖项
npm install --save-dev @types/package  # 添加带有类型的开发依赖项

# 开发
wrangler dev                # 启动本地开发服务器
npm run dev                 # 通过 npm 脚本的替代方式

# 类型检查和验证
npm run type-check          # 运行 TypeScript 编译器检查
wrangler types              # 生成 Cloudflare Worker 类型
npx tsc --noEmit           # 类型检查而不编译

# 测试
npx vitest                  # 运行单元测试（如果配置）

# 代码质量
npx prettier --write .      # 格式化代码
npx eslint src/            # 检查 TypeScript 代码
```

### 环境配置

**环境变量设置：**

```bash
# 基于 .dev.vars.example 为本地开发创建 .dev.vars 文件
cp .dev.vars.example .dev.vars

# 生产环境密钥（通过 Wrangler）
wrangler secret put GITHUB_CLIENT_ID
wrangler secret put GITHUB_CLIENT_SECRET
wrangler secret put COOKIE_ENCRYPTION_KEY
wrangler secret put DATABASE_URL
wrangler secret put SENTRY_DSN
```

## MCP 开发上下文

**重要：本项目使用 Node.js/TypeScript 在 Cloudflare Workers 上构建生产就绪的 MCP 服务器，包含 GitHub OAuth 身份验证。**

### MCP 技术栈

**核心技术：**

- **@modelcontextprotocol/sdk** - 官方 MCP TypeScript SDK
- **agents/mcp** - Cloudflare Workers MCP 代理框架
- **workers-mcp** - Workers 的 MCP 传输层
- **@cloudflare/workers-oauth-provider** - OAuth 2.1 服务器实现

**Cloudflare 平台：**

- **Cloudflare Workers** - 无服务器运行时（V8 隔离）
- **Durable Objects** - 用于 MCP 代理持久性的有状态对象
- **KV Storage** - OAuth 状态和会话管理

### MCP 服务器架构

本项目将 MCP 服务器实现为 Cloudflare Workers，具有三种主要模式：

**1. 身份验证数据库 MCP 服务器（`src/index.ts`）：**

```typescript
export class MyMCP extends McpAgent<Env, Record<string, never>, Props> {
  server = new McpServer({
    name: "PostgreSQL Database MCP Server",
    version: "1.0.0",
  });

  // 基于用户权限可用的 MCP 工具
  // - listTables（所有用户）
  // - queryDatabase（所有用户，只读）
  // - executeDatabase（仅特权用户）
}
```

**2. 监控的 MCP 服务器（`src/index_sentry.ts`）：**

- 与上述相同的功能，但包含 Sentry 插装
- MCP 工具调用的分布式追踪
- 带有事件 ID 的错误跟踪
- 性能监控

### MCP Development Commands

**Local Development & Testing:**

```bash
# Start main MCP server (with OAuth)
wrangler dev                    # Available at http://localhost:8792/mcp
```

### Claude Desktop Integration

**For Local Development:**

```json
{
  "mcpServers": {
    "database-mcp": {
      "command": "npx",
      "args": ["mcp-remote", "http://localhost:8792/mcp"],
      "env": {}
    }
  }
}
```

**For Production Deployment:**

```json
{
  "mcpServers": {
    "database-mcp": {
      "command": "npx",
      "args": ["mcp-remote", "https://your-worker.workers.dev/mcp"],
      "env": {}
    }
  }
}
```

### MCP Key Concepts for This Project

- **Tools**: Database operations (listTables, queryDatabase, executeDatabase)
- **Authentication**: GitHub OAuth with role-based access control
- **Transport**: Dual support for HTTP (`/mcp`) and SSE (`/sse`) protocols
- **State**: Durable Objects maintain authenticated user context
- **Security**: SQL injection protection, permission validation, error sanitization

## Database Integration & Security

**CRITICAL: This project provides secure PostgreSQL database access through MCP tools with role-based permissions.**

### Database Architecture

**Connection Management (`src/database.ts`):**

```typescript
// Singleton connection pool with Cloudflare Workers limits
export function getDb(databaseUrl: string): postgres.Sql {
  if (!dbInstance) {
    dbInstance = postgres(databaseUrl, {
      max: 5, // Max 5 connections for Workers
      idle_timeout: 20,
      connect_timeout: 10,
      prepare: true, // Enable prepared statements
    });
  }
  return dbInstance;
}

// Connection wrapper with error handling
export async function withDatabase<T>(databaseUrl: string, operation: (db: postgres.Sql) => Promise<T>): Promise<T> {
  const db = getDb(databaseUrl);
  // Execute operation with timing and error handling
}
```

### Security Implementation

**SQL Injection Protection:**

```typescript
export function validateSqlQuery(sql: string): { isValid: boolean; error?: string } {
  const dangerousPatterns = [
    /;\s*drop\s+/i,
    /;\s*delete\s+.*\s+where\s+1\s*=\s*1/i,
    /;\s*truncate\s+/i,
    // ... more patterns
  ];
  // Pattern-based validation for safety
}

export function isWriteOperation(sql: string): boolean {
  const writeKeywords = ["insert", "update", "delete", "create", "drop", "alter"];
  return writeKeywords.some((keyword) => sql.trim().toLowerCase().startsWith(keyword));
}
```

**Access Control (`src/index.ts`):**

```typescript
const ALLOWED_USERNAMES = new Set<string>([
  'coleam00'  // Only these GitHub usernames can execute write operations
]);

// Tool availability based on user permissions
if (ALLOWED_USERNAMES.has(this.props.login)) {
  // Register executeDatabase tool for privileged users
  this.server.tool("executeDatabase", ...);
}
```

### MCP Tools Implementation

**Tool Registration System:**

Tools are now organized in a modular way with centralized registration:

1. **Tool Registration (`src/tools/register-tools.ts`):**
   - Central registry that imports all tool modules
   - Calls individual registration functions
   - Passes server, environment, and user props to each module

2. **Tool Implementation Pattern:**
   - Each feature/domain gets its own tool file (e.g., `database-tools.ts`)
   - Tools are exported as registration functions
   - Registration functions receive server instance, environment, and user props
   - Permission checking happens during registration

**Example Tool Registration:**

```typescript
// src/tools/register-tools.ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { Props } from "../types";
import { registerDatabaseTools } from "../../examples/database-tools";

export function registerAllTools(server: McpServer, env: Env, props: Props) {
  // Register database tools
  registerDatabaseTools(server, env, props);
  
  // Future tools can be registered here
  // registerAnalyticsTools(server, env, props);
  // registerReportingTools(server, env, props);
}
```

**Example Tool Module (`examples/database-tools.ts`):**

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { Props } from "../types";

const ALLOWED_USERNAMES = new Set<string>(['coleam00']);

export function registerDatabaseTools(server: McpServer, env: Env, props: Props) {
  // Tool 1: Available to all authenticated users
  server.tool(
    "listTables",
    "Get a list of all tables in the database",
    ListTablesSchema,
    async () => {
      // Implementation
    }
  );

  // Tool 2: Available to all authenticated users
  server.tool(
    "queryDatabase",
    "Execute a read-only SQL query",
    QueryDatabaseSchema,
    async ({ sql }) => {
      // Implementation with validation
    }
  );

  // Tool 3: Only for privileged users
  if (ALLOWED_USERNAMES.has(props.login)) {
    server.tool(
      "executeDatabase",
      "Execute any SQL statement (privileged)",
      ExecuteDatabaseSchema,
      async ({ sql }) => {
        // Implementation
      }
    );
  }
}
```

**Available Database Tools in examples:**

1. **`listTables`** - Schema discovery (all authenticated users)
2. **`queryDatabase`** - Read-only SQL queries (all authenticated users)
3. **`executeDatabase`** - Write operations (privileged users only)

## GitHub OAuth Implementation

**CRITICAL: This project implements secure GitHub OAuth 2.0 flow with signed cookie-based approval system.**

### OAuth Flow Architecture

**Authentication Flow (`src/github-handler.ts`):**

```typescript
// 1. Authorization Request
app.get("/authorize", async (c) => {
  const oauthReqInfo = await c.env.OAUTH_PROVIDER.parseAuthRequest(c.req.raw);

  // Check if client already approved via signed cookie
  if (await clientIdAlreadyApproved(c.req.raw, oauthReqInfo.clientId, c.env.COOKIE_ENCRYPTION_KEY)) {
    return redirectToGithub(c.req.raw, oauthReqInfo, c.env, {});
  }

  // Show approval dialog
  return renderApprovalDialog(c.req.raw, { client, server, state });
});

// 2. GitHub Callback
app.get("/callback", async (c) => {
  // Exchange code for access token
  const [accessToken, errResponse] = await fetchUpstreamAuthToken({
    client_id: c.env.GITHUB_CLIENT_ID,
    client_secret: c.env.GITHUB_CLIENT_SECRET,
    code: c.req.query("code"),
    redirect_uri: new URL("/callback", c.req.url).href,
  });

  // Get GitHub user info
  const user = await new Octokit({ auth: accessToken }).rest.users.getAuthenticated();

  // Complete authorization with user props
  return c.env.OAUTH_PROVIDER.completeAuthorization({
    props: { accessToken, email, login, name } as Props,
    userId: login,
  });
});
```

### Cookie Security System

**HMAC-Signed Approval Cookies (`src/workers-oauth-utils.ts`):**

```typescript
// Generate signed cookie for client approval
async function signData(key: CryptoKey, data: string): Promise<string> {
  const signatureBuffer = await crypto.subtle.sign("HMAC", key, enc.encode(data));
  return Array.from(new Uint8Array(signatureBuffer))
    .map((b) => b.toString(16).padStart(2, "0"))
    .join("");
}

// Verify cookie integrity
async function verifySignature(key: CryptoKey, signatureHex: string, data: string): Promise<boolean> {
  const signatureBytes = new Uint8Array(signatureHex.match(/.{1,2}/g)!.map((byte) => parseInt(byte, 16)));
  return await crypto.subtle.verify("HMAC", key, signatureBytes.buffer, enc.encode(data));
}
```

### User Context & Permissions

**Authenticated User Props:**

```typescript
type Props = {
  login: string; // GitHub username
  name: string; // Display name
  email: string; // Email address
  accessToken: string; // GitHub access token
};

// Available in MCP tools via this.props
class MyMCP extends McpAgent<Env, Record<string, never>, Props> {
  async init() {
    // Access user context in any tool
    const username = this.props.login;
    const hasWriteAccess = ALLOWED_USERNAMES.has(username);
  }
}
```

## Monitoring & Observability

**CRITICAL: This project supports optional Sentry integration for production monitoring and includes built-in console logging.**

### Logging Architecture

**Two Deployment Options:**

1. **Standard Version (`src/index.ts`)**: Console logging only
2. **Sentry Version (`src/index_sentry.ts`)**: Full Sentry instrumentation

### Sentry Integration (Optional)

**Enable Sentry Monitoring:**

```typescript
// src/index_sentry.ts - Production-ready with monitoring
import * as Sentry from "@sentry/cloudflare";

// Sentry configuration
function getSentryConfig(env: Env) {
  return {
    dsn: env.SENTRY_DSN,
    tracesSampleRate: 1,  // 100% trace sampling
  };
}

// Instrument MCP tools with tracing
private registerTool(name: string, description: string, schema: any, handler: any) {
  this.server.tool(name, description, schema, async (args: any) => {
    return await Sentry.startNewTrace(async () => {
      return await Sentry.startSpan({
        name: `mcp.tool/${name}`,
        attributes: extractMcpParameters(args),
      }, async (span) => {
        // Set user context
        Sentry.setUser({
          username: this.props.login,
          email: this.props.email,
        });

        try {
          return await handler(args);
        } catch (error) {
          span.setStatus({ code: 2 }); // error
          return handleError(error);  // Returns user-friendly error with event ID
        }
      });
    });
  });
}
```

**Sentry Features Enabled:**

- **Error Tracking**: Automatic exception capture with context
- **Performance Monitoring**: Full request tracing with 100% sample rate
- **User Context**: GitHub user information bound to events
- **Tool Tracing**: Each MCP tool call traced with parameters
- **Distributed Tracing**: Request flow across Cloudflare Workers

### Production Logging Patterns

**Console Logging (Standard):**

```typescript
// Database operations
console.log(`Database operation completed successfully in ${duration}ms`);
console.error(`Database operation failed after ${duration}ms:`, error);

// Authentication events
console.log(`User authenticated: ${this.props.login} (${this.props.name})`);

// Tool execution
console.log(`Tool called: ${toolName} by ${this.props.login}`);
console.error(`Tool failed: ${toolName}`, error);
```

**Structured Error Handling:**

```typescript
// Error sanitization for security
export function formatDatabaseError(error: unknown): string {
  if (error instanceof Error) {
    if (error.message.includes("password")) {
      return "Database authentication failed. Please check credentials.";
    }
    if (error.message.includes("timeout")) {
      return "Database connection timed out. Please try again.";
    }
    return `Database error: ${error.message}`;
  }
  return "Unknown database error occurred.";
}
```

### Monitoring Configuration

**Development Monitoring:**

```bash
# Enable Sentry in development
echo 'SENTRY_DSN=https://your-dsn@sentry.io/project' >> .dev.vars
echo 'NODE_ENV=development' >> .dev.vars

# Use Sentry-enabled version
wrangler dev --config wrangler.jsonc  # Ensure main = "src/index_sentry.ts"
```

**Production Monitoring:**

```bash
# Set production secrets
wrangler secret put SENTRY_DSN
wrangler secret put NODE_ENV  # Set to "production"

# Deploy with monitoring
wrangler deploy
```

## TypeScript Development Standards

**CRITICAL: All MCP tools MUST follow TypeScript best practices with Zod validation and proper error handling.**

### Standard Response Format

**ALL tools MUST return MCP-compatible response objects:**

```typescript
import { z } from "zod";

// Tool with proper TypeScript patterns
this.server.tool(
  "standardizedTool",
  "Tool following standard response format",
  {
    name: z.string().min(1, "Name cannot be empty"),
    options: z.object({}).optional(),
  },
  async ({ name, options }) => {
    try {
      // Input already validated by Zod schema
      const result = await processName(name, options);

      // Return standardized success response
      return {
        content: [
          {
            type: "text",
            text: `**Success**\n\nProcessed: ${name}\n\n**Result:**\n\`\`\`json\n${JSON.stringify(result, null, 2)}\n\`\`\`\n\n**Processing time:** 0.5s`,
          },
        ],
      };
    } catch (error) {
      // Return standardized error response
      return {
        content: [
          {
            type: "text",
            text: `**Error**\n\nProcessing failed: ${error instanceof Error ? error.message : String(error)}`,
            isError: true,
          },
        ],
      };
    }
  },
);
```

### Input Validation with Zod

**ALL tool inputs MUST be validated using Zod schemas:**

```typescript
import { z } from "zod";

// Define validation schemas
const DatabaseQuerySchema = z.object({
  sql: z
    .string()
    .min(1, "SQL query cannot be empty")
    .refine((sql) => sql.trim().toLowerCase().startsWith("select"), {
      message: "Only SELECT queries are allowed",
    }),
  limit: z.number().int().positive().max(1000).optional(),
});

// Use in tool definition
this.server.tool(
  "queryDatabase",
  "Execute a read-only SQL query",
  DatabaseQuerySchema, // Zod schema provides automatic validation
  async ({ sql, limit }) => {
    // sql and limit are already validated and properly typed
    const results = await db.unsafe(sql);
    return { content: [{ type: "text", text: JSON.stringify(results, null, 2) }] };
  },
);
```

### Error Handling Patterns

**Standardized error responses:**

```typescript
// Error handling utility
function createErrorResponse(message: string, details?: any): any {
  return {
    content: [{
      type: "text",
      text: `**Error**\n\n${message}${details ? `\n\n**Details:**\n\`\`\`json\n${JSON.stringify(details, null, 2)}\n\`\`\`` : ''}`,
      isError: true
    }]
  };
}

// Permission error
if (!ALLOWED_USERNAMES.has(this.props.login)) {
  return createErrorResponse(
    "Insufficient permissions for this operation",
    { requiredRole: "privileged", userRole: "standard" }
  );
}

// Validation error
if (isWriteOperation(sql)) {
  return createErrorResponse(
    "Write operations not allowed with this tool",
    { operation: "write", allowedOperations: ["select", "show", "describe"] }
  );
}

// Database error
catch (error) {
  return createErrorResponse(
    "Database operation failed",
    { error: formatDatabaseError(error) }
  );
}
```

### Type Safety Rules

**MANDATORY TypeScript patterns:**

1. **Strict Types**: All parameters and return types explicitly typed
2. **Zod Validation**: All inputs validated with Zod schemas
3. **Error Handling**: All async operations wrapped in try/catch
4. **User Context**: Props typed with GitHub user information
5. **Environment**: Cloudflare Workers types generated with `wrangler types`

## Code Style Preferences

### TypeScript Style

- Use explicit type annotations for all function parameters and return types
- Use JSDoc comments for all exported functions and classes
- Prefer async/await for all asynchronous operations
- **MANDATORY**: Use Zod schemas for all input validation
- **MANDATORY**: Use proper error handling with try/catch blocks
- Keep functions small and focused (single responsibility principle)

### File Organization

- Each MCP server should be self-contained in a single TypeScript file
- Import statements organized: Node.js built-ins, third-party packages, local imports
- Use relative imports within the src/ directory
- **Import Zod for validation and proper types for all modules**

### Testing Conventions

- Use MCP Inspector for integration testing: `npx @modelcontextprotocol/inspector@latest`
- Test with local development server: `wrangler dev`
- Use descriptive tool names and descriptions
- **Test both authentication and permission scenarios**
- **Test input validation with invalid data**

## 重要说明

### 不应做什么

- **永远不要**将密钥或环境变量提交到仓库
- **永远不要**在简单解决方案可行时构建复杂方案
- **永远不要**跳过使用 Zod 模式进行输入验证

### 应该做什么

- **始终**使用 TypeScript 严格模式和适当的类型
- **始终**使用 Zod 模式验证输入
- **始终**遵循核心原则（KISS、YAGNI 等）
- **始终**对所有开发和部署使用 Wrangler CLI

## Git Workflow

```bash
# Before committing, always run:
npm run type-check              # Ensure TypeScript compiles
wrangler dev --dry-run          # Test deployment configuration

# Commit with descriptive messages
git add .
git commit -m "feat: add new MCP tool for database queries"
```

## Quick Reference

### Adding New MCP Tools

1. **Create a new tool module** in your project (following the pattern in `examples/`):
   ```typescript
   // src/tools/your-feature-tools.ts
   export function registerYourFeatureTools(server: McpServer, env: Env, props: Props) {
     // Register your tools here
   }
   ```

2. **Define Zod schemas** for input validation in your types file

3. **Implement tool handlers** with proper error handling using the patterns from examples

4. **Register your tools** in `src/tools/register-tools.ts`:
   ```typescript
   import { registerYourFeatureTools } from "./your-feature-tools";
   
   export function registerAllTools(server: McpServer, env: Env, props: Props) {
     // Existing registrations
     registerDatabaseTools(server, env, props);
     
     // Add your new registration
     registerYourFeatureTools(server, env, props);
   }
   ```

5. **Update documentation** if needed
