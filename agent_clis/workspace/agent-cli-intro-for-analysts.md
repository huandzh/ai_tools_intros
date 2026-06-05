# Agent CLI 工具入门

## Part 1：为什么要用 CLI？（演示时间）

### 核心逻辑

- **AI 迭代快，CLI 是供给侧最合理的选择**：GPT / Claude 每次更新，新能力总是先落在 API 和 CLI 上，GUI 产品要等数月甚至更久。如果你想第一时间用上最新能力——CLI 是唯一途径。
- **人输出的带宽有限**：语言（自然语言 / 代码）和图像的信息密度远高于操作动作（鼠标点击、菜单导航）。连续的操作步骤在可预见的未来都很难成为 AI agent 的有效输入。
- **（玩笑）**：等 AI 再进化一轮，可能 UI 又回到图形界面——人只需要点点点，然后背锅。

**核心论点：使用 CLI 不是技术选择，而是效率选择。**

### 演示对比

| 任务           | GUI 方式                         | CLI + AI 方式                                                 |
| ------------ | ------------------------------ | ----------------------------------------------------------- |
| 把网页内容抓下来转成表格 | 打开网页 → 选中 → 复制 → 贴到 Excel → 分列 | `claude "fetch this URL, extract the table, save as CSV"`   |
| 每天合并 10 个报表  | 逐个打开 → 复制 → 粘贴 → 保存            | `opencode run "merge all xlsx files in ./reports into one"` |
| 按条件筛选并邮件发送   | Excel 筛选 → 另存 → 打开邮箱 → 附件上传    | `claude "filter sales > 10000, save, email to team"`        |

---

## Part 2：认识终端与 TUI，选个趁手的工具

### 什么是终端（Terminal Emulator）？

终端是跟计算机对话的"文字窗口"——

- 你在里面**打字**，计算机**回答文字**
- 没有按钮、没有菜单、没有鼠标
- 一切靠**命令**（Command）

**截图说明**：传统终端（黑底白字） vs Warp（现代化 UI）

### 什么是 TUI（Terminal UI）工具？

除了终端本身，终端里还跑着大量 **TUI（终端界面）工具**——它们用键盘操作，比 GUI 快，比纯 CLI 直观：

| TUI 工具         | 用途        | 类比 GUI 工具              |
| -------------- | --------- | ---------------------- |
| `lazygit`      | Git 可视化操作 | SourceTree / GitKraken |
| `btop`         | 系统资源监控    | 任务管理器                  |
| `yazi` / `nnn` | 文件管理      | 资源管理器 / Finder         |
| `fzf`          | 模糊搜索      | Ctrl+P 全局搜索            |

**关键点**：Claude Code 和 OpenCode 本身就是 TUI 工具——它们既是终端里的应用，也帮你操作终端的其他工具。

### 推荐终端：Warp

Warp 是一个现代化的终端模拟器，用 Rust 编写，开源（AGPL v3）。用它跑 Claude Code / OpenCode 体验最好。

| 对 agent 工具有帮助的特性 | 说明                                           |
| ---------------- | -------------------------------------------- |
| **Blocks（块输出）**  | 每个命令和输出自动打包成块，可折叠/搜索/分享——跑 agent 时输出很长，这功能救命 |
| **GPU 渲染**       | 大输出不卡顿，agent 日志再多也不掉帧                        |
| **多行输入编辑**       | 像编辑器一样选中、复制、粘贴自然语言指令                         |
| **跨平台**          | macOS / Linux / Windows 全支持                  |

Warp 也内置了 **Warp AI**（需登录账号，免费版有限额），提供命令建议和错误修复，但非必需——本场主题的 Claude Code 和 OpenCode 自带 AI，在任何终端都能跑。

#### 安装 Warp（仅 Windows 用户）

```powershell
# 从 https://www.warp.dev 下载安装包，双击安装
# 支持 x64 和 ARM64
```

**演讲备注**：演示 Warp 的 Blocks 和 AI 命令建议，突出与传统终端的对比。

---

## Part 3：安装 CLI 工具（Claude Code & OpenCode）

### 对比总览

| 特性                    | OpenCode                                                   | Claude Code                   |
| --------------------- | ---------------------------------------------------------- | ----------------------------- |
| 开发方                   | SST 团队 / 开源社区                                              | Anthropic                     |
| 开源                    | ✅ MIT 开源                                                   | ❌ 闭源                          |
| 价格                    | 免费（仅付 API 费用）                                              | Claude Pro $20/月 或 API 按量计费   |
| 模型支持                  | 75+ 提供商（Anthropic / OpenAI / Google / DeepSeek / Ollama 等） | 仅 Anthropic Claude            |
| 默认模型                  | 可配置，支持免费内置模型                                               | Claude Sonnet 4               |
| 安装方式                  | npm / Homebrew / Go                                        | npm                           |
| 平台                    | macOS / Linux / Windows                                    | macOS / Linux / Windows (WSL) |
| TUI 界面                | 有（Go 原生 TUI）                                               | 有（React Ink 渲染）               |
| LSP 集成                | 有                                                          | 无                             |
| Git 工作流               | 自动 commit                                                  | 自动 commit                     |
| Agent / Sub-agent     | 有                                                          | 有                             |
| MCP 协议                | 支持                                                         | 支持                            |
| CLAUDE.md / AGENTS.md | ✅                                                          | ✅                             |

### 安装 OpenCode

```powershell
# npm 安装（推荐）
npm install -g opencode-ai

# 验证
opencode --version

# 配置 provider（以 Anthropic 为例）
opencode config set provider anthropic
opencode config set ANTHROPIC_API_KEY your-key-here

# 或者使用内置免费模型（零配置）
opencode
```

快速上手：

```bash
# 进入项目目录
cd your-project

# 启动 TUI 交互
opencode

# 一次性任务
opencode run "把这个 CSV 文件转换成 JSON 格式"
```

### 安装 Claude Code（仅 Windows 用户需操作，其余平台见附录）

**前置条件**：需先安装 Node.js 18+

```powershell
# 1. 安装 Node.js（如尚未安装）
#    从 https://nodejs.org 下载 LTS 版本，双击安装
#    验证：node --version

# 2. 全局安装 Claude Code
npm install -g @anthropic-ai/claude-code

# 3. 验证安装
claude --version

# 4. 登录认证（需要 Anthropic API Key 或 Claude Pro 订阅）
claude auth login
```

#### 免登录使用第三方模型

Claude Code 默认连 Anthropic，但可以通过环境变量指向任意兼容的 API 提供商：

```bash
# 设置自定义 API 地址和密钥（以 OpenRouter 为例）
export ANTHROPIC_BASE_URL=https://openrouter.ai/api/v1
export ANTHROPIC_API_KEY=sk-your-key-here

# 启动后会自动使用第三方模型
claude

# 也可以用社区工具 claude-code-router 实现更灵活的路由
# npm install -g @musistudio/claude-code-router
# ccr code
```

这样即使没有 Claude 账号，也能用 Claude Code 的界面调用 DeepSeek、Gemini、本地 Ollama 等模型。

快速上手：

```bash
# 进入项目目录
cd your-project

# 启动交互模式
claude

# 或者一次性任务
claude "分析这个目录的结构，用树形图展示"
```

### 选择建议

- **选 OpenCode 如果**：你是新手——它提供免费内置模型，支持的模型也比 Claude Code 多得多（75+）
- **选 Claude Code 如果**：你是有经验的用户，已经是 Claude Code 用户，或知道如何配置第三方模型

两者不冲突，同一台机器上可以并存，根据任务切换。

---

## Part 4：熟悉 CLI 工具（演示时间续）

### 典型场景

#### 场景 1：写探索报告

```
你有一个数据集，想快速生成一份探索性分析报告。

→ 对 Claude Code / OpenCode 说：
"读取这个 sales.csv，做探索性数据分析：
统计行数列数、缺失值、分布摘要，
把分析结果写成一篇 markdown 报告，像本文一样"
```

#### 场景 2：写 HTML 工具 / CLI 工具

```
→ "帮我写一个 HTML 页面，用来展示销售数据的趋势图，
数据可以从粘贴的 CSV 导入，用 Chart.js 渲染"
```

#### 场景 3：数据处理

```
→ "把./raw_data 下所有 JSON 文件合并，
过滤掉 status=inactive 的记录，
按日期排序，输出为一个 CSV"
```

#### 场景 4：生成交付物（xlsx / pdf / pptx）

```
→ "把这份数据生成一个 Excel 报表，
包含汇总 sheet 和明细 sheet，
再用 Python PPTX 生成一份摘要 PPT"
```

### 实用技巧

| 需求   | 提示词示例                                 |
| ---- | ------------------------------------- |
| 解释命令 | `"解释一下这个命令是干什么的：ls -la \| grep .csv"` |
| 安全确认 | `"这个 rm 命令会删除哪些文件？安全吗？"`              |
| 逐步执行 | `"一步一步来，每步之前问我确认"`                    |
| 保存对话 | `"把刚才的分析过程保存到 analysis_log.md"`       |
| 导出结果 | `"把统计结果导出为 Excel 格式"`                 |

### CLI 安全须知

1. **AI 不是万能的**：检查 AI 生成的命令再执行
2. **先测试再批量**：先用 `--dry-run` 或用小样本测试
3. **不要暴露密钥**：不要把 API Key 写在命令里
4. **用好 .gitignore**：确保敏感文件不被提交
5. **权限意识**：了解 `rm`、`sudo` 等危险命令

---

## 附录

### 资源链接

- [Claude Code 文档](https://docs.anthropic.com/en/docs/claude-code/overview)
- [OpenCode 官网](https://opencode.ai)
- [OpenCode 文档](https://opencode.ai/docs)
- [Warp 终端](https://www.warp.dev)
- [Warp 文档](https://docs.warp.dev)

### 安装命令速查

```powershell
# Warp（Windows）
winget install Warp.Warp

# Claude Code（需要先安装 Node.js 18+）
npm install -g @anthropic-ai/claude-code

# OpenCode
npm install -g opencode-ai
```

### 术语速查

| 术语       | 说明                                |
| -------- | --------------------------------- |
| CLI      | Command Line Interface，命令行界面      |
| Terminal | 终端模拟器，CLI 的"窗口"                   |
| Shell    | 命令解释器（bash、zsh、PowerShell）        |
| AI Agent | 能自主理解、规划、执行任务的 AI 程序              |
| MCP      | Model Context Protocol，AI 工具的标准协议 |
| TUI      | Terminal User Interface，终端交互界面    |

---

> **下一步**：确认本报告内容无误后，将使用 frontend-slides 技能生成 HTML 演示文稿。
