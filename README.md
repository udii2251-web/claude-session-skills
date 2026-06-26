# Claude Session Skills

> **解决Claude Code多session并行开发的核心痛点：上下文混淆**

## 🎯 核心价值

**痛点**：Claude Code的记忆系统按项目隔离，同一项目下多个并行session会共享记忆，导致：
- Session A在开发"登录功能"，Session B在开发"支付功能" → 上下文互相干扰
- 新session打开后，不知道上次做到哪了，需要重新阅读整个对话
- 踩过的坑、重要经验无法沉淀，每次都要重新发现

**解决方案**：
- `/die` - 旧session关闭前，保存当前workflow的完整上下文
- `/new` - 新session开始时，选择并恢复某个workflow的上下文
- `.claude/lessons.md` - 项目级经验知识库，随session持续积累

**创新亮点**：
- ✅ **Workflow隔离** - 每个任务独立文件，并行session互不干扰
- ✅ **知识沉淀** - 自动记录踩坑经验，避免重复犯错（独家功能）
- ✅ **高度自动化** - workflow名称自动总结，经验自动判断，零操作负担

---

## 📦 功能特性

### `/die` - 保存当前session上下文
```
用户：/die
→ 自动总结workflow: feature-auth
→ 保存到 .claude/sessions/feature-auth.md
→ 检测踩坑经验，追加到 .claude/lessons.md
```

自动生成结构化交接文档：
- 背景（用户目标、关键决策）
- 主要工作（已完成、关键文件）
- 当前状态（git状态、已知问题）
- 待办事项（下一步行动）
- 给下一个session的提示

### `/new` - 恢复workflow上下文
```
用户：/new
→ 列出：feature-auth、refactor-api、fix-bug
→ 选择：feature-auth
→ 输出：上下文摘要 + 相关经验提醒
```

输出简洁摘要，让你立即理解：
- 📋 当前状态 - 做到哪了
- 📝 下一步行动 - 该做什么
- ⚠️ 经验提醒 - 避免踩坑
- 📁 关键文件 - 需要关注哪些

### `.claude/lessons.md` - 项目知识库
自动积累的经验示例：
```markdown
## [2026-06-26] feature-auth

### 登录接口超时处理
**问题：** 前端设置10秒超时，后端弱网需15秒，频繁超时
**解决：** 前端调至20秒，后端加慢请求日志
**关键点：** 超时设置需考虑弱网，前后端协同
```

---

## 🚀 快速开始

### 安装

```bash
# 1. 克隆仓库
git clone https://github.com/yourusername/claude-session-skills.git

# 2. 复制skills到你的项目
cp -r claude-session-skills/skills/* your-project/.claude/skills/

# 3. 创建sessions目录（首次使用）
mkdir -p your-project/.claude/sessions
```

### 使用流程

**旧session关闭前：**
```
/die
```

**新session开始时：**
```
/new
→ 选择要接替的workflow
→ 立即开始工作
```

---

## 📁 文件结构

```
your-project/
└── .claude/
    ├── skills/
    │   ├── die/
    │   │   └── SKILL.md        # 保存上下文skill
    │   └── new/
    │   │       └── SKILL.md    # 恢复上下文skill
    ├── sessions/               # workflow上下文（按任务隔离）
    │   ├── feature-auth.md     # 登录功能开发
    │   ├── refactor-api.md     # API重构
    │   └── fix-bug.md          # Bug修复
    └── lessons.md              # 项目经验知识库（持续积累）
```

---

## 💡 使用场景

### 场景1：并行开发多个功能
```
周一：Session A 开发"登录功能" → /die
周二：Session B 开发"支付功能" → /die
周三：新session → /new → 选择"登录功能"继续
```
每个workflow独立文件，互不干扰。

### 场景2：跨session接替工作
```
昨晚：开发到一半，/die 保存上下文
今早：新session，/new 恢复，立即知道：
  - 做到哪了（刚完成API对接）
  - 下一步（需要加错误处理）
  - 踩过的坑（超时设置问题）
```

### 场景3：团队知识沉淀
```
多次session后，lessons.md积累了：
- 接口超时处理经验
- 并发竞态问题解决方案
- 性能优化技巧
...
新成员也能快速了解项目"坑点"
```

---

## 🎨 对比官方方案

| 功能 | 本方案 | 官方CLAUDE.md |
|------|--------|--------------|
| Workflow隔离 | ✅ 独立文件，并行session互不干扰 | ❌ 单一文件，所有内容混杂 |
| 上下文结构化 | ✅ 标准模板（背景/进度/待办） | ❌ 自由格式，需手动维护 |
| 经验知识沉淀 | ✅ 自动记录，持续积累 | ❌ 无此机制 |
| 新session恢复 | ✅ 选择workflow，一键加载 | ❌ 需手动查阅编辑 |
| 操作负担 | ✅ 零负担，全自动 | ❌ 每次需手动编辑 |

---

## 🔧 自定义

### 触发词配置
两个skill支持多种触发方式：

`/die` 支持：
- `die`、`临终`、`遗言`、`更新上下文`、`交接`、`接力`

`/new` 支持：
- `new`、`继续`、`接上次`、`恢复上下文`、`接力`

可在 `SKILL.md` 的 `description` 字段添加更多触发词。

### Git忽略建议
根据团队需求，可选择：
```gitignore
# 忽略session上下文（个人开发）
.claude/sessions/

# 或保留上下文（团队共享）
# .claude/sessions/  → 提交到git，团队成员可接替
# .claude/lessons.md → 提交到git，团队共享经验
```

---

## 🤝 贡献

欢迎提交Issue和PR：
- 分享你的使用场景
- 提出改进建议
- 修复bug或优化skill

---

## 📄 License

MIT License

---

## 🙏 致谢

灵感来源于Claude Code社区对多session并行开发的需求讨论。

---

**一句话总结**：
> 多session并行开发不混淆，上下文一键保存恢复，踩坑经验自动沉淀。