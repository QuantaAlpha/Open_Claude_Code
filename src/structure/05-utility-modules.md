# Utility Modules - 工具类模块

## Overview - 概述

Kode的工具类模块提供了系统运行所需的核心基础设施，包括配置管理、权限系统、状态管理、文件操作、网络通信、调试工具等。这些模块采用模块化设计，提供了可重用的功能组件和工具函数。

## Architecture Components - 架构组件

## 1. Configuration Management - 配置管理

### Config System (`src/utils/config.ts`)

#### Hierarchical Configuration - 分层配置系统
```typescript
export type GlobalConfig = {
  // Authentication
  anthropicApiKey?: string
  openaiApiKey?: string
  
  // Model Management
  modelProfiles: ModelProfile[]
  modelPointers: ModelPointers
  
  // UI Preferences
  theme: ThemeNames
  verbose: boolean
  
  // System Settings
  primaryProvider: ProviderType
  autoUpdater: AutoUpdaterStatus
  notificationChannel: NotificationChannel
}
```

#### Configuration Hierarchy - 配置层次
1. **Environment Variables** - 环境变量
2. **Global Config** (`~/.kode.json`) - 全局配置
3. **Project Config** (`./.kode.json`) - 项目配置
4. **Runtime Overrides** - 运行时覆盖

#### Key Features - 关键特性
- **Type Safety**: TypeScript类型安全
- **Validation**: 配置验证
- **Migration**: 配置迁移
- **Hot Reload**: 热重载支持

### Model Management (`src/utils/model.ts`)

#### ModelManager Class - 模型管理器类
```typescript
export class ModelManager {
  private config: any
  private modelProfiles: ModelProfile[]

  constructor(config: any) {
    this.config = config
    this.modelProfiles = config.modelProfiles || []
  }

  getCurrentModel(): string | null
  getModelName(pointer: ModelPointerType): string
  resolveModelWithInfo(modelOrPointer: string | ModelPointerType): ModelResolution
}
```

#### Model Profile System - 模型配置文件系统
```typescript
export type ModelProfile = {
  name: string
  modelName: string
  provider: ProviderType
  apiKey?: string
  baseURL?: string
  isActive: boolean
  reasoningEffort?: 'low' | 'medium' | 'high'
  maxTokens?: number
}
```

#### Features - 功能特性
- **Multi-Provider Support**: 多提供商支持
- **Dynamic Switching**: 动态切换
- **Profile Management**: 配置文件管理
- **Capability Detection**: 能力检测

## 2. State Management - 状态管理

### Global State (`src/utils/state.ts`)

#### Application State - 应用状态
```typescript
// Current working directory management
export function getCwd(): string
export async function setCwd(newCwd: string): Promise<void>
export function setOriginalCwd(cwd: string): void

// Session state
export function getSessionId(): string
export function generateSessionId(): string
```

#### State Persistence - 状态持久化
- **Session State**: 会话状态
- **Working Directory**: 工作目录
- **User Preferences**: 用户偏好
- **Cache Management**: 缓存管理

### Session State (`src/utils/sessionState.ts`)

#### Session Management - 会话管理
```typescript
export interface SessionState {
  sessionId: string
  startTime: number
  lastActivity: number
  messageCount: number
  toolUsageCount: number
}

export function getSessionState(): SessionState
export function setSessionState(state: Partial<SessionState>): void
```

## 3. Permission System - 权限系统

### Permission Management (`src/permissions.ts`)

#### Permission Checking - 权限检查
```typescript
export async function hasPermissionsToUseTool(
  tool: Tool,
  input: any,
  context: ToolUseContext,
  assistantMessage: AssistantMessage
): Promise<{ result: boolean; message?: string }>
```

#### Permission Modes - 权限模式
- **Safe Mode**: 安全模式 - 严格权限检查
- **Permissive Mode**: 宽松模式 - 自动批准安全操作
- **Interactive Mode**: 交互模式 - 用户确认

#### Filesystem Permissions (`src/utils/permissions/filesystem.ts`)

#### File Access Control - 文件访问控制
```typescript
export function grantReadPermissionForOriginalDir(): void
export function hasReadPermission(filePath: string): boolean
export function hasWritePermission(filePath: string): boolean
```

## 4. File Operations - 文件操作

### File Utilities (`src/utils/file.ts`)

#### File System Operations - 文件系统操作
```typescript
// File reading with encoding detection
export async function readFileWithEncoding(filePath: string): Promise<string>

// Safe file operations
export async function writeFileAtomic(filePath: string, content: string): Promise<void>
export async function backupFile(filePath: string): Promise<string>

// File metadata
export function getFileStats(filePath: string): Promise<FileStats>
export function isTextFile(filePath: string): boolean
```

#### Features - 功能特性
- **Encoding Detection**: 编码检测
- **Atomic Operations**: 原子操作
- **Backup Support**: 备份支持
- **Error Handling**: 错误处理

### Secure File Operations (`src/utils/secureFile.ts`)

#### Security Features - 安全特性
- **Path Validation**: 路径验证
- **Access Control**: 访问控制
- **Sanitization**: 输入清理
- **Audit Logging**: 审计日志

## 5. Network & HTTP - 网络与HTTP

### HTTP Utilities (`src/utils/http.ts`)

#### HTTP Client - HTTP客户端
```typescript
export interface HttpOptions {
  timeout?: number
  retries?: number
  headers?: Record<string, string>
  proxy?: string
}

export async function httpGet(url: string, options?: HttpOptions): Promise<string>
export async function httpPost(url: string, data: any, options?: HttpOptions): Promise<any>
```

#### Features - 功能特性
- **Timeout Management**: 超时管理
- **Retry Logic**: 重试逻辑
- **Proxy Support**: 代理支持
- **Error Handling**: 错误处理

### Browser Integration (`src/utils/browser.ts`)

#### Browser Operations - 浏览器操作
```typescript
export async function openBrowser(url: string): Promise<void>
export function detectBrowser(): string | null
export function createOAuthUrl(params: OAuthParams): string
```

## 6. Data Processing - 数据处理

### JSON Utilities (`src/utils/json.ts`)

#### Safe JSON Operations - 安全JSON操作
```typescript
export function safeParseJSON<T>(jsonString: string): T | null
export function safeStringifyJSON(obj: any, indent?: number): string
export function validateJSONSchema(data: any, schema: any): boolean
```

### Array Utilities (`src/utils/array.ts`)

#### Array Processing - 数组处理
```typescript
export function chunk<T>(array: T[], size: number): T[][]
export function unique<T>(array: T[]): T[]
export function groupBy<T, K>(array: T[], keyFn: (item: T) => K): Map<K, T[]>
```

### Markdown Processing (`src/utils/markdown.ts`)

#### Markdown Utilities - Markdown工具
```typescript
export function parseMarkdown(content: string): MarkdownAST
export function renderMarkdown(ast: MarkdownAST): string
export function extractCodeBlocks(content: string): CodeBlock[]
export function applyMarkdown(text: string): React.ReactNode
```

## 7. Debugging & Logging - 调试与日志

### Debug Logger (`src/utils/debugLogger.ts`)

#### Structured Logging - 结构化日志
```typescript
export interface DebugLogger {
  api(event: string, data?: any): void
  flow(event: string, data?: any): void
  error(event: string, data?: any): void
  performance(event: string, data?: any): void
}

export function initDebugLogger(): void
export const debug: DebugLogger
```

#### Log Categories - 日志分类
- **API Calls**: API调用
- **Flow Control**: 流程控制
- **Error Tracking**: 错误跟踪
- **Performance**: 性能监控

### Log Management (`src/utils/log.ts`)

#### Log File Management - 日志文件管理
```typescript
export function getLogPath(type: 'messages' | 'errors'): string
export function writeLog(type: string, content: any): Promise<void>
export function loadLogList(logDir: string): Promise<LogEntry[]>
export function cleanupOldLogs(maxAge: number): Promise<void>
```

#### Features - 功能特性
- **Structured Logging**: 结构化日志
- **Log Rotation**: 日志轮转
- **Compression**: 压缩存储
- **Search Support**: 搜索支持

## 8. Performance & Optimization - 性能与优化

### Token Management (`src/utils/tokens.ts`)

#### Token Counting - 令牌计数
```typescript
export function countTokens(text: string, model?: string): number
export function estimateTokens(messages: Message[]): number
export function optimizeTokenUsage(content: string): string
```

### Memory Management (`src/utils/generators.ts`)

#### Generator Utilities - 生成器工具
```typescript
export async function* all<T>(
  generators: AsyncGenerator<T>[],
  concurrency: number = 10
): AsyncGenerator<T>

export async function lastX<T>(generator: AsyncGenerator<T>): Promise<T>
export async function* takeWhile<T>(
  generator: AsyncGenerator<T>,
  predicate: (item: T) => boolean
): AsyncGenerator<T>
```

### Auto Compaction (`src/utils/autoCompactCore.ts`)

#### Memory Optimization - 内存优化
```typescript
export async function checkAutoCompact(
  messages: Message[],
  toolUseContext: any
): Promise<{ messages: Message[]; wasCompacted: boolean }>

export async function executeAutoCompact(
  messages: Message[],
  toolUseContext: any
): Promise<Message[]>
```

## 9. System Integration - 系统集成

### Terminal Utilities (`src/utils/terminal.ts`)

#### Terminal Operations - 终端操作
```typescript
export function clearTerminal(): Promise<void>
export function setTerminalTitle(title: string): void
export function getTerminalSize(): { columns: number; rows: number }
export function supportsTrueColor(): boolean
```

### Environment Detection (`src/utils/env.ts`)

#### Environment Information - 环境信息
```typescript
export function getOperatingSystem(): 'windows' | 'macos' | 'linux'
export function getShellType(): string
export function isRunningInCI(): boolean
export function getEnvironmentInfo(): EnvironmentInfo
```

### Git Integration (`src/utils/git.ts`)

#### Git Operations - Git操作
```typescript
export async function getGitStatus(): Promise<GitStatus>
export async function getGitBranch(): Promise<string>
export async function getGitCommitHash(): Promise<string>
export function isGitRepository(): boolean
```

## 10. Agent & Command Systems - 代理与命令系统

### Agent Management (`src/utils/agentLoader.ts`)

#### Dynamic Agent Loading - 动态代理加载
```typescript
export interface AgentConfig {
  name: string
  description: string
  systemPrompt?: string
  model_name?: string
  tools?: string[] | '*'
}

export async function getAgentByType(type: string): Promise<AgentConfig | null>
export async function getAvailableAgentTypes(): Promise<string[]>
export async function startAgentWatcher(callback: () => void): Promise<void>
```

#### Agent Discovery - 代理发现
- **Built-in Agents**: 内置代理
- **User Agents** (`~/.kode/agents/`) - 用户代理
- **Project Agents** (`./.kode/agents/`) - 项目代理
- **Hot Reload**: 热重载支持

### Command Utilities (`src/utils/commands.ts`)

#### Command Processing - 命令处理
```typescript
export function parseCommand(input: string): ParsedCommand
export function validateCommand(command: ParsedCommand): boolean
export function executeCommand(command: ParsedCommand): Promise<CommandResult>
```

## 11. Storage & Persistence - 存储与持久化

### Todo Storage (`src/utils/todoStorage.ts`)

#### Task Management - 任务管理
```typescript
export interface TodoItem {
  id: string
  content: string
  status: 'pending' | 'in_progress' | 'completed' | 'cancelled'
  createdAt: number
  updatedAt: number
}

export function saveTodos(todos: TodoItem[]): Promise<void>
export function loadTodos(): Promise<TodoItem[]>
```

### Agent Storage (`src/utils/agentStorage.ts`)

#### Agent Data Persistence - 代理数据持久化
```typescript
export function generateAgentId(): string
export function saveAgentData(agentId: string, data: any): Promise<void>
export function loadAgentData(agentId: string): Promise<any>
```

### Expert Chat Storage (`src/utils/expertChatStorage.ts`)

#### Expert Consultation History - 专家咨询历史
```typescript
export interface ExpertChatSession {
  id: string
  expertModel: string
  messages: Message[]
  createdAt: number
}

export function saveExpertChat(session: ExpertChatSession): Promise<void>
export function loadExpertChats(): Promise<ExpertChatSession[]>
```

## 12. Validation & Error Handling - 验证与错误处理

### Validation Utilities (`src/utils/validate.ts`)

#### Input Validation - 输入验证
```typescript
export function validateEmail(email: string): boolean
export function validateUrl(url: string): boolean
export function validateFilePath(path: string): boolean
export function sanitizeInput(input: string): string
```

### Error Management (`src/utils/errors.ts`)

#### Error Types - 错误类型
```typescript
export class ConfigParseError extends Error {
  constructor(message: string, public configPath: string) {
    super(message)
    this.name = 'ConfigParseError'
  }
}

export class ToolExecutionError extends Error {
  constructor(message: string, public toolName: string) {
    super(message)
    this.name = 'ToolExecutionError'
  }
}
```

## 13. Search & Matching - 搜索与匹配

### Fuzzy Matching (`src/utils/fuzzyMatcher.ts`)

#### Fuzzy Search - 模糊搜索
```typescript
export interface FuzzyMatch {
  item: string
  score: number
  indices: number[]
}

export function fuzzyMatch(query: string, items: string[]): FuzzyMatch[]
export function advancedFuzzyMatch(query: string, items: any[], options: FuzzyOptions): FuzzyMatch[]
```

### Advanced Fuzzy Matcher (`src/utils/advancedFuzzyMatcher.ts`)

#### Enhanced Search - 增强搜索
- **Multi-field Search**: 多字段搜索
- **Weighted Scoring**: 加权评分
- **Context Awareness**: 上下文感知
- **Performance Optimization**: 性能优化

## 14. System Utilities - 系统工具

### Auto Updater (`src/utils/autoUpdater.ts`)

#### Update Management - 更新管理
```typescript
export async function getLatestVersion(): Promise<string | null>
export async function checkForUpdates(): Promise<UpdateInfo>
export async function getUpdateCommandSuggestions(): Promise<string[]>
export function assertMinVersion(): void
```

### Cleanup Utilities (`src/utils/cleanup.ts`)

#### Resource Cleanup - 资源清理
```typescript
export function cleanupOldMessageFilesInBackground(): void
export function cleanupTempFiles(): Promise<void>
export function cleanupCache(): Promise<void>
```

### Persistent Shell (`src/utils/PersistentShell.ts`)

#### Shell Session Management - Shell会话管理
```typescript
export class PersistentShell {
  private static instance: PersistentShell
  
  static getInstance(): PersistentShell
  async execute(command: string): Promise<ExecutionResult>
  close(): void
}
```

## Integration Patterns - 集成模式

### 1. Singleton Pattern - 单例模式
```typescript
// Persistent shell instance
const shell = PersistentShell.getInstance()

// Model manager instance
const modelManager = getModelManager()
```

### 2. Factory Pattern - 工厂模式
```typescript
// Configuration factory
const config = createConfig(configPath)

// Logger factory
const logger = createLogger(options)
```

### 3. Observer Pattern - 观察者模式
```typescript
// File watching
await startAgentWatcher(() => {
  console.log('Agent configurations reloaded')
})
```

### 4. Strategy Pattern - 策略模式
```typescript
// Different matching strategies
const matcher = createMatcher(strategy)
const results = matcher.match(query, items)
```

## Performance Considerations - 性能考虑

### Optimization Strategies - 优化策略
- **Lazy Loading**: 懒加载
- **Memoization**: 记忆化
- **Caching**: 缓存
- **Debouncing**: 防抖
- **Throttling**: 节流

### Resource Management - 资源管理
- **Memory Usage**: 内存使用
- **File Handles**: 文件句柄
- **Network Connections**: 网络连接
- **Process Management**: 进程管理

## Testing Support - 测试支持

### Test Utilities - 测试工具
- **Mock Factories**: 模拟工厂
- **Test Fixtures**: 测试夹具
- **Assertion Helpers**: 断言助手
- **Integration Testing**: 集成测试
