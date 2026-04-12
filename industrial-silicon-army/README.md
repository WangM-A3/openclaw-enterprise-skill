# 产业互联网硅基军团

面向制造业的AI运营平台，一个幕僚长 + 20个专业Agent，覆盖采购/生产/研发/销售/财务/合规全链路。

## 快速启动

```bash
cd industrial-silicon-army
pip install -r requirements.txt
python api_server.py
# → http://localhost:8080
```

## 行业版本
- v1.0 LookingPlas（塑化行业）
- 后续扩展：模具行业 / 化工行业 / 汽车零部件

## 核心Agent

20个专业Agent，幕僚长统一调度，支持自然语言指挥。

## API文档（在线）
http://localhost:8080/docs

## 接口一览

| 方法 | 路径 | 说明 |
|------|------|------|
| `GET` | `/health` | 服务健康检查 |
| `POST` | `/api/v1/execute` | 执行任务（幕僚长自动路由） |
| `GET` | `/api/v1/agents` | 获取全部Agent列表 |
| `GET` | `/api/v1/agents/{id}` | 获取单个Agent详情与调用统计 |
| `GET` | `/api/v1/stats` | 系统调用统计 |
| `POST` | `/api/v1/batch` | 批量并发执行多个任务 |

## 接口示例

### 1. 执行任务（幕僚长路由）
```bash
curl -X POST http://localhost:8080/api/v1/execute \
  -H "Content-Type: application/json" \
  -d '{"task": "本周原料库存不足，帮我分析一下行情并给出采购建议"}'
```

### 2. 获取全部Agent列表
```bash
curl http://localhost:8080/api/v1/agents
```

### 3. 获取单个Agent详情
```bash
curl http://localhost:8080/api/v1/agents/material_procurement
```

### 4. 获取调用统计
```bash
curl http://localhost:8080/api/v1/stats
```

### 5. 批量执行任务
```bash
curl -X POST http://localhost:8080/api/v1/batch \
  -H "Content-Type: application/json" \
  -d '{
    "tasks": [
      {"task": "分析本月生产成本", "task_id": "cost-001"},
      {"task": "有客户投诉产品质量问题", "task_id": "cs-002"},
      {"task": "帮我查一下本周的库存情况", "task_id": "inv-003"}
    ]
  }'
```

### 6. 健康检查
```bash
curl http://localhost:8080/health
```
