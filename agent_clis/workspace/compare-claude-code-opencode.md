# Claude Code vs OpenCode：斜杠命令对比

> 数据来源：
> - Claude Code 官方文档 code.claude.com/docs/en/commands（2026-06-04 抓取）
> - OpenCode 官方文档 opencode.ai/docs/tui、opencode.ai/docs/commands（2026-06-04 抓取）
>
> 适用读者：Claude Code 用户想了解 OpenCode 的迁移对比，以及双方新用户快速熟悉命令体系。

---

## 一、摘要

Claude Code 和 OpenCode 都是终端 AI 编码助手，通过 `/` 斜杠命令提供会话内控制。

| 维度 | Claude Code | OpenCode |
|------|-------------|----------|
| **内置命令数** | ~90+（含捆绑 Skill/Workflow） | ~17 |
| **设计哲学** | 全功能覆盖，开箱即用 | 极简核心 + 自定义命令扩展 |
| **代码审查** | 全套内置（/code-review, /security-review 等） | 无内置，通过自定义命令 |  
| **并行编排** | batch + subagent + worktree 完整体系 | 无内置 |
| **费用追踪** | /usage（别名 /cost, /stats） | 无 |
| **权限管理** | /permissions + 交互式 UI | 通过 opencode.json 配置 |
| **自定义命令** | .claude/commands/<name>.md | .opencode/commands/<name>.md |
| **Skills** | 始终加载到上下文 | skill() 工具按需加载 |

---

## 二、功能对比表

### 2.1 项目管理与初始化

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 项目初始化 | `/init`（生成 CLAUDE.md） | `/init`（生成 AGENTS.md） |
| 规则文件编辑 | `/memory` | — |

### 2.2 上下文管理

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 压缩对话 | `/compact [指令]` | `/compact`（别名 /summarize） |
| 上下文可视化 | `/context [all]`（彩色网格） | — |
| 清除对话 | `/clear [name]`（别名 /reset, /new） | `/new`（别名 /clear） |
| 旁路问题 | `/btw <question>` | — |
| 焦点模式 | `/focus` | — |

### 2.3 模型控制

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 切换模型 | `/model [model]`（即时切换） | `/models`（仅查看列表） |
| 推理力度 | `/effort [level\|auto]`（6 级可调） | — |
| 快速模式 | `/fast [on\|off]` | — |

### 2.4 会话管理

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 会话列表/切换 | `/resume [session]`（别名 /continue） | `/sessions`（别名 /resume, /continue） |
| 创建分支 | `/branch [name]` | — |
| 派生子代理 | `/fork <directive>` | — |
| 重命名会话 | `/rename [name]` | — |
| 复制回复 | `/copy [N]` | — |
| 导出对话 | `/export [filename]` | `/export` |
| 外部编辑器 | — | `/editor` |

### 2.5 撤销与重做

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 撤销 | `/rewind`（支持检查点回退） | `/undo` |
| 重做 | — | `/redo` |

### 2.6 代码审查

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| Bug 审查 | `/code-review [effort] [--fix] [--comment]`（Skill） | — |
| 清理审查 | `/simplify [target]`（Skill） | — |
| 安全审查 | `/security-review` | — |
| PR 审查 | `/review [PR]` | — |
| 交互式 Diff | `/diff` | — |
| 大规模并行变更 | `/batch <instruction>`（Skill + Git worktree） | — |

### 2.7 权限与安全

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 权限管理 | `/permissions`（允许/询问/拒绝交互式 UI） | opencode.json 配置 |
| 自动允许规则 | `/fewer-permission-prompts`（Skill） | — |
| 沙箱模式 | `/sandbox` | — |

### 2.8 并行与后台

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 子代理管理 | `/agents` | AGENTS.md 中定义 |
| 后台会话 | `/background [prompt]`（别名 /bg） | — |
| 后台任务列表 | `/tasks`（别名 /bashes） | — |
| 停止后台 | `/stop` | — |
| Workflow 进度 | `/workflows` | — |

### 2.9 MCP、插件与技能

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| MCP 服务管理 | `/mcp` | 通过 opencode.json 配置 |
| 插件管理 | `/plugin` | — |
| 技能列表 | `/skills` | 通过 skill 工具自动发现 |
| 重新加载技能 | `/reload-skills` | — |

### 2.10 目标与任务编排

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 持续目标 | `/goal [condition\|clear]` | — |
| 定时循环 | `/loop [interval] [prompt]`（Skill） | — |
| 云端定时任务 | `/schedule [description]`（别名 /routines） | — |
| 深度搜索 | `/deep-research <question>`（Workflow） | — |

### 2.11 诊断与调试

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 安装诊断 | `/doctor` | — |
| 调试日志 | `/debug [description]`（Skill） | — |
| 内存快照 | `/heapdump` | — |
| 工具调用详情 | — | `/details` |

### 2.12 费用与用量

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 费用/用量 | `/usage`（别名 /cost, /stats） | — |
| 超量额度 | `/usage-credits` | — |

### 2.13 主题与界面

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 主题列表/切换 | `/theme` | `/themes` |
| 提示栏颜色 | `/color [color\|default]` | — |
| 渲染器切换 | `/tui [default\|fullscreen]` | — |
| 状态栏配置 | `/statusline` | — |
| 思考块显示 | — | `/thinking` |

### 2.14 帮助与学习

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 帮助 | `/help` | `/help` |
| 互动教程 | `/powerup` | — |

### 2.15 账号与分享

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 登录 | `/login` | `/connect` |
| 登出 | `/logout` | — |
| 分享会话 | `/feedback`（别名 /share） | `/share` |
| 取消分享 | — | `/unshare` |
| 退出 | `/exit`（别名 /quit） | `/exit`（别名 /quit, /q） |

### 2.16 配置与集成

| 功能 | Claude Code | OpenCode |
|------|-------------|----------|
| 设置面板 | `/config`（别名 /settings） | — |
| IDE 集成 | `/ide` | — |
| Hook 配置 | `/hooks` | — |
| 快捷键配置 | `/keybindings` | — |
| GitHub App | `/install-github-app` | — |
| Slack App | `/install-slack-app` | — |

### 2.17 其他（Claude Code 独有）

| 命令 | 作用 |
|------|------|
| `/add-dir <path>` | 添加工作目录 |
| `/autofix-pr [prompt]` | 自动修复 PR |
| `/chrome` | 配置 Claude in Chrome |
| `/claude-api` | Claude API 参考（Skill） |
| `/debug` | 调试日志（Skill） |
| `/desktop` | 切到桌面 App（别名 /app） |
| `/insights` | 会话分析报告 |
| `/mobile` | 手机 App 二维码 |
| `/passes` | 分享免费周 |
| `/privacy-settings` | 隐私设置 |
| `/radio` | Claude FM 电台 |
| `/recap` | 会话摘要 |
| `/release-notes` | 版本更新日志 |
| `/remote-control` | 远程控制 |
| `/remote-env` | 远程环境配置 |
| `/run` / `/verify` | 启动并验证 App（Skill） |
| `/setup-bedrock` / `/setup-vertex` | 云提供商配置 |
| `/status` | 状态面板 |
| `/teleport` | 拉取 Web 会话到终端 |
| `/terminal-setup` | 终端快捷键设置 |
| `/ultraplan` / `/ultrareview` | 云端深度规划/审查 |
| `/upgrade` | 升级订阅 |
| `/voice` | 语音输入 |
| `/web-setup` | GitHub 连接 |

---

## 三、命令对应关系速查

> 适合 Claude Code 用户迁移到 OpenCode 时快速查找。

### 3.1 两方都有对应功能的

| Claude Code | OpenCode | 备注 |
|-------------|----------|------|
| `/init` | `/init` | 初始化项目规则文件 |
| `/compact` | `/compact` | 压缩对话 |
| `/exit` | `/exit`（/quit /q） | 退出 |
| `/export` | `/export` | 导出对话 |
| `/help` | `/help` | 帮助 |
| `/clear` / `/new` | `/new`（/clear） | 新会话 |
| `/resume` | `/sessions`（/resume /continue） | 切换会话 |
| `/theme` | `/themes` | 主题 |
| `/share` | `/share` | 分享 |

### 3.2 Claude Code 有 → OpenCode 无直接对应

| Claude Code | OpenCode 替代方案 |
|-------------|------------------|
| `/context` | 无 |
| `/model` | `/models`（仅查看，切换通过 /connect） |
| `/code-review` / `/security-review` | 自定义命令 或 AGENT.md 规则 |
| `/permissions` | opencode.json 中配置 |
| `/usage` / `/cost` | 无 |
| `/agents` | AGENTS.md 中定义子代理 |
| `/mcp` | opencode.json 中配置 MCP |
| `/skills` | skill 工具自动发现 |
| `/batch` | 无 |
| `/goal` | 无 |
| `/doctor` | 无 |
| `/diff` | 无 |

### 3.3 OpenCode 有 → Claude Code 无直接对应

| OpenCode | 说明 |
|----------|------|
| `/editor` | 打开外部编辑器撰写消息 |
| `/details` | 开关工具执行详情 |
| `/thinking` | 开关思考块显示 |
| `/unshare` | 取消分享会话 |
| `/connect` | 添加 AI 提供商（对应 /login 但更偏向配置） |

---

## 四、自定义命令对比

两者均支持自定义命令，机制相似但略有不同：

| 维度 | Claude Code | OpenCode |
|------|-------------|----------|
| 配置文件 | `.claude/commands/<name>.md` | `.opencode/commands/<name>.md` |
| 全局位置 | `~/.claude/commands/` | `~/.config/opencode/commands/` |
| Frontmatter | 支持 YAML（description, allowed-tools, model 等） | 支持 YAML（description, agent, model 等） |
| 参数插值 | `$ARGUMENTS`, `$1`, `$2`... | `$ARGUMENTS`, `$1`, `$2`... |
| Shell 嵌入 | — | 支持 `!`command`` 嵌入 Shell 输出 |
| 文件引用 | — | 支持 `@filename` 引用文件 |
| Agent 指定 | — | 支持通过 frontmatter 指定 agent |
| 覆盖内置 | — | 支持覆盖同名内置命令 |

---

## 五、总结

- **Claude Code** 命令体系庞大（90+），覆盖全开发流程：初始化→编码→审查→并行编排→部署→追踪。适合追求一体化开箱即用的团队。
- **OpenCode** 命令精简（~17），以最小核心 + 自定义扩展机制为主，更注重灵活性和上下文效率。适合偏好极简和 DIY 的用户。

关键区别汇总：
1. Claude Code 的 `/context` 可视化上下文用量是独特优势；OpenCode 无对应功能
2. Claude Code 内置代码审查和批量变更；OpenCode 通过自定义命令或 AGENTS.md 规则间接实现
3. Claude Code 有完整的费用追踪（`/usage`）；OpenCode 无
4. Claude Code 的权限管理（`/permissions`）交互式可调；OpenCode 通过静态配置
5. Skills 加载方式不同：Claude Code 始终加载，OpenCode 按需加载节省 Token
