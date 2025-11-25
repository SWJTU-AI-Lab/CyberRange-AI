# AI API 密钥获取指南

本文档详细介绍如何获取三种AI服务的API密钥。

---

## 方案一: Google Gemini (国际)

### 适用场景
- 需要最先进的AI功能
- 有稳定的国际网络访问
- 需要工具调用(Function Calling)功能

### 获取步骤

#### 1. 访问 Google AI Studio
打开浏览器访问: https://aistudio.google.com/

#### 2. 登录 Google 账号
- 如果没有Google账号,需要先注册
- 建议使用Gmail邮箱

#### 3. 创建 API Key
1. 点击左侧菜单 "Get API key"
2. 点击 "Create API key" 按钮
3. 选择或创建一个Google Cloud项目
4. 复制生成的API密钥

#### 4. 配置到项目
编辑 `.env.local` 文件:
```env
AI_PROVIDER=gemini
GEMINI_API_KEY=AIzaSy...你的密钥...
```

### 定价说明
- **免费额度**: 每分钟15次请求
- **付费版本**: 按使用量计费
  - Gemini 1.5 Flash: $0.075/百万输入tokens
  - Gemini 1.5 Pro: $1.25/百万输入tokens

### 注意事项
⚠️ **国内访问限制**: 
- Google服务在中国大陆需要科学上网
- 建议配置稳定的代理服务

---

## 方案二: DeepSeek (国内推荐)

### 适用场景
- 国内用户,需要稳定快速的访问
- 预算有限,追求性价比
- 需要长上下文处理(32K tokens)

### 获取步骤

#### 1. 访问 DeepSeek 平台
打开浏览器访问: https://platform.deepseek.com/

#### 2. 注册账号
1. 点击右上角 "注册" 按钮
2. 支持以下注册方式:
   - 手机号注册(推荐)
   - 邮箱注册
   - 微信扫码注册

#### 3. 实名认证
- 根据提示完成实名认证
- 需要提供身份证信息
- 认证通过后才能使用API

#### 4. 充值
1. 进入 "账户管理" → "充值"
2. 支持支付宝、微信支付
3. 最低充值金额: ¥10
4. **新用户福利**: 注册即送免费额度

#### 5. 创建 API Key
1. 进入 "API Keys" 页面
2. 点击 "创建新的API Key"
3. 输入密钥名称(如: CyberGuard)
4. 复制生成的密钥(格式: sk-xxxxxxxx)
5. ⚠️ **重要**: 密钥仅显示一次,请妥善保存

#### 6. 配置到项目
编辑 `.env.local` 文件:
```env
AI_PROVIDER=deepseek
DEEPSEEK_API_KEY=sk-...你的密钥...
```

### 定价说明
- **DeepSeek-Chat**: ¥1/百万tokens (输入+输出)
- **上下文长度**: 32K tokens
- **响应速度**: 平均 2-5 秒

### 优势对比
✅ **国内访问**: 服务器在国内,访问速度快  
✅ **价格实惠**: 比GPT-4便宜90%以上  
✅ **中文优化**: 对中文理解和生成效果好  
✅ **长上下文**: 支持32K tokens上下文  

### 使用示例
```bash
# 查询余额
curl https://api.deepseek.com/v1/user/balance \
  -H "Authorization: Bearer sk-your-key"

# 测试API
curl https://api.deepseek.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-your-key" \
  -d '{
    "model": "deepseek-chat",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

---

## 方案三: 阿里云通义千问 Qwen (国内推荐)

### 适用场景
- 已有阿里云账号
- 需要企业级服务保障
- 需要与阿里云其他服务集成

### 获取步骤

#### 1. 访问阿里云 DashScope
打开浏览器访问: https://dashscope.aliyun.com/

#### 2. 登录阿里云账号
- 如果没有账号,点击 "免费注册"
- 支持手机号、邮箱注册
- 企业用户可以使用企业账号

#### 3. 开通服务
1. 进入 "模型广场"
2. 找到 "通义千问" 模型
3. 点击 "开通服务"
4. 阅读并同意服务协议

#### 4. 实名认证
- 个人用户: 提供身份证信息
- 企业用户: 提供营业执照信息

#### 5. 获取免费额度
- **新用户福利**: 开通即送免费额度
- 免费额度用完后需要充值

#### 6. 创建 API Key
1. 进入 "API-KEY管理" 页面
2. 点击 "创建新的API-KEY"
3. 输入密钥名称
4. 复制生成的API Key
5. ⚠️ **安全提示**: 不要将密钥提交到代码仓库

#### 7. 配置到项目
编辑 `.env.local` 文件:
```env
AI_PROVIDER=qwen
QWEN_API_KEY=sk-...你的密钥...
```

### 定价说明

| 模型 | 输入价格 | 输出价格 | 上下文长度 |
|------|---------|---------|-----------|
| qwen-turbo | ¥0.3/百万tokens | ¥0.6/百万tokens | 8K |
| qwen-plus | ¥0.8/百万tokens | ¥2/百万tokens | 32K |
| qwen-max | ¥4/百万tokens | ¥12/百万tokens | 8K |

**推荐**: 本项目使用 `qwen-plus`,性价比最高

### 优势对比
✅ **阿里云生态**: 与其他阿里云服务无缝集成  
✅ **企业级保障**: SLA服务等级协议  
✅ **国内访问**: 服务器在国内,稳定可靠  
✅ **多模态支持**: 支持文本、图像、语音  

### 使用示例
```bash
# 测试API
curl -X POST https://dashscope.aliyuncs.com/api/v1/services/aigc/text-generation/generation \
  -H "Authorization: Bearer sk-your-key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen-plus",
    "input": {
      "messages": [
        {"role": "user", "content": "你好"}
      ]
    }
  }'
```

---

## 三种方案对比

| 特性 | Google Gemini | DeepSeek | 阿里云通义千问 |
|------|--------------|----------|---------------|
| **访问速度** | 慢(需代理) | 快 | 快 |
| **价格** | 中等 | 最便宜 | 中等 |
| **中文能力** | 好 | 优秀 | 优秀 |
| **功能** | 最强(工具调用) | 强 | 强 |
| **免费额度** | 有限 | 新用户赠送 | 新用户赠送 |
| **企业支持** | 一般 | 一般 | 优秀 |
| **推荐指数** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |

### 推荐选择

**个人学习用户**: 
- 首选 **DeepSeek** (价格便宜,国内访问快)
- 备选 **通义千问** (阿里云生态)

**企业用户**:
- 首选 **通义千问** (企业级保障)
- 备选 **DeepSeek** (成本控制)

**国际用户**:
- 首选 **Google Gemini** (功能最强)

---

## 常见问题

### Q1: API密钥泄露了怎么办?
**解决方案**:
1. 立即在平台上删除泄露的密钥
2. 创建新的API密钥
3. 检查账户余额是否异常
4. 建议启用IP白名单限制

### Q2: 如何查看API使用量?
**DeepSeek**: 
- 登录平台 → 账户管理 → 用量统计

**通义千问**:
- 登录控制台 → 费用中心 → 消费明细

### Q3: 免费额度用完后会怎样?
- API调用会返回额度不足错误
- 需要充值后才能继续使用
- 建议设置余额预警

### Q4: 可以同时配置多个API吗?
- 可以,但同一时间只能使用一个
- 通过 `AI_PROVIDER` 环境变量切换
- 建议配置多个作为备用

### Q5: API调用失败怎么排查?
1. 检查API密钥是否正确
2. 检查账户余额是否充足
3. 检查网络连接是否正常
4. 查看浏览器控制台错误信息
5. 查看AI提供商的服务状态页面

---

## 安全建议

### 保护API密钥
1. ❌ **不要**: 将密钥提交到Git仓库
2. ❌ **不要**: 在前端代码中硬编码密钥
3. ✅ **应该**: 使用环境变量存储密钥
4. ✅ **应该**: 将 `.env.local` 添加到 `.gitignore`

### 限制访问
1. 启用IP白名单(如果平台支持)
2. 定期轮换API密钥
3. 监控API使用量,设置预警
4. 为不同项目使用不同的密钥

### 成本控制
1. 设置每日/每月消费上限
2. 监控异常调用
3. 优化prompt减少token消耗
4. 使用缓存减少重复调用

---

## 技术支持

如果在获取或使用API密钥过程中遇到问题:

1. 查看本项目的 `INSTALL.md` 安装手册
2. 查看 `USER_MANUAL.md` 用户手册
3. 访问对应AI平台的帮助文档:
   - DeepSeek: https://platform.deepseek.com/docs
   - 通义千问: https://help.aliyun.com/zh/dashscope/
   - Google Gemini: https://ai.google.dev/docs
