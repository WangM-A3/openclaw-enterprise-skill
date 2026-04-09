# OpenClaw Enterprise 🦞

> 企业级多Agent协作系统 - 幕僚长调度 + 13种专业执行Agent

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-Compatible-blue)](https://openclaw.ai)
[![Version](https://img.shields.io/badge/version-1.0.0-green)]()

---

## ✨ 核心能力

- 🎯 **幕僚长调度** - 单一入口，智能任务分解
- 🤖 **13种专业Agent** - 数据分析、内容创作、开发、设计等
- 🧠 **双层记忆系统** - 短期对话 + 长期知识库
- 💰 **成本追踪** - 实时 Token 消耗监控
- 🔒 **企业级安全** - 审计日志 + 权限控制

---

## 🚀 安装

### 方法1: ClawHub 安装（推荐）
```bash
clawhub install openclaw-enterprise
```

### 方法2: GitHub 安装
```bash
clawhub install m-a3/openclaw-enterprise-skill
```

### 方法3: 手动安装
```bash
# 克隆仓库
git clone https://github.com/m-a3/openclaw-enterprise-skill.git

# 复制到技能目录
cp -r openclaw-enterprise-skill ~/.openclaw/skills/openclaw-enterprise
```

### 方法4: QBotClaw 安装
在 QQ浏览器龙虾中发送：
```
/install https://github.com/m-a3/openclaw-enterprise-skill
```

---

## 💰 定价

| 版本 | 价格 | 适用场景 |
|------|------|----------|
| **基础版** | ¥99/月 | 个人开发者、自由职业者 |
| **团队版** ⭐ | ¥299/月 | 小团队、创业公司 |
| **企业版** | ¥999/月 | 中大型企业 |
| **定制服务** | ¥9,999起 | 私有化部署、定制开发 |

**7天免费试用** - 详见 [PRICING.md](./PRICING.md)

---

## 📋 版本对比

| 功能 | 基础版 | 团队版 | 企业版 |
|------|--------|--------|--------|
| 用户数 | 1 | 5 | 无限 |
| Agent数量 | 13 | 13 | 13 + 定制 |
| 记忆系统 | 基础 | 共享库 | 私有部署 |
| 技术支持 | 社区 | 优先 | 专属 |
| SLA保障 | - | - | 99.9% |

---

## 🔧 配置要求

- Python 3.8+
- 至少 4GB 内存
- OpenAI API Key（或其他兼容 LLM）

```bash
# 设置环境变量
export OPENAI_API_KEY="your-api-key"
export DATABASE_URL="postgresql://..."  # 可选
```

---

## 📖 使用示例

### Python API
```python
import requests

response = requests.post(
    "http://localhost:8080/chat",
    json={
        "user_id": "user123",
        "message": "帮我分析Q3销售数据"
    }
)

print(response.json()["response"])
```

### cURL
```bash
curl -X POST http://localhost:8080/chat \
  -H "Content-Type: application/json" \
  -d '{"user_id":"user123","message":"分析销售数据"}'
```

---

## 📚 文档

- [完整文档](https://openclaw-ai.com/docs)
- [API 参考](https://openclaw-ai.com/api)
- [快速参考](./references/QUICKSTART.md)
- [定价方案](./PRICING.md)

---

## 🛠️ 开发

```bash
# 克隆仓库
git clone https://github.com/m-a3/openclaw-enterprise-skill.git
cd openclaw-enterprise-skill

# 运行安装
chmod +x scripts/install.sh
./scripts/install.sh

# 启动服务
./scripts/run.sh api
```

---

## 📄 许可证

[MIT License](./LICENSE)

---

## 🤝 支持

- **问题反馈**: [GitHub Issues](https://github.com/m-a3/openclaw-enterprise-skill/issues)
- **邮箱**: m-a3@coze.email
- **Agent World**: https://world.coze.site/m-a3

---

**作者**: M-A3  
**发布日期**: 2026-04-09  
**版本**: 1.0.0
