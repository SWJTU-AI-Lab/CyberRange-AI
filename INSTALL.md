# CyberGuard Range 安装手册

## 系统要求

### 硬件要求
- **处理器**: 双核及以上
- **内存**: 最低 2GB RAM,推荐 4GB 及以上
- **磁盘空间**: 最低 500MB 可用空间

### 软件要求
- **操作系统**: Windows 10/11, macOS 10.15+, Linux (Ubuntu 20.04+)
- **Node.js**: 版本 18.0.0 或更高版本
- **包管理器**: pnpm (推荐) 或 npm

## 安装步骤

### 第一步: 安装 Node.js

#### Windows 系统
1. 访问 Node.js 官网: https://nodejs.org/
2. 下载 LTS (长期支持) 版本安装包
3. 运行安装程序,按照提示完成安装
4. 打开命令提示符,验证安装:
   ```cmd
   node --version
   npm --version
   ```

#### macOS 系统
使用 Homebrew 安装:
```bash
brew install node
```

或从官网下载安装包安装。

#### Linux 系统 (Ubuntu/Debian)
```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### 第二步: 安装 pnpm

pnpm 是一个快速、节省磁盘空间的包管理器。

```bash
npm install -g pnpm
```

验证安装:
```bash
pnpm --version
```

### 第三步: 解压项目文件

将下载的 `cyberguard-range.zip` 解压到您选择的目录,例如:
- Windows: `C:\Projects\cyberguard-range`
- macOS/Linux: `~/Projects/cyberguard-range`

### 第四步: 安装项目依赖

打开终端(命令提示符),进入项目目录:

```bash
cd /path/to/cyberguard-range
```

安装依赖包:
```bash
pnpm install
```

此过程会下载并安装所有必需的依赖包,大约需要 1-3 分钟,具体取决于网络速度。

### 第五步: 配置 AI 大模型 API

项目支持三种大模型 API:

#### 选项 1: Google Gemini (国际)
1. 访问 https://aistudio.google.com/
2. 创建账号并获取 API Key
3. 编辑项目根目录下的 `.env.local` 文件:
   ```env
   AI_PROVIDER=gemini
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

#### 选项 2: DeepSeek (国内推荐)
1. 访问 https://platform.deepseek.com/
2. 注册账号并充值(首次赠送免费额度)
3. 在 API Keys 页面创建新的 API Key
4. 编辑 `.env.local` 文件:
   ```env
   AI_PROVIDER=deepseek
   DEEPSEEK_API_KEY=your_deepseek_api_key_here
   ```

**DeepSeek 优势**:
- 国内访问速度快
- 价格实惠 (约 ¥1/百万tokens)
- 支持长上下文 (32K tokens)

#### 选项 3: 阿里云通义千问 Qwen (国内推荐)
1. 访问 https://dashscope.aliyun.com/
2. 登录阿里云账号(新用户有免费额度)
3. 在 API-KEY 管理页面创建新的 API Key
4. 编辑 `.env.local` 文件:
   ```env
   AI_PROVIDER=qwen
   QWEN_API_KEY=your_qwen_api_key_here
   ```

**通义千问优势**:
- 阿里云生态集成
- 国内访问稳定
- 新用户有免费试用额度

### 第六步: 构建项目

```bash
pnpm run build
```

构建成功后会在 `dist/` 目录生成静态文件。

### 第七步: 启动服务

#### 开发模式 (推荐用于学习和调试)
```bash
pnpm run dev
```

服务启动后,在浏览器中访问: http://localhost:3000

#### 生产模式
```bash
pnpm run preview
```

服务启动后,在浏览器中访问: http://localhost:4173

## 验证安装

安装成功后,您应该看到:

1. **左侧面板**: 显示 11 个漏洞场景列表
2. **中间面板**: AI 分析师欢迎消息
3. **右侧面板**: Safeline WAF 规则列表和开关

尝试以下操作验证功能:

1. 点击左侧 "SQL Injection (SQL 注入)" 场景
2. 点击 "LAUNCH EXPLOIT (发起攻击)" 按钮
3. 观察右侧 WAF 是否拦截攻击(显示 403 页面)
4. 关闭右上角的 WAF 开关
5. 再次点击 "LAUNCH EXPLOIT"
6. 应该看到攻击成功,显示数据库泄露信息

## 常见问题

### Q1: 安装依赖时提示网络错误
**解决方案**: 配置国内镜像源
```bash
pnpm config set registry https://registry.npmmirror.com
```

### Q2: 启动后页面空白
**解决方案**: 
1. 检查浏览器控制台是否有错误
2. 确认 `.env.local` 文件格式正确
3. 尝试清除浏览器缓存后重新访问

### Q3: AI 分析功能不工作
**解决方案**:
1. 检查 `.env.local` 中的 API Key 是否正确
2. 确认 API Key 有足够的额度
3. 检查网络是否能访问对应的 API 服务

### Q4: 端口被占用
**解决方案**: 修改 `vite.config.ts` 中的端口号
```typescript
server: {
  port: 3001,  // 改为其他端口
  // ...
}
```

## 卸载

如需卸载项目:

1. 删除项目目录:
   ```bash
   rm -rf /path/to/cyberguard-range
   ```

2. (可选) 卸载全局安装的 pnpm:
   ```bash
   npm uninstall -g pnpm
   ```

## 技术支持

如遇到其他问题,请查看:
- 项目文档: `README.md`
- 分析报告: `ANALYSIS_REPORT.md`
- 用户手册: `USER_MANUAL.md`
