# Service Layer Module - 服务层模块

## Overview - 概述

Kode的服务层提供了与外部系统集成的核心功能，包括AI模型适配器、MCP客户端、认证服务、通知系统等。采用适配器模式支持多种AI提供商，实现了统一的API接口和智能的模型切换机制。

## Architecture Components - 架构组件

## 1. Model Adapter System - 模型适配器系统

### ModelAdapterFactory (`src/services/modelAdapterFactory.ts`)

#### Core Factory Pattern - 核心工厂模式
```typescript
export class ModelAdapterFactory {
  static createAdapter(modelProfile: ModelProfile): ModelAPIAdapter {
    const capabilities = getModelCapabilities(modelProfile.modelName)
    const apiType = this.determineAPIType(modelProfile, capabilities)
    
    switch (apiType) {
      case 'responses_api':
        return new ResponsesAPIAdapter(capabilities, modelProfile)
      case 'chat_completions':
      default:
        return new ChatCompletionsAdapter(capabilities, modelProfile)
    }
  }
}
```

#### API Type Determination - API类型确定
- **Responses API**: GPT-5等高级模型的原生API
- **Chat Completions**: 标准OpenAI兼容API
- **Fallback Logic**: 智能降级机制

### Base Adapter (`src/services/adapters/base.ts`)

#### Abstract Base Class - 抽象基类
```typescript
export abstract class ModelAPIAdapter {
  constructor(
    protected capabilities: ModelCapabilities,
    protected modelProfile: ModelProfile
  ) {}
  
  abstract createRequest(params: UnifiedRequestParams): any
  abstract parseResponse(response: any): UnifiedResponse
  abstract buildTools(tools: Tool[]): any
}
```

#### Shared Utilities - 共享工具
- **Token Limits**: 令牌限制管理
- **Temperature Control**: 温度参数控制
- **Feature Detection**: 功能检测

### ResponsesAPIAdapter (`src/services/adapters/responsesAPI.ts`)

#### GPT-5 Responses API Support - GPT-5响应API支持
```typescript
export class ResponsesAPIAdapter extends ModelAPIAdapter {
  createRequest(params: UnifiedRequestParams): any {
    const request = {
      model: this.modelProfile.modelName,
      input: this.convertMessagesToInput(params.messages),
      instructions: this.buildInstructions(params.systemPrompt)
    }
    
    // Add reasoning control
    if (this.shouldIncludeReasoningEffort()) {
      request.reasoning = {
        effort: params.reasoningEffort || 'medium'
      }
    }
    
    return request
  }
}
```

#### Key Features - 关键特性
- **Reasoning Control**: 推理努力控制
- **Verbosity Settings**: 详细程度设置
- **State Management**: 状态管理
- **Tool Integration**: 工具集成

### ChatCompletionsAdapter (`src/services/adapters/chatCompletions.ts`)

#### Standard OpenAI API Support - 标准OpenAI API支持
- **Message Conversion**: 消息格式转换
- **Tool Schema Mapping**: 工具模式映射
- **Streaming Support**: 流式响应支持
- **Error Handling**: 错误处理

## 2. AI Model Services - AI模型服务

### Claude Service (`src/services/claude.ts`)

#### Core Query Functions - 核心查询函数
```typescript
export async function queryLLM(
  messages: (UserMessage | AssistantMessage)[],
  systemPrompt: string[],
  maxThinkingTokens: number,
  tools: Tool[],
  signal: AbortSignal,
  options: QueryOptions
): Promise<AssistantMessage>
```

#### Provider Support - 提供商支持
- **Anthropic Native**: 原生Anthropic SDK
- **OpenAI Compatible**: OpenAI兼容接口
- **Provider Detection**: 自动提供商检测

#### Key Features - 关键特性
- **Prompt Caching**: 提示缓存
- **Streaming Responses**: 流式响应
- **Tool Use Integration**: 工具使用集成
- **Error Recovery**: 错误恢复

### OpenAI Service (`src/services/openai.ts`)

#### Multi-Provider Support - 多提供商支持
```typescript
export async function getCompletionWithProfile(
  modelProfile: ModelProfile,
  opts: OpenAI.ChatCompletionCreateParams,
  attempt: number = 0,
  maxAttempts: number = 10,
  signal?: AbortSignal
): Promise<OpenAI.ChatCompletion | AsyncIterable<OpenAI.ChatCompletionChunk>>
```

#### Supported Providers - 支持的提供商
- **OpenAI**: 官方OpenAI API
- **Azure**: Azure OpenAI服务
- **DeepSeek**: DeepSeek API
- **Mistral**: Mistral AI API
- **Custom Endpoints**: 自定义端点

#### Provider-Specific Features - 提供商特定功能
- **Authentication**: 多种认证方式
- **Rate Limiting**: 速率限制
- **Retry Logic**: 重试逻辑
- **Proxy Support**: 代理支持

## 3. MCP Integration - MCP集成

### MCP Client (`src/services/mcpClient.ts`)

#### Server Management - 服务器管理
```typescript
export function addMcpServer(
  name: string,
  config: McpServerConfig,
  scope: 'project' | 'global'
): void

export function removeMcpServer(
  name: string,
  scope: 'project' | 'global' | 'mcprc'
): void

export function listMCPServers(): Record<string, McpServerConfig & { scope: string }>
```

#### Connection Types - 连接类型
- **Stdio Servers**: 标准输入输出服务器
- **SSE Servers**: Server-Sent Events服务器
- **Environment Variables**: 环境变量配置

#### Tool Discovery - 工具发现
```typescript
export async function getMCPTools(): Promise<Tool[]> {
  const clients = await getClients()
  const tools: Tool[] = []
  
  for (const client of clients) {
    const mcpTools = await client.listTools()
    tools.push(...mcpTools.map(convertMCPToolToTool))
  }
  
  return tools
}
```

### MCP Server Approval (`src/services/mcpServerApproval.tsx`)

#### Security Features - 安全特性
- **Server Approval Workflow**: 服务器批准工作流
- **Permission Management**: 权限管理
- **Trust Verification**: 信任验证
- **Configuration Validation**: 配置验证

## 4. Authentication & Security - 认证与安全

### OAuth Service (`src/services/oauth.ts`)

#### OAuth Flow Management - OAuth流程管理
- **Browser Integration**: 浏览器集成
- **Token Management**: 令牌管理
- **Refresh Logic**: 刷新逻辑
- **Secure Storage**: 安全存储

### Security Features - 安全特性
- **API Key Validation**: API密钥验证
- **Secure Configuration**: 安全配置
- **Permission Checking**: 权限检查
- **Audit Logging**: 审计日志

## 5. Notification & Communication - 通知与通信

### Notifier Service (`src/services/notifier.ts`)

#### Notification Channels - 通知渠道
- **iTerm2 Integration**: iTerm2集成
- **Terminal Bell**: 终端铃声
- **System Notifications**: 系统通知
- **Custom Handlers**: 自定义处理器

#### Features - 功能特性
- **Async Notifications**: 异步通知
- **Channel Selection**: 渠道选择
- **Fallback Mechanisms**: 备用机制
- **Configuration Management**: 配置管理

## 6. Data Management Services - 数据管理服务

### File Freshness Service (`src/services/fileFreshness.ts`)

#### File Monitoring - 文件监控
- **Change Detection**: 变更检测
- **Timestamp Tracking**: 时间戳跟踪
- **Cache Invalidation**: 缓存失效
- **Performance Optimization**: 性能优化

### Response State Manager (`src/services/responseStateManager.ts`)

#### State Management - 状态管理
- **Conversation Tracking**: 对话跟踪
- **Response Correlation**: 响应关联
- **State Persistence**: 状态持久化
- **Cleanup Logic**: 清理逻辑

## 7. System Integration Services - 系统集成服务

### Custom Commands Service (`src/services/customCommands.ts`)

#### Command System - 命令系统
- **Dynamic Loading**: 动态加载
- **Markdown Processing**: Markdown处理
- **Parameter Validation**: 参数验证
- **Execution Context**: 执行上下文

### System Reminder Service (`src/services/systemReminder.ts`)

#### Event Management - 事件管理
- **Event Emission**: 事件发射
- **Listener Registration**: 监听器注册
- **Context Injection**: 上下文注入
- **Timing Control**: 时机控制

## 8. Error Handling & Monitoring - 错误处理与监控

### Sentry Integration (`src/services/sentry.ts`)

#### Error Tracking - 错误跟踪
- **Automatic Capture**: 自动捕获
- **Context Enrichment**: 上下文丰富
- **Performance Monitoring**: 性能监控
- **User Privacy**: 用户隐私保护

### VCR Service (`src/services/vcr.ts`)

#### Request Recording - 请求记录
- **API Call Recording**: API调用记录
- **Replay Functionality**: 重放功能
- **Testing Support**: 测试支持
- **Debug Assistance**: 调试辅助

## Service Integration Patterns - 服务集成模式

### 1. Dependency Injection - 依赖注入
```typescript
// Service composition
const modelManager = getModelManager()
const adapter = ModelAdapterFactory.createAdapter(modelProfile)
const mcpClients = await getClients()
```

### 2. Event-Driven Architecture - 事件驱动架构
```typescript
// Event emission
emitReminderEvent('session:startup', {
  agentId: toolUseContext.agentId,
  messages: messages.length,
  timestamp: Date.now()
})
```

### 3. Factory Pattern - 工厂模式
```typescript
// Adapter creation
const adapter = ModelAdapterFactory.createAdapter(modelProfile)
const request = adapter.createRequest(unifiedParams)
```

### 4. Observer Pattern - 观察者模式
```typescript
// File watching
await startAgentWatcher(() => {
  console.log('✅ Agent configurations hot-reloaded')
})
```

## Configuration Management - 配置管理

### Service Configuration - 服务配置
- **Provider Settings**: 提供商设置
- **Authentication Tokens**: 认证令牌
- **Connection Parameters**: 连接参数
- **Feature Flags**: 功能标志

### Environment Integration - 环境集成
- **Environment Variables**: 环境变量
- **Configuration Files**: 配置文件
- **Runtime Overrides**: 运行时覆盖
- **Validation Rules**: 验证规则

## Performance Optimization - 性能优化

### Caching Strategies - 缓存策略
- **Response Caching**: 响应缓存
- **Connection Pooling**: 连接池
- **Resource Reuse**: 资源重用
- **Lazy Loading**: 懒加载

### Monitoring & Metrics - 监控与指标
- **Performance Tracking**: 性能跟踪
- **Resource Usage**: 资源使用
- **Error Rates**: 错误率
- **Response Times**: 响应时间

## Extension Points - 扩展点

### Custom Providers - 自定义提供商
- **Provider Registration**: 提供商注册
- **Adapter Implementation**: 适配器实现
- **Configuration Schema**: 配置模式
- **Testing Framework**: 测试框架

### Service Plugins - 服务插件
- **Plugin Architecture**: 插件架构
- **Hook System**: 钩子系统
- **Event Handlers**: 事件处理器
- **Middleware Support**: 中间件支持
