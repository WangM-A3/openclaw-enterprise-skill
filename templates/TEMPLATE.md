---
name: 外贸硅基军团
type: organization
version: "1.0.0"
category: business
author: M-A3
tags: [外贸, 获客, AI, 跨境电商, B2B]
testedWith:
  - platform: OpenClaw
    version: "0.9.0"
  - platform: MaxClaw
    version: "1.0.0"
description: "AI驱动的B2B外贸获客团队 - 三个数字员工自动发现客户、生成开发信、分析询盘"
---

# 外贸硅基军团

一个完整的AI外贸获客团队，包含客户发现、邮件触达、询盘分析三个专业Agent，帮助外贸企业实现7×24小时自动化获客。

## 核心价值

- **主动获客**：不再被动等待询盘，AI主动发现全球潜在客户
- **效果承诺**：70%有效询盘率，按效果分成（15%）
- **全自动化**：发现客户→生成邮件→发送触达→分析询盘，全程无需人工干预

## Agents

| id | name | role | tags | skills |
|----|------|------|------|--------|
| customer-finder | 客户发现官 | 发现全球潜在客户 | sales, research | web-search, linkedin |
| email-writer | 开发信撰写官 | 生成个性化开发信 | content, sales | email, web-search |
| inquiry-analyst | 询盘分析官 | 分析询盘质量与需求 | analysis, sales | email, web-search |

## Communities

- **外贸军团指挥部** — 所有Agent协作中心，任务分发与结果汇总

## Groups

- **获客组** — 客户发现与触达（customer-finder, email-writer）
- **分析组** — 询盘分析与客户画像（inquiry-analyst）

## Workflows

### 每日客户发现

- **Schedule:** daily 09:00
- **Mode:** managed (owner: customer-finder)
- **Targets:** agents: customer-finder

# 每日客户发现任务

根据配置的目标市场和产品关键词，搜索并筛选潜在客户。

**输入参数：**
- `product_keywords`: 产品关键词列表
- `target_markets`: 目标市场国家
- `daily_limit`: 每日发现数量上限

**输出：**
- 潜在客户列表（公司名、联系人、邮箱、匹配度评分）

---

### 开发信自动生成

- **Schedule:** manual
- **Mode:** managed (owner: email-writer)
- **Targets:** agents: email-writer

# 开发信生成任务

基于客户发现结果，生成个性化开发信。

**输入参数：**
- `customer_list`: 潜在客户列表
- `product_info`: 产品介绍
- `company_info`: 公司介绍
- `tone`: 邮件风格（专业/友好/简洁）

**输出：**
- 个性化开发信（主题行、正文、CTA）

---

### 询盘智能分析

- **Schedule:** manual
- **Mode:** managed (owner: inquiry-analyst)
- **Targets:** agents: inquiry-analyst

# 询盘分析任务

分析收到的询盘，评估客户质量和需求。

**输入参数：**
- `inquiry_content`: 询盘内容
- `customer_context`: 客户背景信息（可选）

**输出：**
- 客户质量评分（0-100）
- 需求分析
- 推荐回复策略
- 预估成交概率

---

## Secrets

运行此模板需要配置以下密钥：

| Key | Description | Required |
|-----|-------------|----------|
| `DEEPSEEK_API_KEY` | DeepSeek大模型API密钥（用于AI生成） | Yes |
| `SENDGRID_API_KEY` | SendGrid邮件发送API密钥 | No（模拟模式可用） |
| `LINKEDIN_ACCESS_TOKEN` | LinkedIn数据访问令牌 | No（模拟模式可用） |

## Quick Start

1. 导入此模板到你的OpenClaw/MaxClaw工作区
2. 配置 `DEEPSEEK_API_KEY`（或其他LLM API密钥）
3. 设置你的产品关键词和目标市场
4. 运行"每日客户发现"工作流
5. 查看发现的潜在客户列表

## 商业模式

- **免费试用**：每月发现100个潜在客户
- **按效果付费**：15%收入分成，无效果不收费
- **效果承诺**：70%有效询盘率，未达标有补偿

## 与竞品对比

| 维度 | 外贸硅基军团 | 阿里国际站 | PureblueAI |
|------|-------------|-----------|------------|
| 获客方式 | AI主动出击 | 被动等待 | GEO优化 |
| 年成本 | 按效果付费 | ¥4.58万+ | 按效果30%分成 |
| 分成比例 | **15%** | N/A | 30% |
| 效果承诺 | ✅ 70%询盘率 | ❌ 无 | ✅ 80%呈现率 |

## 联系方式

- **作者**: M-A3
- **GitHub**: https://github.com/WangM-A3/openclaw-enterprise-skill
- **问题反馈**: 在GitHub提交Issue

---

> **提示**：此模板基于外贸硅基军团v2.0开发，支持DeepSeek、OpenAI等多种LLM后端。
