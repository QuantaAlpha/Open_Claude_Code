# Core Architecture Module - 核心架构模块

## Overview - 概述

Kode采用创新的**双轨架构模式 (Dual-Drive Architecture)**，将CLI工具与MCP服务器能力统一在单一代码库中，实现了**交互式终端 + 静态服务**的混合运行模式。

## Architecture Components - 架构组件

### 1. Entry Points - 入口点系统

#### CLI Entry Point (`src/entrypoints/cli.tsx`)
- **功能**: 命令行界面主入口
- **职责**:
  - React/Ink应用初始化与渲染
  - 会话状态管理 (loading, streaming, pending)
  - 快捷键系统与多模式切换
  - 浏览器OAuth流程处理
- **核心特性**:
  - 支持交互式和非交互式模式
  - 完整的命令行参数解析
  - 多级配置系统集成
  - 实时更新检查

#### MCP Server Entry Point (`src/entrypoints/mcp.ts`)
- **功能**: Model Context Protocol服务器入口
- **职责**:
  - JSON-RPC协议实现
  - 工具功能暴露与认证
  - 与Claude Desktop的服务发现
  - 结构化输入输出处理
- **支持的工具**:
  - TaskTool, BashTool, FileEditTool
  - FileReadTool, GlobTool, GrepTool
  - FileWriteTool, LSTool

### 2. Query Engine - 查询引擎 (`src/query.ts`)

#### Core Query Function
```typescript
export async function* query(
  messages: Message[],
  systemPrompt: string[],
  context: { [k: string]: string },
  canUseTool: CanUseToolFn,
  toolUseContext: ExtendedToolUseContext,
  getBinaryFeedbackResponse?: Function
): AsyncGenerator<Message, void>
```

#### Key Features - 核心特性
- **流式响应处理**: 支持实时消息流
- **工具调用编排**: 串行和并行工具执行
- **上下文管理**: 智能上下文注入和管理
- **错误恢复**: 完善的错误处理和恢复机制
- **取消支持**: AbortController集成

#### Execution Flow - 执行流程
1. **初始化阶段**: 自动压缩检查、系统提示构建
2. **LLM调用**: 模型选择、API请求
3. **工具执行**: 权限检查、工具调用、结果处理
4. **递归查询**: 基于工具结果的后续对话

### 3. Tool System - 工具系统

#### Tool Interface (`src/Tool.ts`)
```typescript
export interface Tool<TInput extends z.ZodObject<any> = z.ZodObject<any>, TOutput = any> {
  name: string
  description?: () => Promise<string>
  inputSchema: TInput
  prompt: (options?: { safeMode?: boolean }) => Promise<string>
  isEnabled: () => Promise<boolean>
  isReadOnly: () => boolean
  isConcurrencySafe: () => boolean
  needsPermissions: (input?: z.infer<TInput>) => boolean
  call: (input: z.infer<TInput>, context: ToolUseContext) => AsyncGenerator<...>
}
```

#### Tool Execution Pipeline - 工具执行管道
1. **输入验证**: Zod schema验证
2. **权限检查**: 基于安全模式的权限验证
3. **工具调用**: 异步生成器模式执行
4. **结果处理**: 格式化和错误处理
5. **UI更新**: 进度消息和结果展示

### 4. Message System - 消息系统

#### Message Types - 消息类型
- **UserMessage**: 用户输入消息
- **AssistantMessage**: AI响应消息
- **ProgressMessage**: 工具执行进度消息

#### Message Processing - 消息处理
- **标准化**: 统一的消息格式转换
- **上下文注入**: 自动添加系统上下文
- **历史管理**: 对话历史的持久化存储

## Data Flow - 数据流

```
User Input → CLI/MCP Entry → Query Engine → Model Selection → API Call
    ↓
Tool Detection → Permission Check → Tool Execution → Result Processing
    ↓
Response Streaming → UI Update → Message Storage → Conversation Continue
```

## Configuration System - 配置系统

### Hierarchical Configuration - 分层配置
1. **Environment Variables** - 环境变量
2. **Global Config** (`~/.kode.json`) - 全局配置
3. **Project Config** (`./.kode.json`) - 项目配置
4. **Runtime Overrides** (CLI flags) - 运行时覆盖

### Key Configuration Areas - 关键配置领域
- **Model Profiles**: 多模型配置管理
- **Tool Permissions**: 工具权限设置
- **MCP Servers**: MCP服务器配置
- **UI Preferences**: 界面偏好设置

## Security Model - 安全模型

### Permission System - 权限系统
- **Safe Mode**: 严格权限检查模式
- **Permissive Mode**: 宽松权限模式
- **Tool-specific Permissions**: 基于工具的细粒度权限

### Security Features - 安全特性
- **Input Validation**: 严格的输入验证
- **Sandboxed Execution**: 隔离的工具执行环境
- **Audit Logging**: 完整的操作审计日志

## Performance Optimizations - 性能优化

### Concurrency Management - 并发管理
- **Read-only Tool Concurrency**: 只读工具并行执行
- **Tool Execution Limits**: 工具执行并发限制
- **Resource Management**: 资源使用监控和限制

### Caching Strategies - 缓存策略
- **Model Response Caching**: 模型响应缓存
- **Context Caching**: 上下文数据缓存
- **Configuration Memoization**: 配置数据记忆化

## Error Handling - 错误处理

### Error Recovery - 错误恢复
- **Graceful Degradation**: 优雅降级机制
- **Retry Logic**: 智能重试策略
- **Fallback Mechanisms**: 备用机制

### Monitoring & Debugging - 监控与调试
- **Debug Logger**: 结构化调试日志
- **Performance Metrics**: 性能指标收集
- **Error Tracking**: 错误跟踪和报告

## Extension Points - 扩展点

### Tool Development - 工具开发
- **Standardized Interface**: 标准化工具接口
- **React UI Components**: React组件支持
- **Async Generator Pattern**: 异步生成器模式

### MCP Integration - MCP集成
- **Third-party Tools**: 第三方工具集成
- **Custom Servers**: 自定义服务器支持
- **Protocol Extensions**: 协议扩展支持
