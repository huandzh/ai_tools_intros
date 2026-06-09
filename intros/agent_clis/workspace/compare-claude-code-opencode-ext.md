# Claude Code vs OpenCode 对比：Skills / Plugins / CLI Args

> 拓展篇 — 继斜杠命令对比后的三个新维度
>
> 数据来源：
> - Claude Code 官方文档 (code.claude.com/docs) — 2026-06-04 抓取
> - OpenCode 官方文档 (opencode.ai/docs) — 2026-06-04 抓取

---

## 一、Skills（技能）对比

### 1.1 概览

| 维度 | Claude Code | OpenCode |
|------|-------------|----------|
| 标准 | Agent Skills 开放标准 (agentskills.io) + 扩展 | Agent Skills 开放标准 (agentskills.io) |
| 文件名 | `SKILL.md` | `SKILL.md` |
| 兼容性 | 读取 `.claude/skills/` 和 `.claude/commands/` | 读取 `.opencode/skills/` + `.claude/skills/` + `.agents/skills/` |
| 加载机制 | 描述始终在上下文，完整内容按需加载 | 通过 `skill` 工具按需加载（描述 + 内容） |
| 自动触发 | 默认允许模型自动调用（可禁用） | 通过 `skill` 工具由 agent 决定 |

### 1.2 文件位置与发现路径

**Claude Code：**
- 企业级：managed settings 统一部署
- 全局：`~/.claude/skills/<name>/SKILL.md`
- 项目：`.claude/skills/<name>/SKILL.md`
- 插件：`<plugin>/skills/<name>/SKILL.md`
- 旧式兼容：`.claude/commands/<name>.md`（仍可用，功能少）
- 向上搜索到 Git root，向下按需发现子目录 skill
- `--add-dir` 参数新增的目录也会加载 `.claude/skills/`

**OpenCode：**
- 全局：`~/.config/opencode/skills/<name>/SKILL.md`
- 项目：`.opencode/skills/<name>/SKILL.md`
- 兼容 Claude：`.claude/skills/<name>/SKILL.md`
- 兼容 Agent：`.agents/skills/<name>/SKILL.md`
- 从 cwd 向上遍历到 Git worktree 发现

OpenCode 不加载来自 `--add-dir` 或插件目录的 skills。

### 1.3 Frontmatter 字段对比

| 字段 | Claude Code | OpenCode |
|------|-------------|----------|
| `name` | 可选（默认目录名） | **必填** |
| `description` | 推荐（Claude 自动触发依据） | **必填**（1-1024 字符） |
| `when_to_use` | 额外触发条件 | ❌ |
| `disable-model-invocation` | ✅ 阻止模型自动加载 | ❌ |
| `user-invocable` | ✅ 设为 false 时隐藏 `/` 菜单 | ❌ |
| `allowed-tools` | ✅ Skill 激活时免审批的工具 | ❌ |
| `disallowed-tools` | ✅ Skill 激活时禁用的工具 | ❌ |
| `model` | ✅ 覆盖模型 | ❌ |
| `effort` | ✅ 覆盖推理力度 | ❌ |
| `context` | ✅ 设为 `fork` 在子代理中运行 | ❌ |
| `agent` | ✅ 指定子代理类型 | ❌ |
| `hooks` | ✅ 绑定到 Skill 生命周期 | ❌ |
| `paths` | ✅ 限制仅匹配文件时激活 | ❌ |
| `shell` | ✅ 指定 bash/powershell | ❌ |
| `argument-hint` | ✅ 参数自动补全提示 | ❌ |
| `arguments` | ✅ 命名位置参数 | ❌ |
| `license` | ❌ | ✅ 可选 |
| `compatibility` | ❌ | ✅ 可选 |
| `metadata` | ❌ | ✅ 可选（string-to-string map） |

### 1.4 如何编写 Skill

**Claude Code** 支持多种创建方式：
1. **手动创建**：`mkdir -p ~/.claude/skills/<name>/` + 写 `SKILL.md`
2. **自动生成**：`/run-skill-generator` — 记录项目构建/启动步骤并自动生成 skill
3. **自定义命令升级**：`.claude/commands/<name>.md` 自动兼容为 skill
4. **支持辅助文件**：同目录可放 `template.md`、`examples/`、`scripts/` 等

**OpenCode** 创建方式：
1. **手动创建**：`.opencode/skills/<name>/SKILL.md`
2. **YAML frontmatter**：`name` 和 `description` 必须，其他字段忽略

### 1.5 加载机制差异

| 特性 | Claude Code | OpenCode |
|------|-------------|----------|
| Skill 描述 | 加载到上下文，agent 可见列表 | 通过 `skill` 工具描述显示 |
| 完整内容 | 按需加载（调用时） | 按需加载（`skill({ name })`） |
| 上下文驻留 | 一次加载持续整个会话 | 调用后驻留 |
| 自动压缩 | 压缩后重新附加上次调用的 skill（前 5000 token） | 依赖 compaction 机制 |
| 实时检测变更 | ✅ 编辑 SKILL.md 即时生效 | ❌ 需重启 |
| 子代理预加载 | ✅ `skills` 字段预加载到子代理 | ❌ |

### 1.6 权限控制对比

**Claude Code** 三层控制：
1. **Skill 级别**：`allowed-tools` / `disallowed-tools` frontmatter
2. **Agent 级别**：权限规则 `Skill(name)` 模式匹配
3. **全局禁用**：`/permissions` 中 deny `Skill` 工具
4. **Skill 覆盖**：`skillOverrides` 设置 `on/off/name-only/user-invocable-only`

**OpenCode** 通过 `opencode.json` 的 `permission.skill` 模式匹配：
- `*`: allow/deny/ask
- 支持通配符 `internal-*`
- 可在 agent frontmatter 或 `opencode.json` 中针对不同 agent 覆盖

### 1.7 捆绑 Skills

**Claude Code** 内置多个捆绑 Skill（基于 prompt，非固定逻辑）：
- `/code-review` — diff 审查找 Bug
- `/simplify` — 代码清理重构
- `/debug` — 调试日志分析
- `/loop` — 循环执行任务
- `/claude-api` — Claude API 参考
- `/run` — 启动并验证应用
- `/verify` — 构建运行验证变更
- `/run-skill-generator` — 自动生成 run/verify skill
- `/batch` — 大规模并行变更
- `/fewer-permission-prompts` — 自动减少权限提示

**OpenCode** 无内置捆绑 Skills。

### 1.8 社区热门 Skills 实例：`frontend-slides`

`frontend-slides` 是一个生成 HTML 演示文稿的 Skill/Plugin，同时支持两端，是了解 Skill 跨平台兼容性的好例子。

| 维度 | Claude Code 版 | OpenCode 版 |
|------|----------------|-------------|
| 作者 | zarazhangrui | TMFNK |
| 仓库 | `zarazhangrui/frontend-slides` | `TMFNK/frontend-slides-OpenCode` |
| Star | 19.8k | — |
| 安装方式 | `/plugin marketplace add <url>` + `/plugin install` | 放入 `.opencode/skills/frontend-slides/` |
| 核心原理 | `SKILL.md` 定义，agent 自动触发 | 同 — `SKILL.md` 可互相读取 |
| 功能亮点 | 零依赖 HTML 幻灯片、PPT 转换、可视化风格挑选、反 AI 模板设计 | 同上 + 针对 OpenCode agent 配置格式适配 |

核心 SKILL.md 本身可被两端通用，但 Claude Code 版多出 plugin.json（支持 `/plugin install`）和 Claude-specific 字段，OpenCode 版则调整了 agent 配置和工具约定。

---

## 二、Plugins / 自定义工具对比

### 2.1 插件架构对比

| 维度 | Claude Code | OpenCode |
|------|-------------|----------|
| 插件语言 | 目录结构（skills/agents/hooks/MCP/LSP） | JS/TS 模块 |
| 入口 | `.claude-plugin/plugin.json` 清单文件 | JS/TS 文件导出 Plugin 函数 |
| 发布渠道 | 官方/社区 Marketplace、Git 仓库、URL | npm 包、本地文件 |
| 安装方式 | `/plugin install`, `--plugin-dir`, `--plugin-url` | npm config 或 `.opencode/plugins/` |
| 命名空间 | skills 自动加 `plugin-name:` 前缀 | 工具名不冲突即可 |
| 版本管理 | 支持 version 字段或 git commit SHA | npm 版本管理 |

### 2.2 Claude Code 插件能力

插件目录可以包含：
- `skills/` — Skill 定义
- `commands/` — 旧式命令（推荐迁到 skills）
- `agents/` — 自定义子代理
- `hooks/` — 事件处理器（`hooks.json`）
- `.mcp.json` — MCP 服务器配置
- `.lsp.json` — LSP 语言服务器
- `monitors/` — 后台监控
- `bin/` — 添加到 Bash PATH 的可执行文件
- `settings.json` — 默认设置

**插件技能命名空间**：`/plugin-name:skill-name`，避免冲突。

**开发工具**：
- `claude plugin init <name>` — 快速初始化
- `claude plugin validate` — 提交前校验
- `claude plugin prune` — 清理无效插件
- `claude plugin tag` — 创建版本标签

### 2.3 OpenCode 插件能力

插件是 JS/TS 模块，支持事件钩子：
- `tool.execute.before` / `tool.execute.after` — 工具调用前后
- `session.created` / `session.compacted` — 会话生命周期
- `permission.asked` / `permission.replied` — 权限事件
- `file.edited` / `file.watcher.updated` — 文件事件
- `shell.env` — 注入环境变量
- 插件内也可注册自定义工具（使用 `tool()` 辅助函数）

**插件加载顺序**：
1. 全局 config → 项目 config
2. 全局 plugin 目录 → 项目 plugin 目录

**注意**：`frontend-design` 是 Claude Code 官方插件（Anthropic 开发，`/plugin install frontend-design@claude-plugins-official`），**不直接支持 OpenCode**。社区有第三方兼容版本但未经验证。

**以 `opencode-notify` 为例**（npm 发布的 OpenCode 插件）：
- 在 `opencode.json` 的 `plugin` 数组中声明 `"opencode-notify"`
- 启动时 Bun 自动安装到 `~/.cache/opencode/node_modules/`
- 插件注册事件钩子，在任务完成时发送系统通知

### 2.4 SDK 对比

| 维度 | Claude Code | OpenCode |
|------|-------------|----------|
| SDK 语言 | —（插件基于目录配置） | TypeScript/JS，`@opencode-ai/sdk` |
| API 风格 | — | REST API，类型安全客户端 |
| 创建会话 | — | `client.session.create()` |
| 发送消息 | — | `client.session.prompt()` |
| 结构化输出 | — | JSON Schema 验证 |
| 文件操作 | — | `client.file.read()`, `client.find.text()` |
| 事件流 | — | `client.event.subscribe()` SSE |
| 工具扩展 | hook 系统 | `tool()` 辅助函数 |

### 2.5 自定义工具对比

| 维度 | Claude Code | OpenCode |
|------|-------------|----------|
| 定义位置 | 插件 hook 方式 | `.opencode/tools/<name>.ts` 或插件内 |
| 定义语言 | — | TypeScript/JS（可调用任意语言脚本） |
| 参数验证 | — | Zod schema |
| Schema 依赖 | — | `tool.schema`（基于 Zod） |
| 上下文 | — | `context.agent/sessionID/messageID/directory/worktree` |
| 多工具文件 | — | 支持单个文件导出多个工具 |
| 替换内置 | — | 同名自定义工具覆盖内置工具 |

---

## 三、CLI Args（命令行参数）对比

### 3.1 基础命令对比

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 启动交互式 | `claude` | `opencode` |
| 带初始提示启动 | `claude "query"` | `opencode run "query"` |
| Print 模式 | `claude -p "query"` | `opencode run "query"` |
| 管道输入 | `cat file \| claude -p "query"` | `opencode run` |
| 继续上次会话 | `claude -c` / `claude --continue` | `opencode -c` / `opencode --continue` |
| 恢复指定会话 | `claude -r <session>` / `claude --resume` | `opencode -s <session>` / `opencode --session` |
| 指定目录 | `claude /path` | `opencode [project]` |
| 更新 | `claude update` | `opencode upgrade` |
| 版本 | `claude --version` | `opencode -v` / `opencode --version` |

### 3.2 会话恢复详细对比

| 方式 | Claude Code | OpenCode |
|------|-------------|----------|
| 自动继续上一条 | `-c` / `--continue` | `-c` / `--continue` |
| 按 ID/名称恢复 | `-r <id>` / `--resume <name>` | `-s <id>` / `--session <id>` |
| 分叉恢复 | `--fork-session` (创建新 session ID) | `--fork` |
| 会话命名 | `-n <name>` | `--title <title>` |
| 列表查看 | `claude -r`（交互式选择器） | `opencode session list` |
| 后台会话恢复 | ✅（标记 `bg`） | ❌ |
| 从 PR 链接恢复 | `--from-pr <number>` | ❌ |

### 3.3 模型与推理参数

| 参数 | Claude Code | OpenCode |
|------|-------------|----------|
| 指定模型 | `--model <name>` | `-m <provider/model>` 或 `--model` |
| 推理力度 | `--effort <level>` | `--variant`（provider-specific） |
| 最大轮次 | `--max-turns <N>` | ❌ |
| API 预算上限 | `--max-budget-usd <amount>` | ❌ |
| 回退模型 | `--fallback-model <name>` | ❌ |

### 3.4 权限与安全参数

| 参数 | Claude Code | OpenCode |
|------|-------------|----------|
| 权限模式 | `--permission-mode <mode>` | ❌（通过 config 配置） |
| 跳过权限 | `--dangerously-skip-permissions` | `--dangerously-skip-permissions` |
| 允许工具 | `--allowedTools "..."` | ❌（通过 config 配置） |
| 禁止工具 | `--disallowedTools "..."` | ❌ |
| 沙箱模式 | `--sandbox` | ❌ |
| 无权限跳过的自动模式 | `--permission-mode auto` | ❌ |

### 3.5 输出格式控制

| 参数 | Claude Code | OpenCode |
|------|-------------|----------|
| Print 模式 | `-p` / `--print` | `opencode run` |
| JSON 输出 | `--output-format json` | `--format json` |
| Streaming JSON | `--output-format stream-json` | ❌ |
| JSON Schema 验证 | `--json-schema <schema>` | ❌ |
| 流式输入 | `--input-format stream-json` | ❌ |

### 3.6 调试与诊断

| 参数 | Claude Code | OpenCode |
|------|-------------|----------|
| 调试模式 | `--debug [category]` | `--log-level DEBUG` |
| 调试日志文件 | `--debug-file <path>` | ❌ |
| 日志输出 | — | `--print-logs` |
| 健康检查 | `claude doctor` | ❌ |

### 3.7 插件与扩展

| 参数 | Claude Code | OpenCode |
|------|-------------|----------|
| 本地加载插件 | `--plugin-dir <path>` | 放入 `.opencode/plugins/` |
| URL 加载插件 | `--plugin-url <url>` | ❌ |
| MCP 配置 | `--mcp-config <json>` | ❌（通过 config） |
| 禁止斜杠命令 | `--disable-slash-commands` | ❌ |
| 极简模式 | `--bare`（跳过 hooks/skills/plugins） | `--pure`（无外部插件） |
| Chrome 集成 | `--chrome` / `--no-chrome` | ❌ |

### 3.8 附加工作目录

| 参数 | Claude Code | OpenCode |
|------|-------------|----------|
| 添加目录 | `--add-dir <path>` | ❌ |
| 持久化配置 | `permissions.additionalDirectories` | ❌ |

### 3.9 后台与会话管理 CLI

| 参数 | Claude Code | OpenCode |
|------|-------------|----------|
| 后台启动 | `claude --bg "task"` | ❌（实验性 `OPENCODE_EXPERIMENTAL_BACKGROUND_SUBAGENTS`） |
| 后台列表 | `claude agents [--json]` | ❌ |
| 附加到会话 | `claude attach <id>` | `opencode attach <url>` |
| 停止会话 | `claude stop <id>` | ❌ |
| 删除会话 | `claude rm <id>` | `opencode session delete <id>` |
| 日志查看 | `claude logs <id>` | ❌ |
| 会话导出 | — | `opencode export <id>` |
| 会话导入 | — | `opencode import <file>` |

### 3.10 其他管理命令

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 认证登录 | `claude auth login [--console]` | `opencode auth login` |
| 认证状态 | `claude auth status [--text]` | `opencode auth list` |
| 登出 | `claude auth logout` | `opencode auth logout` |
| Token 生成 | `claude setup-token` | ❌ |
| MCP 管理 | `claude mcp add/list/auth` | `opencode mcp add/list/auth` |
| 插件管理 | `claude plugin install/prune/tag` | `opencode plugin <module>` |
| 异步审查 | `claude ultrareview [target]` | ❌ |
| 项目清除 | `claude project purge [path]` | ❌ |
| 统计 | — | `opencode stats [--days] [--models]` |
| Web 界面 | `claude --remote` | `opencode web` |
| 服务器模式 | `claude remote-control` | `opencode serve` |

### 3.11 环境变量对比

| 类别 | Claude Code | OpenCode |
|------|-------------|----------|
| API 密钥 | `ANTHROPIC_API_KEY` | 通过 `opencode auth login` 存储 |
| 代理 | `HTTP_PROXY`, `HTTPS_PROXY` | ❌ |
| 禁用更新 | `DISABLE_AUTOUPDATER`, `DISABLE_UPDATES` | `OPENCODE_DISABLE_AUTOUPDATE` |
| 禁用遥测 | `DISABLE_TELEMETRY` | ❌ |
| 模型覆盖 | `ANTHROPIC_MODEL` | ❌ |
| 超时控制 | `BASH_DEFAULT_TIMEOUT_MS`, `MCP_TIMEOUT` | `OPENCODE_EXPERIMENTAL_BASH_DEFAULT_TIMEOUT_MS` |
| CLI 客户端 | — | `OPENCODE_CLIENT` |
| 配置路径 | — | `OPENCODE_CONFIG`, `OPENCODE_TUI_CONFIG` |
| 禁用 Claude 兼容 | — | `OPENCODE_DISABLE_CLAUDE_CODE` |
| Web Server 密码 | — | `OPENCODE_SERVER_PASSWORD` |

---

## 四、总结

### Skills
- **Claude Code** 的 Skills 系统功能完整，frontmatter 支持 15+ 字段，支持子代理执行、自动触发控制、工具权限绑定等高级特性
- **OpenCode** 的 Skills 遵循标准 Agent Skills 规范，保持简单（仅 `name` + `description` 必填），通过 `skill` 工具按需加载，**兼容 Claude Code 的 `.claude/skills/` 路径**

### Plugins / 自定义工具
- **Claude Code** 的插件是**目录结构**式（skills/agents/hooks/MCP/LSP 等），依托 Marketplace 分发，功能强大但复杂度高
- **OpenCode** 的插件是 **JS/TS 模块**式，支持事件钩子和自定义工具注册，通过 npm 或本地文件分发，API 更接近传统 Node.js 插件模式

### CLI Args
- **Claude Code** 拥有极其丰富的 CLI 参数体系（50+ flags），覆盖权限、模型、会话、调试、MCP、后台等全面场景
- **OpenCode** 的 CLI 设计更精简，核心功能通过子命令（`run`, `auth`, `session`, `mcp`, `plugin` 等）组织，适合轻量使用和脚本集成

### 适用场景建议

| 需求 | 推荐工具 |
|------|---------|
| 需要丰富的代码审查能力 | Claude Code |
| 需要并行任务编排（batch/worktree） | Claude Code |
| 需要精细的 Skill 权限控制 | Claude Code |
| 需要轻量、极简的工具 | OpenCode |
| 需要按需加载 Skill 节省 Token | OpenCode |
| 需要自定义工具（任意语言脚本） | OpenCode |
| 需要开箱即用的费用追踪 | Claude Code |
| 需要 JS SDK 程序化控制 | OpenCode |
