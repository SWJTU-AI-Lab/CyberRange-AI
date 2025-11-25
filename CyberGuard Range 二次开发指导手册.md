# CyberGuard Range 二次开发指导手册

**版本: 1.0**

---

## 1. 引言

本手册旨在为希望对 CyberGuard Range 项目进行二次开发的开发者提供详细的指导。无论您是想添加新的漏洞场景、增强WAF功能,还是集成新的AI模型,本手册都将为您提供清晰的路线图。

### 1.1. 技术栈

- **前端框架**: React 18
- **语言**: TypeScript
- **构建工具**: Vite
- **UI库**: TailwindCSS + Lucide Icons + Recharts
- **状态管理**: React Hooks (useState, useEffect)

### 1.2. 核心设计理念

- **数据驱动**: 靶场的核心内容(漏洞场景、WAF规则)都由 `src/constants.ts` 文件中的静态数据定义,易于扩展。
- **组件化**: 尽管 `UnifiedDashboard.tsx` 是一个较大的组件,但其内部逻辑按红、紫、蓝三队进行了划分。
- **状态提升**: 全局共享的状态(如日志 `logs`、WAF开关 `wafEnabled`)被提升到根组件 `App.tsx` 中进行管理。
- **模拟而非真实**: 本项目是一个**模拟器**。它不包含真实的Web服务器或数据库,所有的攻击和防御逻辑都在前端通过JavaScript模拟实现。这使得它轻量、安全且易于部署。

## 2. 项目结构

```
/cyberguard-range
├── public/                # 静态资源
├── src/
│   ├── components/        # React 组件
│   │   └── UnifiedDashboard.tsx  # 核心UI和逻辑组件
│   ├── services/          # 外部服务 (如AI API调用)
│   │   └── aiService.ts      # 封装了对大模型API的调用
│   ├── App.tsx              # 应用根组件
│   ├── constants.ts         # 核心常量 (漏洞场景, WAF规则)
│   ├── index.css            # 全局样式 (主要是TailwindCSS配置)
│   ├── index.tsx            # React应用入口
│   └── types.ts             # 全局TypeScript类型定义
├── .env.local             # 本地环境变量 (API密钥)
├── package.json           # 项目依赖和脚本
└── vite.config.ts         # Vite 构建配置
```

## 3. 数据库交互说明

**本项目没有传统意义上的数据库。**

所有的数据都以**内存状态**的形式存在于React组件中。

- **WAF日志 (`logs`)**: 存储在 `App.tsx` 组件的 `logs` state 中。当 `UnifiedDashboard.tsx` 中的 `runSimulation` 函数执行时,会生成一个新的日志对象,并通过 `onNewLog` 回调函数传递给 `App.tsx`,然后更新 `logs` 状态。
- **漏洞场景 (`SCENARIOS`)**: 作为静态常量存储在 `src/constants.ts` 文件中。
- **WAF规则 (`WAF_RULES`)**: 作为静态常量存储在 `src/constants.ts` 文件中。

**二次开发建议**: 如果您需要持久化存储,可以考虑使用浏览器的 `localStorage` 或集成一个轻量级的后端服务(如Firebase, Supabase)。

## 4. 重要界面控件修改指南

几乎所有的UI都在 `components/UnifiedDashboard.tsx` 文件中。您可以通过修改此文件的JSX代码来调整界面。

### 4.1. 左侧: 红队面板 (漏洞场景列表)

- **位置**: `UnifiedDashboard.tsx` 中, `className="col-span-3"` 的 `div` 内部。
- **如何修改**: 
  - **场景列表**: 由 `SCENARIOS.map(...)` 动态渲染。要添加或删除场景,请直接修改 `src/constants.ts` 中的 `SCENARIOS` 数组。
  - **攻击载荷输入框**: 这是一个 `<textarea>` 控件,其值绑定到 `inputPayload` state。
  - **"LAUNCH EXPLOIT"按钮**: 这是一个 `<button>` 控件,其 `onClick` 事件绑定到 `runSimulation` 函数。

### 4.2. 中间: 模拟浏览器和AI聊天

- **模拟浏览器**:
  - **位置**: `UnifiedDashboard.tsx` 中, `className="h-1/2 border-b"` 的 `div` 内部。
  - **如何修改**: 浏览器显示的内容是一个名为 `browserContent` 的state,它存储的是HTML字符串。`runSimulation` 函数会根据攻击结果生成不同的HTML字符串来更新 `browserContent`。要修改显示效果,请找到 `runSimulation` 函数中 `setBrowserContent(...)` 的调用,并修改传递给它的HTML字符串。

- **AI聊天 (紫队)**:
  - **位置**: `UnifiedDashboard.tsx` 中, `className="h-1/2 flex flex-col"` 的 `div` 内部。
  - **如何修改**: 聊天记录由 `messages.map(...)` 渲染。聊天输入框绑定了 `aiInput` state 和 `handleUserChat` 事件。

### 4.3. 右侧: 蓝队面板 (WAF)

- **位置**: `UnifiedDashboard.tsx` 中, `className="col-span-4"` 的 `div` 内部。
- **如何修改**:
  - **WAF开关**: 这是一个 `<Switch>` 控件,其状态绑定到 `wafEnabled` state。
  - **日志列表**: 由 `logs.map(...)` 渲染。
  - **统计图表**: 使用 `recharts` 库的 `<PieChart>` 组件。图表数据是根据 `logs` state 动态计算的。您可以修改 `data` 属性来展示不同的统计维度。

## 5. 大模型调用接口说明

所有与大模型的交互都封装在 `services/aiService.ts` 文件中。

### 5.1. 核心接口: `sendMessageToAgent`

这是从UI调用AI的**唯一入口点**。

```typescript
export async function sendMessageToAgent(
  history: any[],
  message: string,
  currentLogs: WafLog[]
): Promise<AIResponse>
```

- **参数**:
  - `history`: 聊天历史 (当前未使用)。
  - `message`: 用户发送的最新消息或系统生成的分析请求。
  - `currentLogs`: 当前的WAF日志快照。
- **返回值**: 一个包含AI回复文本的 `Promise`。

### 5.2. 工作流程

1. `UnifiedDashboard.tsx` 中的 `triggerAiAnalysis` 或 `handleUserChat` 函数调用 `sendMessageToAgent`。
2. `sendMessageToAgent` 调用 `getAIConfig` 从环境变量中获取当前配置的AI提供商和API密钥。
3. 根据 `AI_PROVIDER` 的值,将请求分发给 `sendToDeepSeek` 或 `sendToQwen` 函数。
4. 具体的 `sendTo...` 函数负责构造符合特定API格式的请求体,并通过 `fetch` 发送HTTP请求。
5. 收到响应后,解析JSON并返回统一的 `AIResponse` 格式。

### 5.3. 如何添加新的AI提供商 (例如, Kimi Chat)

1. **修改 `aiService.ts`**:
   - 在 `AIProvider` 类型中添加 `'kimi'`: `export type AIProvider = 'deepseek' | 'qwen' | 'kimi';`
   - 在 `getAIConfig` 函数中添加一个新的 `case`:
     ```typescript
     case 'kimi':
       apiKey = process.env.KIMI_API_KEY || '';
       model = 'moonshot-v1-8k'; // Kimi的模型名称
       break;
     ```
   - 创建一个新的 `sendToKimi` 函数,模仿 `sendToDeepSeek` 的实现,但使用Kimi的API端点和请求体结构。
   - 在 `sendMessageToAgent` 函数的 `switch` 语句中添加新的 `case`:
     ```typescript
     case 'kimi':
       return sendToKimi(message, currentLogs, config.apiKey);
     ```

2. **修改 `.env.local`**:
   - 添加新的环境变量: `KIMI_API_KEY=your_kimi_api_key`
   - (可选) 将 `AI_PROVIDER` 设置为 `kimi`: `AI_PROVIDER=kimi`

## 6. 如何添加新的功能模块

### 6.1. 添加一个新的漏洞场景

1. **定义类型 (如果需要)**: 如果新场景引入了新的攻击类型,请先在 `src/types.ts` 的 `AttackType` 枚举中添加它。
2. **定义场景**: 在 `src/constants.ts` 的 `SCENARIOS` 数组中,添加一个新的 `VulnerabilityScenario` 对象。
   ```typescript
   {
     id: 'my-new-vuln',
     name: 'My New Vuln (我的新漏洞)',
     description: 'A description of the new vulnerability.',
     type: AttackType.NEW_ATTACK_TYPE, // 您新添加的类型
     difficulty: 4,
     endpoint: '/vuln/new/exploit.php',
     hint: "some_payload()",
     mitre: { ... }
   }
   ```
3. **实现攻击逻辑**: 在 `components/UnifiedDashboard.tsx` 的 `runSimulation` 函数中,找到 `switch(selectedScenario.type)` 语句,并为您的 `AttackType.NEW_ATTACK_TYPE` 添加一个新的 `case`。在这里定义攻击成功后 `hackBody` 的内容。

### 6.2. 添加一个新的WAF规则

1. **定义规则**: 在 `src/constants.ts` 的 `WAF_RULES` 数组中,添加一个新的 `WafRule` 对象。
   ```typescript
   {
     id: 1009, // 使用一个新的唯一ID
     name: 'New Rule (新规则)',
     description: 'Description of the new rule.',
     pattern: "(some_evil_pattern)",
     severity: 'Medium'
   }
   ```
2. **实现拦截逻辑**: WAF的拦截逻辑是基于正则表达式的,并且是自动化的。只要您在 `WAF_RULES` 中添加了带有 `pattern` 的新规则,`runSimulation` 函数中的 `for...of` 循环就会自动使用它进行匹配。**您无需修改 `runSimulation` 函数**。
3. **更新AI提示词**: (重要) 在 `services/aiService.ts` 的 `SYSTEM_INSTRUCTION` 常量中,将您的新规则ID和名称添加到WAF规则字典中,否则AI无法解释这个新规则。

---

祝您开发愉快!
