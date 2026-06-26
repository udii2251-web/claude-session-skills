---
name: new
description: 恢复之前的workflow上下文，继续工作。当用户说"new"、"继续"、"接上次"、"恢复上下文"、"上次做到哪了"、"继续做"、"接力"时使用。
---

# New Session

## 目标
让新session快速接替之前的工作，加载上下文和相关经验教训。

## 工作流程

1. **扫描可用workflow**
   - 检查项目根目录下的 `.claude/sessions/` 目录
   - 列出所有 `.md` 文件，按修改时间排序（最新的在前）
   - 格式：`workflow名称 (更新于 YYYY-MM-DD HH:MM)`

2. **展示选择列表**
   - 如果没有找到任何workflow，告知用户并建议先使用 `/die` 保存上下文
   - 如果找到workflow，列出供用户选择：
     ```
     可接替的workflow：
     1. feature-auth (更新于 2026-06-26 14:30)
     2. refactor-api (更新于 2026-06-25 16:00)
     3. fix-login-bug (更新于 2026-06-24 09:30)
     
     选择哪个workflow？[输入序号或名称]
     ```

3. **加载上下文**
   - 读取选中的 `.claude/sessions/{workflow}.md` 文件
   - 同时读取 `.claude/lessons.md`（如果存在）

4. **输出摘要**
   按以下结构输出：
   
   ```markdown
   ## 📋 {workflow名称} 上下文摘要
   
   ### 当前状态
   - [从上下文文件的 Current State 提取]
   
   ### 下一步行动
   - [从上下文文件的 Todo 提取]
   
   ### ⚠️ 相关经验提醒
   - [从 lessons.md 中筛选相关的经验条目，如果没有则显示"无相关经验"]
   
   ### 📁 关键文件
   - [从上下文文件的 Main Work 提取]
   ```
   
   摘要要简洁明了，让用户能快速理解并继续工作。

## 注意事项
- 如果 `.claude/sessions/` 目录不存在，说明从未保存过上下文
- lessons 文件可能不存在，这是正常的
- 输出的经验提醒要和当前workflow相关，不要输出无关的经验
- 保持输出简洁，避免冗长的历史叙述