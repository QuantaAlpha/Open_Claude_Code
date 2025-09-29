# UI Components Module - UI组件模块

## Overview - 概述

Kode的UI组件系统基于React和Ink构建，提供了丰富的终端界面组件。采用组件化架构，支持主题系统、响应式布局、实时更新和交互式操作，为用户提供现代化的终端体验。

## Architecture Components - 架构组件

## 1. Core UI Framework - 核心UI框架

### React + Ink Integration - React + Ink集成

#### Terminal Rendering Engine - 终端渲染引擎
```typescript
// Entry point rendering
const { render } = await import('ink')
render(
  <REPL
    commands={commands}
    tools={tools}
    safeMode={safe}
    mcpClients={mcpClients}
    isDefaultModel={isDefaultModel}
  />,
  renderContext
)
```

#### Key Features - 关键特性
- **Component-based Architecture**: 组件化架构
- **Virtual DOM**: 虚拟DOM渲染
- **State Management**: 状态管理
- **Event Handling**: 事件处理
- **Layout System**: 布局系统

### Theme System (`src/utils/theme.ts`)

#### Theme Configuration - 主题配置
```typescript
export interface Theme {
  primary: string      // 主色调
  secondary: string    // 次色调
  success: string      // 成功色
  warning: string      // 警告色
  error: string        // 错误色
  info: string         // 信息色
  text: string         // 文本色
  background: string   // 背景色
  kode: string         // 品牌色
}
```

#### Theme Support - 主题支持
- **Dark Theme**: 深色主题
- **Light Theme**: 浅色主题
- **Custom Themes**: 自定义主题
- **Dynamic Switching**: 动态切换

## 2. Core Screen Components - 核心屏幕组件

### REPL Screen (`src/screens/REPL.tsx`)

#### Main Interactive Interface - 主交互界面
```typescript
export function REPL({
  commands,
  safeMode,
  debug = false,
  initialForkNumber = 0,
  initialPrompt,
  messageLogName,
  shouldShowPromptInput,
  tools,
  verbose,
  initialMessages,
  mcpClients = [],
  isDefaultModel = true
}: Props): React.ReactNode
```

#### Key Features - 关键特性
- **Message Display**: 消息显示
- **Input Handling**: 输入处理
- **Tool Execution**: 工具执行
- **State Management**: 状态管理
- **Error Handling**: 错误处理

#### State Management - 状态管理
```typescript
const [messages, setMessages] = useState<Message[]>([])
const [isLoading, setIsLoading] = useState(false)
const [abortController, setAbortController] = useState<AbortController | null>(null)
const [toolJSX, setToolJSX] = useState<ToolJSXState>(null)
```

### Doctor Screen (`src/screens/Doctor.tsx`)

#### System Health Check - 系统健康检查
- **Configuration Validation**: 配置验证
- **Dependency Checking**: 依赖检查
- **Performance Testing**: 性能测试
- **Troubleshooting**: 故障排除

### Log List Screen (`src/screens/LogList.tsx`)

#### Log Management Interface - 日志管理界面
- **Log File Listing**: 日志文件列表
- **Content Preview**: 内容预览
- **Search Functionality**: 搜索功能
- **Export Options**: 导出选项

### Resume Conversation Screen (`src/screens/ResumeConversation.tsx`)

#### Conversation Recovery - 对话恢复
- **Conversation History**: 对话历史
- **Session Selection**: 会话选择
- **Context Restoration**: 上下文恢复
- **Continuation Support**: 继续支持

## 3. Input Components - 输入组件

### PromptInput (`src/components/PromptInput.tsx`)

#### Advanced Input System - 高级输入系统
```typescript
function PromptInput({
  commands,
  forkNumber,
  messageLogName,
  isDisabled,
  isLoading,
  onQuery,
  debug,
  verbose,
  messages,
  setToolJSX,
  tools,
  input,
  onInputChange,
  mode,
  onModeChange
}: Props): React.ReactNode
```

#### Features - 功能特性
- **Auto-completion**: 自动补全
- **Command Suggestions**: 命令建议
- **File Path Completion**: 文件路径补全
- **History Navigation**: 历史导航
- **Multi-line Support**: 多行支持
- **Paste Detection**: 粘贴检测

#### Completion System - 补全系统
```typescript
const {
  suggestions,
  selectedIndex,
  isActive: completionActive,
  emptyDirMessage,
} = useUnifiedCompletion({
  input,
  cursorOffset,
  onInputChange,
  setCursorOffset,
  commands,
  onSubmit,
})
```

### TextInput (`src/components/TextInput.tsx`)

#### Low-level Text Input - 底层文本输入
```typescript
export default function TextInput({
  value,
  placeholder = '',
  focus = true,
  mask,
  multiline = false,
  highlightPastedText = false,
  showCursor = true,
  onChange,
  onSubmit,
  onExit
}: Props)
```

#### Features - 功能特性
- **Cursor Management**: 光标管理
- **Selection Support**: 选择支持
- **Keyboard Navigation**: 键盘导航
- **Paste Handling**: 粘贴处理
- **Input Validation**: 输入验证

## 4. Message Components - 消息组件

### Message (`src/components/Message.tsx`)

#### Universal Message Renderer - 通用消息渲染器
```typescript
export function Message({
  message,
  messages,
  addMargin,
  tools,
  verbose,
  debug,
  erroredToolUseIDs,
  inProgressToolUseIDs,
  unresolvedToolUseIDs,
  shouldAnimate,
  shouldShowDot,
  width
}: Props): React.ReactNode
```

#### Message Types - 消息类型
- **User Messages**: 用户消息
- **Assistant Messages**: 助手消息
- **Tool Use Messages**: 工具使用消息
- **Tool Result Messages**: 工具结果消息
- **Progress Messages**: 进度消息

### Specialized Message Components - 专门消息组件

#### AssistantTextMessage (`src/components/messages/AssistantTextMessage.tsx`)
- **Text Rendering**: 文本渲染
- **Markdown Support**: Markdown支持
- **Code Highlighting**: 代码高亮
- **Link Detection**: 链接检测

#### AssistantToolUseMessage (`src/components/messages/AssistantToolUseMessage.tsx`)
- **Tool Call Display**: 工具调用显示
- **Parameter Visualization**: 参数可视化
- **Status Indicators**: 状态指示器
- **Progress Tracking**: 进度跟踪

#### UserToolResultMessage (`src/components/messages/UserToolResultMessage/`)
- **Result Formatting**: 结果格式化
- **Error Display**: 错误显示
- **Data Visualization**: 数据可视化
- **Interactive Elements**: 交互元素

#### AssistantThinkingMessage (`src/components/messages/AssistantThinkingMessage.tsx`)
- **Thinking Process**: 思考过程
- **Collapsible Content**: 可折叠内容
- **Debug Information**: 调试信息
- **Performance Metrics**: 性能指标

## 5. Interactive Components - 交互组件

### CustomSelect (`src/components/CustomSelect/`)

#### Advanced Selection System - 高级选择系统
```typescript
// Multi-select with search
<MultiSelect
  options={options}
  defaultValue={defaultValue}
  onSubmit={handleSubmit}
  searchable={true}
  multiple={true}
/>
```

#### Features - 功能特性
- **Single/Multi Selection**: 单选/多选
- **Search Functionality**: 搜索功能
- **Keyboard Navigation**: 键盘导航
- **Custom Styling**: 自定义样式
- **Option Grouping**: 选项分组

### Binary Feedback (`src/components/binary-feedback/`)

#### A/B Response Selection - A/B响应选择
```typescript
export function BinaryFeedback({
  message1,
  message2,
  onSelect,
  onCancel
}: Props): React.ReactNode
```

#### Features - 功能特性
- **Side-by-side Comparison**: 并排比较
- **Quality Assessment**: 质量评估
- **User Preference**: 用户偏好
- **Feedback Collection**: 反馈收集

## 6. Configuration Components - 配置组件

### Config (`src/components/Config.tsx`)

#### Configuration Management UI - 配置管理UI
- **Setting Categories**: 设置分类
- **Value Editing**: 值编辑
- **Validation Feedback**: 验证反馈
- **Import/Export**: 导入/导出

### ModelConfig (`src/components/ModelConfig.tsx`)

#### Model Configuration Interface - 模型配置界面
- **Model Selection**: 模型选择
- **Provider Settings**: 提供商设置
- **API Key Management**: API密钥管理
- **Performance Tuning**: 性能调优

### ModelSelector (`src/components/ModelSelector.tsx`)

#### Dynamic Model Selection - 动态模型选择
```typescript
export function ModelSelector({
  currentModel,
  onModelChange,
  availableModels
}: Props): React.ReactNode
```

## 7. Status & Feedback Components - 状态与反馈组件

### Spinner (`src/components/Spinner.tsx`)

#### Loading Indicators - 加载指示器
- **Animated Spinners**: 动画旋转器
- **Progress Bars**: 进度条
- **Status Messages**: 状态消息
- **Cancellation Support**: 取消支持

### TokenWarning (`src/components/TokenWarning.tsx`)

#### Token Usage Monitoring - 令牌使用监控
```typescript
export function TokenWarning({
  tokenCount,
  threshold = WARNING_THRESHOLD,
  onAcknowledge
}: Props): React.ReactNode
```

### Cost (`src/components/Cost.tsx`)

#### Cost Tracking Display - 成本跟踪显示
- **Real-time Cost**: 实时成本
- **Usage Statistics**: 使用统计
- **Budget Warnings**: 预算警告
- **Historical Data**: 历史数据

## 8. Utility Components - 实用组件

### HighlightedCode (`src/components/HighlightedCode.tsx`)

#### Syntax Highlighting - 语法高亮
```typescript
export function HighlightedCode({
  code,
  language,
  theme,
  showLineNumbers = false
}: Props): React.ReactNode
```

#### Features - 功能特性
- **Multi-language Support**: 多语言支持
- **Theme Integration**: 主题集成
- **Line Numbers**: 行号显示
- **Copy Functionality**: 复制功能

### StructuredDiff (`src/components/StructuredDiff.tsx`)

#### Diff Visualization - 差异可视化
- **Side-by-side View**: 并排视图
- **Unified View**: 统一视图
- **Change Highlighting**: 变更高亮
- **Context Lines**: 上下文行

### Link (`src/components/Link.tsx`)

#### Terminal Link Support - 终端链接支持
```typescript
export default function Link({ url, children }: LinkProps): React.ReactNode {
  return (
    <Text>
      {terminalLink(children, url, {
        fallback: (text, url) => `${text} (${url})`
      })}
    </Text>
  )
}
```

## 9. Dialog Components - 对话框组件

### TrustDialog (`src/components/TrustDialog.tsx`)

#### Security Confirmation - 安全确认
- **Permission Requests**: 权限请求
- **Risk Assessment**: 风险评估
- **User Consent**: 用户同意
- **Security Warnings**: 安全警告

### CostThresholdDialog (`src/components/CostThresholdDialog.tsx`)

#### Cost Management - 成本管理
- **Spending Limits**: 支出限制
- **Budget Alerts**: 预算警报
- **Usage Tracking**: 使用跟踪
- **Cost Optimization**: 成本优化

### InvalidConfigDialog (`src/components/InvalidConfigDialog.tsx`)

#### Configuration Error Handling - 配置错误处理
- **Error Display**: 错误显示
- **Fix Suggestions**: 修复建议
- **Configuration Reset**: 配置重置
- **Help Resources**: 帮助资源

## 10. Specialized Components - 专门组件

### Onboarding (`src/components/Onboarding.tsx`)

#### First-time User Experience - 首次用户体验
- **Welcome Screens**: 欢迎屏幕
- **Feature Introduction**: 功能介绍
- **Setup Wizard**: 设置向导
- **Quick Start**: 快速开始

### ProjectOnboarding (`src/components/ProjectOnboarding.tsx`)

#### Project Setup - 项目设置
- **Project Detection**: 项目检测
- **Configuration Generation**: 配置生成
- **Tool Recommendations**: 工具推荐
- **Best Practices**: 最佳实践

## Component Architecture Patterns - 组件架构模式

### 1. Composition Pattern - 组合模式
```typescript
// Component composition
<Box flexDirection="column">
  <Header />
  <MessageList messages={messages} />
  <PromptInput onSubmit={handleSubmit} />
</Box>
```

### 2. Render Props Pattern - 渲染属性模式
```typescript
// Flexible rendering
<DataProvider>
  {({ data, loading, error }) => (
    loading ? <Spinner /> : <DataDisplay data={data} />
  )}
</DataProvider>
```

### 3. Hook Pattern - 钩子模式
```typescript
// Custom hooks for state management
const { suggestions, selectedIndex, isActive } = useUnifiedCompletion({
  input,
  cursorOffset,
  onInputChange
})
```

### 4. Context Pattern - 上下文模式
```typescript
// Theme context
const theme = useContext(ThemeContext)
const { cycleMode, currentMode } = usePermissionContext()
```

## Responsive Design - 响应式设计

### Terminal Size Adaptation - 终端尺寸适配
```typescript
const { columns, rows } = useTerminalSize()

// Adaptive layout
const maxWidth = Math.min(columns - 4, 120)
const messageWidth = columns - 10
```

### Layout Strategies - 布局策略
- **Flexible Layouts**: 弹性布局
- **Overflow Handling**: 溢出处理
- **Content Wrapping**: 内容换行
- **Scrolling Support**: 滚动支持

## Performance Optimization - 性能优化

### Rendering Optimization - 渲染优化
```typescript
// Memoized components
const MemoizedMessage = memo(Message)
const MemoizedToolResult = memo(ToolResultMessage)

// Lazy loading
const LazyConfigDialog = lazy(() => import('./ConfigDialog'))
```

### State Management - 状态管理
- **Local State**: 本地状态
- **Context State**: 上下文状态
- **Derived State**: 派生状态
- **State Normalization**: 状态规范化

## Accessibility Features - 无障碍功能

### Keyboard Navigation - 键盘导航
- **Tab Navigation**: Tab导航
- **Arrow Key Support**: 方向键支持
- **Shortcut Keys**: 快捷键
- **Focus Management**: 焦点管理

### Screen Reader Support - 屏幕阅读器支持
- **Semantic Markup**: 语义标记
- **ARIA Labels**: ARIA标签
- **Status Announcements**: 状态公告
- **Content Structure**: 内容结构

## Testing Strategy - 测试策略

### Component Testing - 组件测试
- **Unit Tests**: 单元测试
- **Integration Tests**: 集成测试
- **Snapshot Tests**: 快照测试
- **Visual Regression**: 视觉回归

### User Interaction Testing - 用户交互测试
- **Event Simulation**: 事件模拟
- **State Transitions**: 状态转换
- **Error Scenarios**: 错误场景
- **Performance Testing**: 性能测试
