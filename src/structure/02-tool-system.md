# Tool System Module - 工具系统模块

## Overview - 概述

Kode的工具系统是其核心功能的基础，提供了18个内置工具和可扩展的第三方工具集成能力。采用标准化的工具接口和异步生成器模式，支持并发执行、权限管理和实时UI更新。

## Tool Architecture - 工具架构

### Core Tool Interface - 核心工具接口

```typescript
export interface Tool<TInput extends z.ZodObject<any> = z.ZodObject<any>, TOutput = any> {
  name: string                                    // 工具名称
  description?: () => Promise<string>             // 工具描述
  inputSchema: TInput                            // 输入模式验证
  prompt: (options?: { safeMode?: boolean }) => Promise<string>  // 系统提示
  isEnabled: () => Promise<boolean>              // 启用状态检查
  isReadOnly: () => boolean                      // 只读工具标识
  isConcurrencySafe: () => boolean              // 并发安全标识
  needsPermissions: (input?: z.infer<TInput>) => boolean  // 权限需求
  call: (input: z.infer<TInput>, context: ToolUseContext) => AsyncGenerator<...>  // 工具执行
}
```

### Tool Categories - 工具分类

## 1. File System Tools - 文件系统工具

### FileReadTool (`src/tools/FileReadTool/`)
- **功能**: 读取文件内容
- **特性**: 支持大文件分页、编码检测、二进制文件处理
- **权限**: 需要文件读取权限
- **并发**: 安全，只读操作

### FileWriteTool (`src/tools/FileWriteTool/`)
- **功能**: 创建和写入文件
- **特性**: 支持目录自动创建、备份机制
- **权限**: 需要文件写入权限
- **并发**: 不安全，写操作互斥

### FileEditTool (`src/tools/FileEditTool/`)
- **功能**: 编辑现有文件
- **特性**: 精确的字符串替换、多处编辑支持
- **权限**: 需要文件修改权限
- **并发**: 不安全，修改操作互斥

### MultiEditTool (`src/tools/MultiEditTool/`)
- **功能**: 单文件多处编辑
- **特性**: 原子性操作、编辑冲突检测
- **权限**: 需要文件修改权限
- **并发**: 不安全，批量修改互斥

### GlobTool (`src/tools/GlobTool/`)
- **功能**: 文件模式匹配搜索
- **特性**: 支持复杂glob模式、递归搜索
- **权限**: 需要目录读取权限
- **并发**: 安全，只读操作

### GrepTool (`src/tools/GrepTool/`)
- **功能**: 文本内容搜索
- **特性**: 正则表达式支持、上下文行显示
- **权限**: 需要文件读取权限
- **并发**: 安全，只读操作

### LSTool (`src/tools/lsTool/`)
- **功能**: 目录内容列表
- **特性**: 详细文件信息、过滤选项
- **权限**: 需要目录读取权限
- **并发**: 安全，只读操作

## 2. System Execution Tools - 系统执行工具

### BashTool (`src/tools/BashTool/`)
- **功能**: 执行系统命令
- **特性**: 
  - 实时输出流
  - 超时控制
  - 工作目录管理
  - 环境变量支持
- **权限**: 需要系统执行权限
- **并发**: 不安全，系统资源竞争

```typescript
const inputSchema = z.object({
  command: z.string().describe('Shell command to execute'),
  timeout: z.number().optional().describe('Timeout in seconds')
})
```

## 3. AI Integration Tools - AI集成工具

### TaskTool (`src/tools/TaskTool/`)
- **功能**: 子任务委托给专门的AI代理
- **特性**:
  - 多代理类型支持
  - 模型选择
  - 工具过滤
  - 独立会话管理
- **权限**: 继承父会话权限
- **并发**: 安全，独立执行上下文

### AskExpertModelTool (`src/tools/AskExpertModelTool/`)
- **功能**: 咨询专家模型
- **特性**: 专门模型调用、上下文隔离
- **权限**: 需要模型访问权限
- **并发**: 安全，独立API调用

### ArchitectTool (`src/tools/ArchitectTool/`)
- **功能**: 系统架构分析和设计
- **特性**: 
  - 限制工具集（仅文件系统工具）
  - 专门的系统提示
  - 架构分析能力
- **权限**: 需要文件系统访问权限
- **并发**: 不安全，可能修改文件

## 4. Data Management Tools - 数据管理工具

### MemoryReadTool (`src/tools/MemoryReadTool/`)
- **功能**: 读取持久化记忆
- **特性**: 结构化数据存储、查询能力
- **权限**: 需要数据读取权限
- **并发**: 安全，只读操作
- **限制**: 仅限内部用户

### MemoryWriteTool (`src/tools/MemoryWriteTool/`)
- **功能**: 写入持久化记忆
- **特性**: 数据持久化、版本控制
- **权限**: 需要数据写入权限
- **并发**: 不安全，写操作互斥
- **限制**: 仅限内部用户

### TodoWriteTool (`src/tools/TodoWriteTool/`)
- **功能**: 任务列表管理
- **特性**: 任务状态跟踪、批量操作
- **权限**: 需要数据写入权限
- **并发**: 不安全，状态修改互斥

## 5. Web Integration Tools - Web集成工具

### WebSearchTool (`src/tools/WebSearchTool/`)
- **功能**: 网络搜索
- **特性**: 
  - 多搜索引擎支持
  - 结果过滤和排序
  - 缓存机制
- **权限**: 需要网络访问权限
- **并发**: 安全，独立网络请求

### URLFetcherTool (`src/tools/URLFetcherTool/`)
- **功能**: 网页内容获取
- **特性**:
  - HTML到Markdown转换
  - 缓存机制
  - 错误重试
- **权限**: 需要网络访问权限
- **并发**: 安全，独立网络请求

## 6. Development Tools - 开发工具

### NotebookReadTool (`src/tools/NotebookReadTool/`)
- **功能**: Jupyter Notebook读取
- **特性**: 单元格解析、元数据提取
- **权限**: 需要文件读取权限
- **并发**: 安全，只读操作

### NotebookEditTool (`src/tools/NotebookEditTool/`)
- **功能**: Jupyter Notebook编辑
- **特性**: 单元格修改、结构保持
- **权限**: 需要文件修改权限
- **并发**: 不安全，修改操作互斥

## 7. Utility Tools - 实用工具

### ThinkTool (`src/tools/ThinkTool/`)
- **功能**: 思考过程记录
- **特性**: 思维过程可视化、调试辅助
- **权限**: 无需特殊权限
- **并发**: 安全，纯记录操作

## Tool Execution Pipeline - 工具执行管道

### 1. Input Validation - 输入验证
```typescript
const isValidInput = tool.inputSchema.safeParse(input)
if (!isValidInput.success) {
  // 返回验证错误
}
```

### 2. Permission Check - 权限检查
```typescript
const permissionResult = await canUseTool(tool, normalizedInput, context, assistantMessage)
if (permissionResult.result === false) {
  // 返回权限拒绝
}
```

### 3. Tool Execution - 工具执行
```typescript
const generator = tool.call(normalizedInput as never, context)
for await (const result of generator) {
  switch (result.type) {
    case 'result':
      // 处理最终结果
    case 'progress':
      // 处理进度更新
  }
}
```

### 4. Concurrency Management - 并发管理

#### Read-only Tools Concurrency - 只读工具并发
```typescript
const canRunConcurrently = toolUseMessages.every(msg =>
  toolUseContext.options.tools.find(t => t.name === msg.name)?.isReadOnly()
)
```

#### Serial Execution - 串行执行
- 写操作工具必须串行执行
- 系统资源竞争的工具串行执行
- 有状态依赖的工具串行执行

## Tool Development Guide - 工具开发指南

### 1. Basic Tool Structure - 基本工具结构
```typescript
// MyTool.tsx
import { z } from 'zod'
import { Tool } from '@tool'

const inputSchema = z.object({
  param1: z.string().describe('Parameter description'),
  param2: z.number().optional().describe('Optional parameter')
})

export const MyTool = {
  name: 'MyTool',
  inputSchema,
  
  async description() {
    return 'Tool description'
  },
  
  async isEnabled() {
    return true
  },
  
  isReadOnly() {
    return true  // or false for write operations
  },
  
  isConcurrencySafe() {
    return true  // or false if not thread-safe
  },
  
  needsPermissions() {
    return false  // or true if requires permissions
  },
  
  async *call(input, context) {
    // Tool implementation
    yield {
      type: 'result',
      data: result,
      resultForAssistant: 'Formatted result for AI'
    }
  },
  
  async prompt() {
    return 'System prompt for this tool'
  }
} satisfies Tool<typeof inputSchema>
```

### 2. Progress Reporting - 进度报告
```typescript
async *call(input, context) {
  // Report progress
  yield {
    type: 'progress',
    content: <ProgressComponent />,
    normalizedMessages: [],
    tools: []
  }
  
  // Final result
  yield {
    type: 'result',
    data: finalResult
  }
}
```

### 3. Error Handling - 错误处理
```typescript
async *call(input, context) {
  try {
    // Tool logic
  } catch (error) {
    throw new Error(`Tool execution failed: ${error.message}`)
  }
}
```

## MCP Tool Integration - MCP工具集成

### MCP Tool Registry - MCP工具注册表
```typescript
const MCP_TOOLS: Tool[] = [
  TaskTool,
  BashTool,
  FileEditTool,
  FileReadTool,
  GlobTool,
  GrepTool,
  FileWriteTool,
  LSTool,
]
```

### Third-party Tool Support - 第三方工具支持
- **Dynamic Loading**: 动态工具加载
- **Schema Validation**: 模式验证
- **Permission Integration**: 权限系统集成
- **UI Component Support**: UI组件支持

## Performance Considerations - 性能考虑

### Tool Execution Optimization - 工具执行优化
- **Lazy Loading**: 工具懒加载
- **Resource Pooling**: 资源池管理
- **Timeout Management**: 超时管理
- **Memory Management**: 内存管理

### Caching Strategies - 缓存策略
- **Result Caching**: 结果缓存
- **Input Validation Caching**: 输入验证缓存
- **Permission Check Caching**: 权限检查缓存
