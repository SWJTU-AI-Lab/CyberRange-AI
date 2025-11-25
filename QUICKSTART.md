# CyberGuard Range 快速开始指南

本指南帮助您在5分钟内启动并运行CyberGuard Range。

---

## 前置要求

✅ 已安装 Node.js 18+ (运行 `node --version` 检查)  
✅ 已安装 pnpm (运行 `pnpm --version` 检查,如未安装: `npm install -g pnpm`)

---

## 三步快速启动

### 步骤 1: 安装依赖

```bash
cd cyberguard-range
pnpm install
```

⏱️ 预计耗时: 1-2分钟

---

### 步骤 2: 配置 AI (可选)

如果您想使用AI分析功能,选择以下任一方案:

#### 方案 A: DeepSeek (国内推荐,最简单)

1. 访问 https://platform.deepseek.com/ 注册并获取API密钥
2. 编辑 `.env.local` 文件:
   ```env
   AI_PROVIDER=deepseek
   DEEPSEEK_API_KEY=sk-你的密钥
   ```

#### 方案 B: 阿里云通义千问 (国内推荐)

1. 访问 https://dashscope.aliyun.com/ 注册并获取API密钥
2. 编辑 `.env.local` 文件:
   ```env
   AI_PROVIDER=qwen
   QWEN_API_KEY=sk-你的密钥
   ```

#### 方案 C: Google Gemini (国际)

1. 访问 https://aistudio.google.com/ 获取API密钥
2. 编辑 `.env.local` 文件:
   ```env
   AI_PROVIDER=gemini
   GEMINI_API_KEY=你的密钥
   ```

💡 **提示**: 如果暂时不配置AI,系统仍可正常运行,只是AI分析功能不可用。

---

### 步骤 3: 启动服务

```bash
pnpm run dev
```

🎉 **成功!** 在浏览器中访问: http://localhost:3000

---

## 第一次使用

### 1. 选择漏洞场景
在左侧面板点击 "SQL Injection (SQL 注入)"

### 2. 发起攻击
点击 "LAUNCH EXPLOIT (发起攻击)" 按钮

### 3. 观察结果
- **WAF开启**: 看到 "403 FORBIDDEN" 拦截页面
- **WAF关闭**: 点击右上角开关,再次攻击,看到数据库泄露

### 4. 与AI交互 (如已配置)
在中间面板输入: "为什么攻击被拦截了?"

---

## 常见问题

### Q: 安装依赖很慢怎么办?
```bash
pnpm config set registry https://registry.npmmirror.com
pnpm install
```

### Q: 端口3000被占用?
修改 `vite.config.ts` 中的 `port: 3000` 为其他端口

### Q: AI不工作?
1. 检查 `.env.local` 中的API密钥是否正确
2. 检查控制台是否有错误信息
3. 确认API账户有足够余额

---

## 下一步

- 📖 阅读 [用户手册](USER_MANUAL.md) 了解所有功能
- 🔧 查看 [安装手册](INSTALL.md) 了解详细配置
- 🔑 查看 [API指南](API_GUIDE.md) 了解如何获取API密钥
- 📊 查看 [分析报告](ANALYSIS_REPORT.md) 了解技术细节

---

**祝您学习愉快! 🚀**
