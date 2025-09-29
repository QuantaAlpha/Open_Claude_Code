# Command System Module - 命令系统模块

## Overview - 概述

Kode的命令系统提供了丰富的内置命令和可扩展的自定义命令支持。采用模块化设计，支持动态加载、参数验证、权限控制和交互式界面，为用户提供强大的命令行功能。

## Architecture Components - 架构组件

## 1. Core Command System - 核心命令系统

### Command Interface (`src/commands.ts`)

#### Command Definition - 命令定义
```typescript
export interface Command {
  name: string
  description: string
  userFacingName: () => string
  isHidden?: boolean
  isEnabled?: () => Promise<boolean>
  execute: (args: string[], context: CommandContext) => Promise<CommandResult>
}

export interface CommandContext {
  cwd: string
  tools: Tool[]
  safeMode: boolean
  verbose: boolean
}
```

#### Command Registry - 命令注册表
```typescript
export async function getCommands(): Promise<Command[]> {
  const commands = [
    // Built-in commands
    ...BUILTIN_COMMANDS,
    // Custom commands
    ...await loadCustomCommands(),
    // MCP commands
    ...MCP_COMMANDS
  ]
  
  return commands.filter(cmd => !cmd.isHidden || shouldShowHidden())
}
```

### Command Execution Pipeline - 命令执行管道

#### 1. Command Parsing - 命令解析
```typescript
function parseCommand(input: string): ParsedCommand {
  const [command, ...args] = input.trim().split(/\s+/)
  return {
    name: command.startsWith('/') ? command.slice(1) : command,
    args,
    rawInput: input
  }
}
```

#### 2. Command Resolution - 命令解析
```typescript
function resolveCommand(name: string, commands: Command[]): Command | null {
  return commands.find(cmd => 
    cmd.name === name || 
    cmd.userFacingName().toLowerCase() === name.toLowerCase()
  )
}
```

#### 3. Permission Check - 权限检查
```typescript
async function checkCommandPermissions(
  command: Command, 
  context: CommandContext
): Promise<boolean> {
  if (command.isEnabled) {
    return await command.isEnabled()
  }
  return true
}
```

## 2. Built-in Commands - 内置命令

### System Commands - 系统命令

#### Help Command (`src/commands/help.tsx`)
```typescript
export default {
  name: 'help',
  description: 'Show available commands and usage information',
  userFacingName: () => 'Help',
  
  async execute(args: string[], context: CommandContext) {
    const commands = await getCommands()
    return {
      type: 'ui',
      component: <Help commands={commands} />
    }
  }
} satisfies Command
```

**Features - 功能特性**:
- **Command Listing**: 命令列表
- **Usage Examples**: 使用示例
- **Category Filtering**: 分类过滤
- **Search Functionality**: 搜索功能

#### Clear Command (`src/commands/clear.ts`)
```typescript
export default {
  name: 'clear',
  description: 'Clear the terminal screen',
  userFacingName: () => 'Clear',
  
  async execute() {
    await clearTerminal()
    return { type: 'success', message: 'Terminal cleared' }
  }
} satisfies Command
```

#### Doctor Command (`src/commands/doctor.ts`)
```typescript
export default {
  name: 'doctor',
  description: 'Run system diagnostics and health checks',
  userFacingName: () => 'Doctor',
  
  async execute() {
    return {
      type: 'ui',
      component: <Doctor onDone={() => {}} doctorMode={true} />
    }
  }
} satisfies Command
```

### Configuration Commands - 配置命令

#### Config Command (`src/commands/config.tsx`)
```typescript
export default {
  name: 'config',
  description: 'Manage application configuration',
  userFacingName: () => 'Config',
  
  async execute(args: string[]) {
    const [action, key, value] = args
    
    switch (action) {
      case 'get':
        return { type: 'data', data: getConfig(key) }
      case 'set':
        return { type: 'success', message: setConfig(key, value) }
      case 'list':
        return { type: 'ui', component: <Config /> }
      default:
        return { type: 'ui', component: <Config /> }
    }
  }
} satisfies Command
```

#### Model Command (`src/commands/model.tsx`)
```typescript
export default {
  name: 'model',
  description: 'Manage AI models and configurations',
  userFacingName: () => 'Model',
  
  async execute(args: string[]) {
    const [action, ...params] = args
    
    switch (action) {
      case 'list':
        return await listModels()
      case 'switch':
        return await switchModel(params[0])
      case 'status':
        return await getModelStatus()
      default:
        return {
          type: 'ui',
          component: <ModelConfig />
        }
    }
  }
} satisfies Command
```

### Agent Commands - 代理命令

#### Agents Command (`src/commands/agents.tsx`)
```typescript
export default {
  name: 'agents',
  description: 'Manage AI agents and configurations',
  userFacingName: () => 'Agents',
  
  async execute(args: string[]) {
    const [action, agentName] = args
    
    switch (action) {
      case 'list':
        return await listAgents()
      case 'info':
        return await getAgentInfo(agentName)
      case 'reload':
        return await reloadAgents()
      default:
        return {
          type: 'ui',
          component: <AgentManager />
        }
    }
  }
} satisfies Command
```

### Development Commands - 开发命令

#### Bug Command (`src/commands/bug.tsx`)
```typescript
export default {
  name: 'bug',
  description: 'Report a bug or issue',
  userFacingName: () => 'Bug Report',
  
  async execute() {
    return {
      type: 'ui',
      component: <Bug onDone={() => {}} />
    }
  }
} satisfies Command
```

#### Review Command (`src/commands/review.ts`)
```typescript
export default {
  name: 'review',
  description: 'Review code changes and provide feedback',
  userFacingName: () => 'Code Review',
  
  async execute(args: string[], context: CommandContext) {
    const [filePath] = args
    
    if (!filePath) {
      return { type: 'error', message: 'File path required' }
    }
    
    return await performCodeReview(filePath, context)
  }
} satisfies Command
```

### Session Commands - 会话命令

#### Resume Command (`src/commands/resume.tsx`)
```typescript
export default {
  name: 'resume',
  description: 'Resume a previous conversation',
  userFacingName: () => 'Resume',
  
  async execute(args: string[]) {
    const [identifier] = args
    
    if (identifier) {
      return await resumeSpecificConversation(identifier)
    }
    
    return {
      type: 'ui',
      component: <ResumeConversation />
    }
  }
} satisfies Command
```

#### Compact Command (`src/commands/compact.ts`)
```typescript
export default {
  name: 'compact',
  description: 'Compact conversation history to save tokens',
  userFacingName: () => 'Compact',
  
  async execute(args: string[], context: CommandContext) {
    const result = await compactConversation(context.messages)
    return {
      type: 'success',
      message: `Compacted ${result.removedMessages} messages, saved ${result.savedTokens} tokens`
    }
  }
} satisfies Command
```

### Monitoring Commands - 监控命令

#### Cost Command (`src/commands/cost.ts`)
```typescript
export default {
  name: 'cost',
  description: 'View API usage costs and statistics',
  userFacingName: () => 'Cost',
  
  async execute() {
    return {
      type: 'ui',
      component: <Cost />
    }
  }
} satisfies Command
```

#### Model Status Command (`src/commands/modelstatus.tsx`)
```typescript
export default {
  name: 'modelstatus',
  description: 'Check the status of AI models',
  userFacingName: () => 'Model Status',
  
  async execute() {
    return {
      type: 'ui',
      component: <ModelStatusDisplay />
    }
  }
} satisfies Command
```

## 3. MCP Commands - MCP命令

### MCP Command (`src/commands/mcp.ts`)

#### MCP Server Management - MCP服务器管理
```typescript
export default {
  name: 'mcp',
  description: 'Manage MCP servers and connections',
  userFacingName: () => 'MCP',
  
  async execute(args: string[]) {
    const [action, ...params] = args
    
    switch (action) {
      case 'list':
        return await listMCPServers()
      case 'add':
        return await addMCPServer(params)
      case 'remove':
        return await removeMCPServer(params[0])
      case 'status':
        return await getMCPStatus()
      default:
        return { type: 'error', message: 'Invalid MCP command' }
    }
  }
} satisfies Command
```

### Approved Tools Command (`src/commands/approvedTools.ts`)

#### Tool Permission Management - 工具权限管理
```typescript
export function handleListApprovedTools(cwd: string): string {
  const approvedTools = getApprovedTools(cwd)
  
  if (approvedTools.length === 0) {
    return 'No approved tools found.'
  }
  
  return `Approved tools:\n${approvedTools.map(tool => `  • ${tool}`).join('\n')}`
}

export function handleRemoveApprovedTool(toolName: string): {
  success: boolean
  message: string
} {
  try {
    removeApprovedTool(toolName)
    return {
      success: true,
      message: `Removed ${toolName} from approved tools`
    }
  } catch (error) {
    return {
      success: false,
      message: `Failed to remove ${toolName}: ${error.message}`
    }
  }
}
```

## 4. Custom Commands - 自定义命令

### Custom Command Service (`src/services/customCommands.ts`)

#### Dynamic Command Loading - 动态命令加载
```typescript
export interface CustomCommand {
  name: string
  description: string
  content: string
  parameters?: CommandParameter[]
}

export interface CommandParameter {
  name: string
  type: 'string' | 'number' | 'boolean'
  required: boolean
  description: string
  default?: any
}

export async function loadCustomCommands(): Promise<Command[]> {
  const commandFiles = await findCustomCommandFiles()
  const commands: Command[] = []
  
  for (const file of commandFiles) {
    const command = await parseCustomCommand(file)
    if (command) {
      commands.push(createCommandFromCustom(command))
    }
  }
  
  return commands
}
```

#### Markdown-based Commands - 基于Markdown的命令
```markdown
---
name: deploy
description: Deploy the application to production
parameters:
  - name: environment
    type: string
    required: true
    description: Target environment (staging/production)
  - name: force
    type: boolean
    required: false
    default: false
    description: Force deployment without confirmation
---

# Deploy Command

This command deploys the application to the specified environment.

## Usage

```bash
/deploy staging
/deploy production --force
```

## Implementation

The deployment process includes:
1. Building the application
2. Running tests
3. Uploading to target environment
4. Health checks
```

#### Command Execution - 命令执行
```typescript
function createCommandFromCustom(customCommand: CustomCommand): Command {
  return {
    name: customCommand.name,
    description: customCommand.description,
    userFacingName: () => customCommand.name,
    
    async execute(args: string[], context: CommandContext) {
      const parsedArgs = parseCommandArgs(args, customCommand.parameters)
      
      return await executeCustomCommand(
        customCommand.content,
        parsedArgs,
        context
      )
    }
  }
}
```

## 5. Terminal Setup Commands - 终端设置命令

### Terminal Setup (`src/commands/terminalSetup.ts`)

#### Shell Integration - Shell集成
```typescript
export default {
  name: 'setup',
  description: 'Set up terminal integration and key bindings',
  userFacingName: () => 'Setup',
  
  async execute(args: string[]) {
    const [feature] = args
    
    switch (feature) {
      case 'keybindings':
        return await setupKeyBindings()
      case 'shell':
        return await setupShellIntegration()
      case 'completions':
        return await setupCompletions()
      default:
        return await runFullSetup()
    }
  }
} satisfies Command
```

#### Key Binding Setup - 键绑定设置
```typescript
export async function setupKeyBindings(): Promise<CommandResult> {
  const shell = detectShell()
  
  switch (shell) {
    case 'zsh':
      return await setupZshKeyBindings()
    case 'bash':
      return await setupBashKeyBindings()
    case 'fish':
      return await setupFishKeyBindings()
    default:
      return {
        type: 'warning',
        message: `Unsupported shell: ${shell}`
      }
  }
}
```

## 6. Authentication Commands - 认证命令

### Login Command (`src/commands/login.tsx`)

#### OAuth Authentication - OAuth认证
```typescript
export default {
  name: 'login',
  description: 'Authenticate with AI providers',
  userFacingName: () => 'Login',
  
  async execute(args: string[]) {
    const [provider] = args
    
    if (provider) {
      return await loginToProvider(provider)
    }
    
    return {
      type: 'ui',
      component: <Login />
    }
  }
} satisfies Command
```

### Logout Command (`src/commands/logout.tsx`)

#### Session Termination - 会话终止
```typescript
export default {
  name: 'logout',
  description: 'Sign out from AI providers',
  userFacingName: () => 'Logout',
  
  async execute(args: string[]) {
    const [provider] = args
    
    if (provider) {
      return await logoutFromProvider(provider)
    }
    
    return await logoutFromAllProviders()
  }
} satisfies Command
```

## 7. Utility Commands - 实用命令

### Context Visualization (`src/commands/ctx_viz.ts`)

#### Context Analysis - 上下文分析
```typescript
export default {
  name: 'ctx',
  description: 'Visualize current context and project information',
  userFacingName: () => 'Context',
  
  async execute() {
    const context = await getContext()
    const visualization = generateContextVisualization(context)
    
    return {
      type: 'data',
      data: visualization
    }
  }
} satisfies Command
```

### Listen Command (`src/commands/listen.ts`)

#### Background Monitoring - 后台监控
```typescript
export default {
  name: 'listen',
  description: 'Start background monitoring for file changes',
  userFacingName: () => 'Listen',
  
  async execute(args: string[]) {
    const [pattern] = args
    
    return await startFileWatcher(pattern || '**/*')
  }
} satisfies Command
```

## 8. Command Execution Patterns - 命令执行模式

### Synchronous Commands - 同步命令
```typescript
// Simple data return
async execute() {
  const data = await getData()
  return { type: 'data', data }
}
```

### Asynchronous Commands - 异步命令
```typescript
// Long-running operations
async execute() {
  const operation = startLongOperation()
  
  return {
    type: 'async',
    operation,
    onProgress: (progress) => updateProgress(progress),
    onComplete: (result) => handleComplete(result)
  }
}
```

### Interactive Commands - 交互式命令
```typescript
// UI component rendering
async execute() {
  return {
    type: 'ui',
    component: <InteractiveComponent onDone={handleDone} />
  }
}
```

### Streaming Commands - 流式命令
```typescript
// Real-time data streaming
async *execute() {
  const stream = createDataStream()
  
  for await (const chunk of stream) {
    yield { type: 'chunk', data: chunk }
  }
  
  return { type: 'complete' }
}
```

## 9. Command Discovery & Help - 命令发现与帮助

### Command Completion - 命令补全
```typescript
export function getCommandCompletions(
  input: string,
  commands: Command[]
): Completion[] {
  const query = input.toLowerCase()
  
  return commands
    .filter(cmd => 
      cmd.name.toLowerCase().includes(query) ||
      cmd.description.toLowerCase().includes(query)
    )
    .map(cmd => ({
      value: cmd.name,
      description: cmd.description,
      type: 'command'
    }))
}
```

### Dynamic Help Generation - 动态帮助生成
```typescript
export function generateCommandHelp(command: Command): HelpContent {
  return {
    name: command.name,
    description: command.description,
    usage: generateUsageString(command),
    examples: generateExamples(command),
    parameters: extractParameters(command)
  }
}
```

## 10. Error Handling & Validation - 错误处理与验证

### Command Validation - 命令验证
```typescript
export function validateCommand(
  command: Command,
  args: string[]
): ValidationResult {
  const errors: string[] = []
  
  // Check required parameters
  const requiredParams = getRequiredParameters(command)
  if (args.length < requiredParams.length) {
    errors.push(`Missing required parameters: ${requiredParams.slice(args.length).join(', ')}`)
  }
  
  // Validate parameter types
  for (let i = 0; i < args.length; i++) {
    const param = getParameterAt(command, i)
    if (param && !validateParameterType(args[i], param.type)) {
      errors.push(`Invalid type for parameter ${param.name}: expected ${param.type}`)
    }
  }
  
  return {
    valid: errors.length === 0,
    errors
  }
}
```

### Error Recovery - 错误恢复
```typescript
export async function executeCommandSafely(
  command: Command,
  args: string[],
  context: CommandContext
): Promise<CommandResult> {
  try {
    const validation = validateCommand(command, args)
    if (!validation.valid) {
      return {
        type: 'error',
        message: validation.errors.join('\n')
      }
    }
    
    return await command.execute(args, context)
  } catch (error) {
    logError(`Command execution failed: ${command.name}`, error)
    
    return {
      type: 'error',
      message: `Command failed: ${error.message}`,
      recovery: generateRecoveryOptions(command, error)
    }
  }
}
```

## 11. Performance & Optimization - 性能与优化

### Command Caching - 命令缓存
```typescript
const commandCache = new Map<string, CommandResult>()

export async function executeWithCache(
  command: Command,
  args: string[],
  context: CommandContext
): Promise<CommandResult> {
  const cacheKey = generateCacheKey(command.name, args)
  
  if (commandCache.has(cacheKey)) {
    return commandCache.get(cacheKey)!
  }
  
  const result = await command.execute(args, context)
  
  if (result.cacheable !== false) {
    commandCache.set(cacheKey, result)
  }
  
  return result
}
```

### Lazy Loading - 懒加载
```typescript
export async function loadCommandsLazily(): Promise<Command[]> {
  const commandModules = await Promise.all([
    import('./commands/help'),
    import('./commands/config'),
    import('./commands/model'),
    // ... other commands
  ])
  
  return commandModules.map(module => module.default)
}
```

## Extension Points - 扩展点

### Custom Command Development - 自定义命令开发
- **Markdown Templates**: Markdown模板
- **Parameter Validation**: 参数验证
- **Context Access**: 上下文访问
- **UI Integration**: UI集成

### Plugin Architecture - 插件架构
- **Command Registration**: 命令注册
- **Hook System**: 钩子系统
- **Event Handling**: 事件处理
- **Resource Management**: 资源管理
