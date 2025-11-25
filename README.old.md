
# CyberGuard Range | Pikachu + Safeline + AI Analyst
# (网络安全靶场：Pikachu + 雷池 + AI 分析师)

This is an integrated Cyber Range simulating Red Team (Attack) vs Blue Team (Defense) scenarios. It combines the classic **Pikachu Vulnerability Range**, **Safeline WAF**, and a **Google Gemini AI** powered security analyst.

---

## 📦 Components (核心组件)

1.  **Pikachu Range (靶场)**: Simulates common web vulnerabilities (SQLi, XSS, RCE, etc.).
2.  **Safeline WAF (雷池)**: Simulates a WAF engine using Regex and semantic analysis to block attacks.
3.  **AI Analyst (智能分析师)**: Powered by Gemini 2.5, providing real-time attack analysis and WAF log explanation via MCP.

---

## 🚀 Installation (安装指南)

### Prerequisites
- Node.js v18+
- Google Gemini API Key

### Quick Start
1.  **Install Dependencies**:
    ```bash
    npm install react react-dom lucide-react recharts @google/genai
    ```
2.  **Set API Key**:
    Ensure `process.env.API_KEY` is available or configure it in your environment variables.
3.  **Run**:
    ```bash
    npm run dev
    ```

---

## 📖 User Manual (使用手册)

### 1. Interface (界面概览)
- **Left Panel (Red Team)**: Vulnerability Scenarios (靶场场景).
  - Sorted by difficulty (1 to 5 Stars).
  - Select a scenario (e.g., "SQL Injection") and click **LAUNCH EXPLOIT** to attack.
- **Center Panel (Purple Team)**: AI Analyst (AI 分析师).
  - The AI explains why an attack succeeded or failed.
  - You can chat with it: "How do I bypass Rule 1001?"
- **Right Panel (Blue Team)**: Safeline WAF (WAF 策略).
  - **Toggle Switch**: Enable/Disable WAF protection.
  - **Rule List**: Shows active regex rules. Flashes Red when a rule is triggered.

### 2. Workflow (演练流程)
1.  **Select Scenario**: Click "Brute Force (暴力破解)" in the left sidebar.
2.  **Attack**: Click the "Launch Exploit" button.
3.  **Observe**:
    - If WAF is **ON**: Expect a **BLOCKED** screen. The triggered Rule ID (e.g., ID:1001) will be highlighted in the Right Panel.
    - AI will explain: "Blocked by ID:1001 SQL Injection rule."
4.  **Bypass**:
    - Turn WAF **OFF** (Right Panel).
    - Click "Launch Exploit" again.
    - Expect a **PWNED!** screen showing the leaked data.

### 3. WAF Rule Dictionary (规则字典)
The system uses specific IDs for different attack types:
- **ID:1001**: SQL Injection (SQL 注入防护)
- **ID:1002**: XSS Filter (XSS 跨站脚本防护)
- **ID:1003**: RCE Defense (命令执行防护)
- **ID:1004**: Path Traversal (目录穿越防护)
- **ID:1005**: Upload Block (恶意文件上传)
- **ID:1006**: XXE Defense (XML 实体防护)
- **ID:1007**: SSRF Block (SSRF 内网探测)
- **ID:1008**: Info Leak (敏感信息泄露)
