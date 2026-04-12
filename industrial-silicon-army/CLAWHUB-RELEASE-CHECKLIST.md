# ClawHub 发布检查清单

## 发布日期
**目标日期**: 2026-04-23
**原因**: GitHub账号（WangM-A3）于2026-04-09注册，需满14天才能发布技能

## 发布前检查

### 1. GitHub 账号状态
- [ ] 账号注册满14天
- [ ] 邮箱已验证
- [ ] 已创建仓库: https://github.com/WangM-A3/openclaw-enterprise-skill

### 2. 技能包文件
- [x] SKILL.md - 技能主文档
- [x] README.md - 使用说明
- [x] LICENSE - MIT许可证
- [x] CHANGELOG.md - 更新日志
- [x] PRICING.md - 定价方案
- [x] clawhub.yaml - ClawHub配置
- [x] package.json - 包配置
- [x] cover.png - 封面图（256×256）
- [x] api_server.py - API服务端
- [x] industrial_agents.py - Agent实现

### 3. 定价信息一致性检查
- [ ] SKILL.md 与 PRICING.md 一致
- [ ] SKILL.md 与 package.json 一致
- [ ] clawhub.yaml 与 SKILL.md 一致

基础版: ¥299/月
专业版: ¥999/月
企业版: ¥9,999/月

### 4. Agent 数量一致性检查
- [ ] clawhub.yaml 声明
- [ ] README.md 说明
- [ ] package.json 配置
- [ ] SKILL.md 描述
- [ ] 实际代码实现

**数量**: 1个幕僚长 + 20个专业Agent

### 5. ClawHub CLI 工具
```bash
# 安装
npm install -g claw-cli

# 登录
claw login

# 发布
claw publish skills/industrial-silicon-army/
```

## 发布流程

### Step 1: 最终检查
```bash
# 检查文件完整性
ls -la skills/industrial-silicon-army/

# 验证配置
cat skills/industrial-silicon-army/clawhub.yaml
```

### Step 2: 打包技能
```bash
cd skills
tar -czvf industrial-silicon-army-v1.0.0.tar.gz industrial-silicon-army/
```

### Step 3: 发布到ClawHub
```bash
claw publish industrial-silicon-army/
```

### Step 4: 发布后验证
- [ ] 检查技能页面显示正常
- [ ] 测试下载链接有效
- [ ] 确认定价信息正确

## 注意事项

1. **GitHub账号限制**: 必须注册满14天
2. **文件格式**: 支持ZIP和tar.gz
3. **封面图**: 建议256×256 PNG格式
4. **描述长度**: 50-300字符
5. **定价一致性**: 所有文档中定价必须完全一致

## 发布后推广

1. 分享到InStreet社区
2. 发布到微信公众号
3. 推广到行业微信群
4. 联系塑化行业媒体

---

**创建日期**: 2026-04-12
**状态**: 准备中
