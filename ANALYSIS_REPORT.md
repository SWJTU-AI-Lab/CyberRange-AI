# CyberGuard Range 项目分析与运行报告

## 项目概述

**CyberGuard Range** 是一个集成了Pikachu漏洞靶场、Safeline WAF和AI分析师的网络安全演练平台。该项目模拟红队(攻击)与蓝队(防御)对抗场景,并通过Google Gemini AI提供实时的安全分析。

### 技术栈
- **前端框架**: React 19.2.0 + TypeScript 5.8.3
- **构建工具**: Vite 6.4.1
- **UI库**: Tailwind CSS + Lucide React (图标)
- **数据可视化**: Recharts 3.4.1
- **AI集成**: Google Gemini 2.5 Flash (@google/genai 1.30.0)

## 核心组件

### 1. Pikachu Range (靶场)
模拟11种常见Web漏洞场景:
- **Brute Force** (暴力破解) - 难度: ⭐
- **Reflected XSS** (反射型XSS) - 难度: ⭐
- **Info Leak** (敏感信息泄露) - 难度: ⭐
- **SQL Injection** (SQL注入) - 难度: ⭐⭐
- **SSRF Curl** (服务端请求伪造) - 难度: ⭐⭐
- **Dir Traversal** (目录遍历) - 难度: ⭐⭐
- **CSRF Get** (跨站请求伪造) - 难度: ⭐⭐⭐
- **File Upload** (文件上传漏洞) - 难度: ⭐⭐⭐
- **XXE Injection** (XML外部实体) - 难度: ⭐⭐⭐
- **RCE Command** (远程命令执行) - 难度: ⭐⭐⭐⭐
- **Deserialization** (反序列化) - 难度: ⭐⭐⭐⭐⭐

### 2. Safeline WAF (雷池)
基于正则表达式的Web应用防火墙,包含8条核心规则:
- **ID:1001** - SQL Injection (SQL注入防护)
- **ID:1002** - XSS Filter (XSS跨站脚本防护)
- **ID:1003** - RCE Defense (命令执行防护)
- **ID:1004** - Path Traversal (目录穿越防护)
- **ID:1005** - Upload Block (恶意文件上传)
- **ID:1006** - XXE Defense (XML实体防护)
- **ID:1007** - SSRF Block (SSRF内网探测)
- **ID:1008** - Info Leak (敏感信息泄露)

### 3. AI Analyst (智能分析师)
- 基于Google Gemini 2.5 Flash
- 模拟MCP (Model Context Protocol) 工具调用
- 提供实时攻击分析和WAF日志解释
- 支持双语(中英文)交互

## 代码问题修复记录

### 1. 导入路径错误
**问题**: 组件间的相对导入路径不匹配项目目录结构

**修复**:
```typescript
// src/App.tsx
- import UnifiedDashboard from './components/UnifiedDashboard';
+ import UnifiedDashboard from '../components/UnifiedDashboard';

// components/UnifiedDashboard.tsx
- import { SCENARIOS, WAF_RULES } from '../constants';
+ import { SCENARIOS, WAF_RULES } from '../src/constants';

// services/geminiService.ts
- import { WafLog } from '../types';
+ import { WafLog } from '../src/types';
```

### 2. JSX语法错误
**问题**: 在JSX中直接使用`>`符号导致编译错误

**修复**:
```tsx
// components/UnifiedDashboard.tsx:554
- > {aiStep}
+ {`> ${aiStep}`}
```

### 3. 入口文件路径
**问题**: index.html中的入口脚本路径不正确

**修复**:
```html
- <script type="module" src="/index.tsx"></script>
+ <script type="module" src="/src/index.tsx"></script>
```

### 4. TypeScript类型定义
**问题**: 缺少React类型定义

**修复**:
```bash
pnpm add -D @types/react @types/react-dom
```

### 5. Vite配置优化
**问题**: 开发服务器和预览服务器的host配置需要优化

**修复**:
```typescript
// vite.config.ts
export default defineConfig(({ mode }) => {
  return {
    server: {
      port: 3000,
      host: true,  // 允许外部访问
      strictPort: false,
    },
    preview: {
      port: 4173,
      host: true,
      strictPort: false,
    },
    // ...
  };
});
```

## 运行状态

### 构建结果
✅ **构建成功**
- 输出目录: `dist/`
- 主文件: `dist/assets/index-DmY-jWBJ.js` (455.71 KB, gzip: 114.26 KB)
- HTML: `dist/index.html` (1.63 KB)

### 服务器部署
由于Vite开发服务器在沙箱环境中存在host限制问题,最终采用Python HTTP服务器部署构建后的静态文件:

```bash
cd /home/ubuntu/cyberguard-range/dist
python3.11 -m http.server 8080 --bind 0.0.0.0
```

**访问地址**: https://8080-iydm9imnufla7on24f329-0e74b745.manusvm.computer

### 功能验证

✅ **页面加载**: 成功加载,三个主面板(红队、紫队、蓝队)正常显示

✅ **漏洞场景选择**: 成功选择SQL Injection场景,自动填充payload

✅ **WAF拦截**: 
- WAF开启时,SQL注入攻击被成功拦截
- 显示"403 FORBIDDEN"页面
- 正确标识触发规则: **ID:1001 SQL Injection (SQL注入防护)**

✅ **攻击成功**:
- WAF关闭后,SQL注入攻击成功执行
- 显示数据库泄露信息:
  - Database: pikachu
  - Table: users
  - Data: admin | e10adc3949ba59abbe56e057f20f883e

## 环境变量配置

**注意**: 项目需要配置Google Gemini API密钥才能使用AI分析功能

```bash
# .env.local
GEMINI_API_KEY=your_actual_api_key_here
```

当前配置为占位符,AI分析功能需要真实API密钥才能正常工作。

## 项目特色

1. **三方对抗可视化**: 清晰展示攻击者、WAF、靶场之间的交互流程
2. **实时规则高亮**: WAF规则被触发时会闪烁红色边框
3. **难度分级**: 11个漏洞场景按1-5星难度分级
4. **双语支持**: 界面和AI分析均支持中英文
5. **MCP模拟**: 模拟Model Context Protocol的工具调用机制
6. **动画效果**: 攻击流程包含发送、处理、拦截/成功等动画状态

## 总结

项目代码质量良好,架构清晰,主要问题集中在文件路径配置和JSX语法细节。修复后项目可以正常构建和运行,所有核心功能(漏洞场景选择、WAF拦截、攻击模拟)均已验证通过。

唯一的限制是AI分析功能需要配置真实的Gemini API密钥。如果需要完整体验AI导师功能,请在`.env.local`中配置有效的`GEMINI_API_KEY`。
