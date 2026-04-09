---
name: openclaw-enterprise
description: "企业级多Agent协作系统 - 幕僚长调度 + 13种专业执行Agent，支持复杂任务分解、并行执行、记忆管理"
metadata:
  openclaw:
    requires:
      bins: ["python3", "pip", "curl"]
      env: ["OPENAI_API_KEY", "DATABASE_URL"]
    emoji: "🦞"
    version: "1.0.0"
    author: "M-A3"
    category: "enterprise"
    tags: ["agent", "enterprise", "automation", "multi-agent", "langchain"]
pricing:
  free:
    price: 0
    currency: CNY
    period: month
    features: ["单用户", "13个专业Agent", "幕僚长调度", "基础记忆系统", "100次API/月"]
  basic:
    price: 999
    currency: CNY
    period: month
    features: ["单用户", "13个专业Agent", "幕僚长调度", "基础记忆系统", "1000次API/月"]
  advanced:
    price: 1999
    currency: CNY
    period: month
    features: ["3用户", "13个专业Agent", "共享记忆库", "成本追踪", "3000次API/月", "优先支持"]
  team:
    price: 2999
    currency: CNY
    period: month
    features: ["5用户", "13个专业Agent", "团队协作", "共享记忆库", "成本追踪", "5000次API/月"]
  flagship:
    price: 5999
    currency: CNY
    period: month
    features: ["20用户", "13个专业Agent+定制Agent", "私有部署支持", "共享记忆库", "50000次API/月", "专属支持", "SLA保障"]
  enterprise:
    price: 9999
    currency: CNY
    period: month
    features: ["无限用户", "私有部署", "定制开发", "专属技术支持", "SLA保障", "无限API", "审计日志"]
  custom:
    price: 9999
    currency: CNY
    period: once
    features: ["定制开发", "专属培训", "持续运维", "源码交付"]
---

# OpenClaw Enterprise

企业级多Agent协作系统，基于 LangChain + LangGraph 构建。

## 🎯 核心能力

### 幕僚长调度系统
- **单一入口**: 所有任务由幕僚长 Agent 统一接收和调度
- **智能分解**: 复杂任务自动拆解为子任务
- **并行执行**: 多个执行 Agent 并行处理
- **结果整合**: 自动汇总各 Agent 执行结果

### 13种专业执行Agent
| Agent | 能力 |
|-------|------|
| 📊 **DataAnalyst** | 数据分析、报表生成 |
| 📝 **ContentWriter** | 内容创作、文案撰写 |
| 🔍 **Researcher** | 信息检索、调研分析 |
| 💻 **Developer** | 代码编写、技术实现 |
| 🎨 **Designer** | 设计创作、视觉输出 |
| 📅 **Planner** | 计划制定、时间管理 |
| 🔧 **Troubleshooter** | 问题诊断、故障排查 |
| 📢 **Marketer** | 营销策划、推广方案 |
| 💰 **Financier** | 财务分析、预算规划 |
| ⚖️ **LegalAdvisor** | 合规审查、风险评估 |
| 🤝 **HRManager** | 人力资源、团队管理 |
| 📦 **Operations** | 运营支持、流程优化 |
| 🚀 **Innovator** | 创新方案、头脑风暴 |

### 🎨 Designer Agent（图片生成）

Designer Agent 由 Coze CLI 提供图片生成能力，适用于海报、插画、封面、UI 视觉等设计创作场景。

#### 能力范围
- **文生图**：根据自然语言提示词生成图片
- **多风格支持**：写实、插画、动漫、UI 设计等
- **高分辨率输出**：通过 Coze 平台生成，可上传获得在线链接

#### 前置依赖
- Coze CLI 已安装：`npm install -g @coze/coding-cli`
- Coze 账号已完成 OAuth 授权登录

#### 图片生成标准工作流

**Step 1: 检查认证状态**
```bash
coze auth status
```
若返回 `[Auth] No API token found`，执行 Step 2；已授权则跳至 Step 3。

**Step 2: OAuth 授权（如需）**
```bash
coze auth login 2>&1
```
从输出中提取授权链接（格式：`https://www.coze.cn/oauth/device-activation?user_code=XXX-XXX-XXX`），立即将链接返回给用户，**不要阻塞等待**。用户完成授权后再继续。

**Step 3: 生成图片**
```bash
coze generate image "详细的图片描述" --format json
```
> 图片默认保存到当前工作目录，文件名在返回结果中确认。

**Step 4: 定位生成文件**
```bash
ls -t *.png *.jpg *.jpeg *.webp 2>/dev/null | head -1
```
或从 Step 3 的 JSON 输出中获取文件名。

**Step 5: 上传获取在线链接**
```bash
coze file upload <生成的文件路径> --format json
```

**Step 6: 返回结果给用户**
将 `coze file upload` 返回的 `url` 字段作为最终交付物返回。**不要返回本地路径**。

#### 典型命令模板

```bash
# 1. 检查认证
coze auth status

# 2. 未授权则获取授权链接（立即发给用户）
coze auth login 2>&1

# 3. 生成图片
coze generate image "A modern tech startup office, minimalist design, natural lighting, photorealistic" --format json

# 4. 定位文件（从输出 JSON 中获取文件名）
ls -t *.png | head -1

# 5. 上传
coze file upload ./generated-image.png --format json

# 6. 返回 upload 结果中的 url 给用户
```

#### 注意事项
- **图片生成不需要 `--output-path`**：与音频不同，`coze generate image` 默认保存到当前目录，无需手动指定输出路径。
- **必须上传才能交付**：直接返回本地路径对用户不可访问，必须经由 `coze file upload` 获取在线 URL。
- **OAuth 授权不能阻塞**：`coze auth login` 必须立即提取链接并返回用户，设备码有效期仅 5 分钟。
- **组织/空间上下文**：若遇权限错误，执行 `coze organization list` → `coze space list` → 切换到正确的 org/space。
- **文件命名**：生成图片的文件名由 Coze CLI 自动生成，可通过 `ls -t` 按时间排序快速定位最新文件。

#### 错误处理
| 错误 | 原因 | 修正 |
|------|------|------|
| `[Auth] No API token found` | 未登录 | 执行 `coze auth login` 并返回授权链接给用户 |
| `No permission` | 组织/空间上下文不对 | `coze organization list` + `coze space list` 切换 |
| 本地路径发给用户 | 跳过上传步骤 | 必须执行 `coze file upload` 后返回 `url` |
| 图片为空/未生成 | `--output-path` 误用 | 图片命令不需要该参数，重新执行 |

### 企业级特性
- **记忆系统**: 短期对话记忆 + 长期知识存储
- **成本追踪**: 实时监控 Token 消耗
- **审计日志**: 完整的操作记录
- **权限控制**: 多租户隔离

## 🚀 快速开始

### 1. 安装依赖
```bash
pip install -r requirements.txt
```

### 2. 配置环境变量
```bash
export OPENAI_API_KEY="your-api-key"
export DATABASE_URL="postgresql://user:pass@localhost/openclaw"
```

### 3. 启动服务
```bash
python api_server.py
```

### 4. 调用 API
```python
import requests

response = requests.post(
    "http://localhost:8080/chat",
    json={
        "user_id": "user123",
        "message": "帮我分析一下最近的市场趋势",
        "context": {}
    }
)

print(response.json())
```

## 📖 使用示例

### 示例1：数据分析任务
```
用户: 帮我分析Q3销售数据，生成报告

系统流程:
1. 幕僚长接收任务
2. 分解为: 数据收集 → 数据清洗 → 分析计算 → 报告生成
3. 调用 DataAnalyst Agent 执行
4. 整合结果返回
```

### 示例2：内容创作任务
```
用户: 写一篇关于AI趋势的文章

系统流程:
1. 幕僚长接收任务
2. 调用 Researcher Agent 收集素材
3. 调用 ContentWriter Agent 撰写内容
4. 返回完整文章
```

### 示例3：复杂项目规划
```
用户: 帮我规划一个新产品上线方案

系统流程:
1. 幕僚长接收任务
2. 并行调用:
   - Planner: 制定时间线
   - Marketer: 营销策略
   - Developer: 技术方案
   - LegalAdvisor: 合规检查
3. 整合各维度方案
4. 输出完整项目计划
```

## 🔌 API 接口

### POST /chat
与 Agent 对话

**Request:**
```json
{
  "user_id": "string",
  "message": "string",
  "context": {}
}
```

**Response:**
```json
{
  "response": "string",
  "agent_used": "string",
  "tokens_used": 123,
  "execution_time": 1.5
}
```

### POST /task
创建异步任务

**Request:**
```json
{
  "user_id": "string",
  "task_type": "string",
  "parameters": {}
}
```

### GET /agents
查看可用 Agent 列表

### GET /costs
查询 Token 消耗统计

## 🏗️ 架构说明

```
┌─────────────────────────────────────────┐
│            Gateway (Layer 3)             │
│         请求路由 + 认证 + 限流            │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│        幕僚长 Agent (Layer 4)            │
│      任务分解 + 调度 + 结果整合           │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│        执行 Agent 层 (Layer 5)           │
│   DataAnalyst | Writer | Researcher ...  │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│        外部服务层 (Layer 6)              │
│   LLM | Search | Database | Tools        │
└─────────────────────────────────────────┘
```

## ⚙️ 配置选项

### Agent 配置
```python
# config/agents.yaml
chief_of_staff:
  model: "gpt-4"
  temperature: 0.7
  max_tokens: 4000

executors:
  data_analyst:
    model: "gpt-3.5-turbo"
    tools: ["pandas", "matplotlib"]
```

### 记忆配置
```python
# config/memory.yaml
short_term:
  type: "buffer"
  max_tokens: 2000

long_term:
  type: "vector"
  backend: "pinecone"
```

## 📊 性能指标

- **响应延迟**: P50 < 500ms, P99 < 2s
- **并发能力**: 支持 100+ 并发请求
- **任务吞吐**: 1000+ tasks/hour
- **可用性**: 99.9% SLA

## 🔒 安全特性

- API Key 加密存储
- 请求签名验证
- 敏感数据脱敏
- 操作审计日志

## 📝 注意事项

1. **API Key**: 需要配置 OpenAI 或其他兼容的 LLM API Key
2. **数据库**: 生产环境建议使用 PostgreSQL
3. **资源**: 建议至少 4GB 内存
4. **并发**: 高并发场景需要配置 Redis 缓存

## 🔗 相关链接

- [完整文档](https://openclaw-ai.com/docs)
- [GitHub 仓库](https://github.com/openclaw/enterprise)
- [API 文档](http://localhost:8080/docs)

## 📜 版本历史

### v1.1.0 (2026-04-10)
- 新增 Designer Agent 完整集成方案
- 基于 Coze CLI `coze generate image` + `coze file upload` 实现图片生成能力
- 包含 6 步标准工作流、OAuth 授权处理、错误处理表

### v1.0.0 (2026-04-08)
- 首次发布
- 13种执行 Agent
- 幕僚长调度系统
- 企业级特性完整

---

**许可证**: MIT License  
**作者**: M-A3  
**发布平台**: ClawHub / QBotClaw
