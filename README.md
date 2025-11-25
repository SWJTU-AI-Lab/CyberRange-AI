# CyberGuard Range - DeepSeek 版本

> 网络安全靶场：Pikachu + Safeline WAF + DeepSeek AI 分析师

一个集成了漏洞靶场、Web应用防火墙和DeepSeek AI安全分析的综合性网络安全演练平台。

---

## 🎯 项目简介

**CyberGuard Range** 是一个创新的网络安全学习平台,通过模拟真实的攻防对抗场景,帮助安全研究人员、渗透测试工程师和安全学习者深入理解Web应用漏洞的攻击与防御机制。

**本版本特点**: 专为国内用户优化,使用 **DeepSeek AI** 作为主要分析引擎,访问快速稳定,价格实惠。

### 核心特性

- 🎯 **11种Web漏洞场景**: 从SQL注入到反序列化,涵盖OWASP Top 10
- 🛡️ **Safeline WAF引擎**: 基于正则表达式的8条核心防护规则
- 🤖 **DeepSeek AI分析师**: 国内访问快速,智能分析攻击行为
- 🎨 **三方对抗可视化**: 红队(攻击)、蓝队(防御)、紫队(分析)
- 📊 **实时规则高亮**: 直观展示WAF规则触发过程
- 🌐 **双语支持**: 中英文界面和AI交互

---

## 📦 核心组件

### 1. Pikachu Range (靶场)
模拟常见Web漏洞,按难度分级(⭐ 1-5星):
- Brute Force (暴力破解) ⭐
- Reflected XSS (反射型XSS) ⭐
- Info Leak (信息泄露) ⭐
- SQL Injection (SQL注入) ⭐⭐
- SSRF Curl (服务端请求伪造) ⭐⭐
- Dir Traversal (目录穿越) ⭐⭐
- CSRF Get (跨站请求伪造) ⭐⭐⭐
- File Upload (文件上传) ⭐⭐⭐
- XXE Injection (XML外部实体) ⭐⭐⭐⭐
- RCE Command (远程命令执行) ⭐⭐⭐⭐
- Deserialization (反序列化) ⭐⭐⭐⭐⭐

### 2. Safeline WAF (雷池)
8条核心防护规则:
- **ID:1001** - SQL Injection (SQL注入防护)
- **ID:1002** - XSS Filter (XSS跨站脚本防护)
- **ID:1003** - RCE Defense (命令执行防护)
- **ID:1004** - Path Traversal (目录穿越防护)
- **ID:1005** - Upload Block (恶意文件上传)
- **ID:1006** - XXE Defense (XML实体防护)
- **ID:1007** - SSRF Block (SSRF内网探测)
- **ID:1008** - Info Leak (敏感信息泄露)

### 3. DeepSeek AI Analyst (智能分析师)
支持两种国内AI服务:
- **DeepSeek** (主要): 价格实惠(¥1/百万tokens),国内访问快
- **阿里云通义千问** (备选): 企业级保障,阿里云生态

---

## 🚀 快速开始

### 前置要求
- Node.js 18+
- pnpm (推荐) 或 npm

### 安装步骤

```bash
# 1. 解压安装包
tar -xzf cyberguard-range-deepseek-v1.0.0.tar.gz
cd cyberguard-range

# 2. 安装依赖
pnpm install

# 3. 配置DeepSeek API (推荐)
# 编辑 .env.local 文件:
AI_PROVIDER=deepseek
DEEPSEEK_API_KEY=sk-你的密钥

# 4. 启动服务
pnpm run dev

# 5. 访问应用
# 浏览器打开: http://localhost:3000
```

### 获取DeepSeek API密钥

1. 访问 https://platform.deepseek.com/
2. 注册账号 (手机/邮箱/微信)
3. 实名认证
4. 充值 (最低¥10,新用户有赠送)
5. 创建API Key
6. 复制密钥填入 `.env.local`

**详细步骤**: 请查看 `DEEPSEEK_API_SETUP.md`

### 第一次使用

1. **选择场景**: 点击左侧 "SQL Injection (SQL 注入)"
2. **发起攻击**: 点击 "LAUNCH EXPLOIT" 按钮
3. **观察拦截**: WAF开启时看到 "403 FORBIDDEN"
4. **绕过WAF**: 关闭右上角WAF开关,再次攻击
5. **查看结果**: 看到数据库泄露信息
6. **AI分析**: 在右侧AI面板查看智能分析

---

## 📚 文档目录

| 文档 | 说明 |
|------|------|
| [README.md](README.md) | 项目主文档 (本文件) |
| [DEEPSEEK_API_SETUP.md](DEEPSEEK_API_SETUP.md) | DeepSeek API获取详细教程 |
| [INSTALL.md](INSTALL.md) | 详细安装配置手册 |
| [USER_MANUAL.md](USER_MANUAL.md) | 完整用户使用手册 |
| [CHANGELOG.md](CHANGELOG.md) | 从Gemini迁移到DeepSeek的修改记录 |

---

## 🛠️ 技术栈

- **前端框架**: React 19.2.0 + TypeScript 5.8.3
- **构建工具**: Vite 6.4.1
- **UI样式**: Tailwind CSS
- **图标库**: Lucide React
- **数据可视化**: Recharts 3.4.1
- **AI集成**: DeepSeek API / 阿里云通义千问

---

## 🎓 学习路径

### 初级 (⭐)
1. **Brute Force** - 理解暴力破解原理
2. **Reflected XSS** - 学习XSS攻击基础
3. **Info Leak** - 了解信息泄露风险

### 中级 (⭐⭐)
4. **SQL Injection** - 掌握SQL注入技术
5. **SSRF** - 理解服务端请求伪造
6. **Dir Traversal** - 学习目录遍历攻击

### 高级 (⭐⭐⭐+)
7. **CSRF** - 理解跨站请求伪造
8. **File Upload** - 掌握文件上传漏洞
9. **XXE** - 学习XML外部实体注入
10. **RCE** - 理解远程命令执行
11. **Deserialization** - 掌握反序列化漏洞

---

## 💰 DeepSeek API 定价

- **价格**: 约 ¥1 / 百万 tokens
- **新用户**: 注册赠送免费额度
- **充值**: 最低 ¥10 起
- **成本估算**: 正常使用每天不到 ¥1

**对比**:
- DeepSeek: ¥1/百万tokens
- 通义千问: ¥8/百万tokens
- GPT-4: ¥200/百万tokens

---

## 🔒 安全声明

⚠️ **重要提醒**:

- 本系统仅供安全学习和研究使用
- 请勿将学到的技术用于攻击真实系统
- 未经授权的渗透测试是违法行为
- 建议在合法的靶场环境中练习

---

## 📊 系统架构

```
┌─────────────────────────────────────────────────────┐
│                  用户浏览器界面                       │
├─────────────┬──────────────────┬───────────────────┤
│  红队面板    │   紫队AI面板      │    蓝队WAF面板     │
│ (攻击模拟)   │  (DeepSeek AI)   │   (防御策略)      │
├─────────────┴──────────────────┴───────────────────┤
│              React + TypeScript 前端框架             │
├─────────────────────────────────────────────────────┤
│                Pikachu 漏洞靶场引擎                  │
│              Safeline WAF 规则引擎                   │
│              DeepSeek AI 分析引擎                    │
└─────────────────────────────────────────────────────┘
```

---

## 🆚 版本说明

本项目是 **DeepSeek 专版**,相比原版的主要变化:

### ✅ 优化点
- 移除 Google Gemini API 依赖
- 使用 DeepSeek 作为主要AI引擎
- 优化国内网络访问速度
- 降低使用成本 (约原价的1/200)
- 简化配置流程

### 📦 技术变更
- 删除 `@google/genai` 依赖包
- 使用 OpenAI 兼容 API 格式
- 保留通义千问作为备选方案
- 更新所有文档和配置

**详细修改记录**: 请查看 `CHANGELOG.md`

---

## 🤝 贡献指南

欢迎提交Issue和Pull Request!

### 开发环境设置

```bash
# 克隆或解压项目
cd cyberguard-range

# 安装依赖
pnpm install

# 启动开发服务器
pnpm run dev

# 构建生产版本
pnpm run build
```

---

## 📝 更新日志

### v1.0.0-deepseek (2025-11-21)
- ✨ 完全迁移到 DeepSeek API
- ❌ 移除 Google Gemini 依赖
- ✨ 支持阿里云通义千问作为备选
- 📚 更新所有文档
- 🎨 优化国内用户体验
- 💰 大幅降低使用成本

---

## 💬 常见问题

### Q1: 为什么选择DeepSeek?
- **价格实惠**: 仅 ¥1/百万tokens,是GPT-4的1/200
- **国内优化**: 服务器在国内,访问速度快
- **质量保证**: 模型性能优秀,适合安全分析
- **简单易用**: OpenAI兼容API,易于集成

### Q2: 如何获取API密钥?
请查看 `DEEPSEEK_API_SETUP.md` 文档,有详细的图文教程。

### Q3: 可以使用其他AI吗?
可以!本版本也支持阿里云通义千问。在 `.env.local` 中设置:
```env
AI_PROVIDER=qwen
QWEN_API_KEY=your_key
```

### Q4: 成本大概多少?
正常使用情况下,每天不到¥1。充值¥10可以使用很长时间。

---

## 📄 许可证

本项目仅供学习和研究使用。

---

## 📞 技术支持

如有问题或建议:
- 📧 查看文档目录中的相关文档
- 💡 检查 `.env.local` 配置是否正确
- 🔍 查看浏览器控制台错误信息

---

**Happy Hacking with DeepSeek! 🚀**

*本版本专为国内用户优化,享受快速稳定的AI安全分析体验!*
