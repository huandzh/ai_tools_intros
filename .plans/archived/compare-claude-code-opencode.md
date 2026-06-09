# 计划：Claude Code vs OpenCode 斜杠命令对比文档

## 目标
编写一份中文对比文档 `G:\Sandbox\qcode_testing\compare-claude-code-opencode.md`，比较 Claude Code 和 OpenCode 的 `/` 斜杠命令体系。

**受众：** 两类读者 — (1) Claude Code 老用户想了解 OpenCode 的迁移对比，(2) 两方新用户想快速了解各自的命令体系。

> audience is new comer or claude code user >(close)

## 步骤

### 1. 调研数据收集

**数据检索安全检查：**
- 每次 fetch 后检查返回内容是否有效（非空、非 404/错误页）
- 如首选来源失败，明确报告并自动走 fallback 链路
- 不允许静默失败

> make sure fetch tool or web search return responses, don't silence fail >(close)

**抓取来源：**
- Claude Code 命令文档
  - 首选：code.claude.com/docs/en/commands
  - 备选：blakecrosley.com/guides/claude-code-cheatsheet（社区镜像）
- OpenCode 命令文档
  - opencode.ai/docs/tui（所有内置命令）
  - opencode.ai/docs/commands（自定义命令机制）

### 2. 文档结构

文档用中文撰写，包含三大部分：

**（一）摘要**
- 命令生态定位对比
- 命令数量差异（Claude Code ~90+ vs OpenCode ~17）
- 设计哲学差异（全功能 vs 极简可扩展）

**（二）功能对比表**
按功能类别分表，覆盖 15+ 类别：
- 上下文管理、模型控制、项目初始化、会话管理、撤销重做
- 权限控制、代码审查、MCP/插件/技能、并行任务
- 目标驱动、诊断调试、费用用量、主题界面、分享帮助等

**（三）各自命令大全**
- Claude Code：所有 90+ 内置命令 + 捆绑 Skill/Workflow 完整列表及说明
- OpenCode：所有 17 个内置命令列表及说明（含自定义命令机制）

**（四）关键差异分析**
- 上下文管理：Claude Code 有 `/context` 可视化用量，OpenCode 无
- 代码审查：Claude Code 全套内置，OpenCode 无
- 并行编排：Claude Code 有 batch/subagent/worktree，OpenCode 无
- 费用追踪：Claude Code 有 `/usage`，OpenCode 无
- 自定义扩展：两者均支持，加载机制不同（始终加载 vs 按需加载）

### 3. 交付

- 文件路径：`G:\Sandbox\qcode_testing\compare-claude-code-opencode.md`
- 格式：标准 Markdown，中文
- 标注数据来源和抓取时间
