# OpenCode & Claude Code 安装指南

> 对比两款终端 AI 编码助手的安装方式、前置依赖、平台支持及初始化配置。
>
> 数据来源（2026-06 抓取）：
> - OpenCode: opencode.ai/docs
> - Claude Code: code.claude.com/docs / docs.anthropic.com

---

## 一、安装方式对比总览

| 维度 | OpenCode | Claude Code |
|------|----------|-------------|
| **许可证** | 开源（MIT） | 闭源（Proprietary） |
| **开发语言** | Go | TypeScript |
| **安装包大小** | ~30-50MB（单二进制） | ~50-80MB（npm 包 + 二进制） |
| **是否需要 Node.js** | 否（推荐安装方式不需要） | 否（原生安装方式不需要） |
| **是否需要 Git** | 否 | **是**（Windows 必须） |
| **是否需要付费订阅** | 否（自带免费 Zen 模型，仅 API 按量付费） | 可选（可用 Anthropic 订阅，也可用第三方 API） |
| **自动更新** | 是 | 是 |
| **Docker 支持** | 是 | 否 |

---

## 二、OpenCode 安装

### 2.1 前置要求

- 现代终端模拟器（WezTerm / Alacritty / Ghostty / Kitty 等）
- LLM 提供商的 API Key（或使用 OpenCode Zen 免费模型）

### 2.2 推荐方式：一键安装脚本（全平台）

```bash
curl -fsSL https://opencode.ai/install | bash
```

安装脚本自动检测系统架构（Linux/macOS/Windows），下载对应 `tar.gz` 包到 `~/.opencode/bin/`，自动添加到 PATH。

验证安装：

```bash
opencode -v
```

### 2.3 包管理器安装

#### macOS（Homebrew）

```bash
brew install anomalyco/tap/opencode
```

> 官方 Tap 更新最快；`brew install opencode` 由 Homebrew 维护，更新较慢。

#### Linux

| 发行版 | 命令 |
|--------|------|
| Arch Linux（稳定） | `sudo pacman -S opencode` |
| Arch Linux（AUR） | `paru -S opencode-bin` |
| 其他 | 使用一键安装脚本 |

#### Windows

| 方式 | 命令 |
|------|------|
| **WSL（推荐）** | WSL 内运行一键安装脚本 |
| Chocolatey | `choco install opencode` |
| Scoop | `scoop install opencode` |
| NPM | `npm install -g opencode-ai` |
| Mise | `mise use -g github:anomalyco/opencode` |

### 2.4 Node.js 包安装

```bash
npm install -g opencode-ai     # npm
bun install -g opencode-ai     # Bun
pnpm install -g opencode-ai    # pnpm
yarn global add opencode-ai    # Yarn
```

### 2.5 Docker 安装

```bash
docker run -it --rm ghcr.io/anomalyco/opencode
```

### 2.6 安装后目录结构

```
~/.opencode/
  bin/opencode        # 主二进制
~/.config/opencode/   # 配置文件
  opencode.json       # 主配置
  commands/           # 自定义命令
  skills/             # 自定义技能
  plugins/            # 插件
~/.local/share/opencode/  # 会话数据（SQLite）
```

### 2.7 配置提供商

```bash
opencode
# 然后在 TUI 内运行 /connect 选择提供商
/connect
```

支持 75+ 提供商：OpenCode Zen（免费内置）、Anthropic、OpenAI、Google Gemini、Ollama（本地）、LM Studio（本地）等。

---

## 三、Claude Code 安装

### 3.1 前置要求

- **认证方式（二选一）**：
  - Anthropic 订阅：Pro（$20/月）、Max（$100-200/月）、Team 或 Enterprise
  - 第三方模型 API：通过 OpenRouter 等提供商使用非 Anthropic 模型
- **Windows 用户**：必须安装 Git for Windows（默认勾选"Add Git to PATH"）
- 推荐：Node.js 18+（仅 npm 安装方式需要）

### 3.2 推荐方式（Windows）：原生 PowerShell 安装

```powershell
irm https://claude.ai/install.ps1 | iex
```

> 无需 Node.js，后台自动更新。安装到 `C:\Users\<用户名>\.local\bin\`，**安装后需关闭并重新打开终端**以使 PATH 生效。

验证安装：

```bash
claude --version
```

### 3.3 推荐方式（macOS/Linux）：一键安装脚本

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

或使用 npm：

```bash
npm install -g @anthropic-ai/claude-code
```

### 3.4 包管理器安装

#### macOS

```bash
brew install claude-code
```

#### macOS（桌面 App）

从 [claude.ai/download](https://claude.ai/download) 下载 macOS PKG，拖动到 Applications 目录。桌面 App 内自带 Code 标签页。

#### Windows（桌面 App）

从 [claude.ai/download](https://claude.ai/download) 下载 Windows 安装包运行。桌面 App 内自带 Code 标签页。

> Linux 不支持桌面 App，仅可用 CLI。

### 3.5 安装后目录结构

```
~/.claude/
  settings.json         # 项目权限 / 工具 / Hook 配置
  credentials.json      # 认证凭据（权限 600）
  commands/             # 自定义命令
  skills/               # 技能
  hooks/                # 事件钩子
~/.local/bin/claude     # 主二进制（Windows: ~\.local\bin\claude.exe）
~/.claude/plugins/      # 插件
```

### 3.6 认证登录

**方式一：Anthropic 账号登录（默认）**

```bash
claude auth
```

浏览器打开 [console.anthropic.com](https://console.anthropic.com)，登录后授权，返回终端粘贴一次性代码。凭据存储在 `~/.claude/credentials.json`。

**方式二：第三方模型 API（如 OpenRouter）**

Claude Code 通过环境变量将 API 请求路由到第三方提供商，无需 Anthropic 订阅。核心原理是修改 `ANTHROPIC_BASE_URL` 指向第三方兼容端点。

以 **OpenRouter** 为例，配置方式如下：

**通过 shell 配置文件（推荐）：**

```bash
# ~/.zshrc 或 ~/.bashrc
export OPENROUTER_API_KEY="sk-or-v1-xxxxx"
export ANTHROPIC_BASE_URL="https://openrouter.ai/api"
export ANTHROPIC_AUTH_TOKEN="$OPENROUTER_API_KEY"
export ANTHROPIC_API_KEY=""          # 必须显式置空，防止冲突
```

**通过项目 settings 文件：**

在项目根目录创建 `.claude/settings.local.json`（不会提交到 Git）：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
    "ANTHROPIC_AUTH_TOKEN": "sk-or-v1-xxxxx",
    "ANTHROPIC_API_KEY": ""
  }
}
```

**指定第三方模型：**

Claude Code 按角色使用不同模型，可通过环境变量分别指定：

```bash
export ANTHROPIC_DEFAULT_OPUS_MODEL="openai/gpt-4o"
export ANTHROPIC_DEFAULT_SONNET_MODEL="openai/gpt-4o"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="openai/gpt-4o-mini"
export CLAUDE_CODE_SUBAGENT_MODEL="openai/gpt-4o"
```

| 变量 | 作用 |
|------|------|
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | 复杂推理任务（架构分析、大规模重构） |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | 通用编码任务（默认） |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | 快速补齐任务 |
| `CLAUDE_CODE_SUBAGENT_MODEL` | 子代理使用的模型 |

> **注意**：如果之前已用 Anthropic 账号登录过，需先在会话中执行 `/logout` 清除缓存，否则会因凭证冲突导致模型不可用错误。可通过 `/status` 命令验证当前路由状态。

**支持第三方模型的常见提供商：**

| 提供商 | Base URL |
|--------|----------|
| OpenRouter | `https://openrouter.ai/api` |
| 自定义 Anthropic 兼容代理 | 自部署端点 |

验证认证：

```bash
claude "What model am I using?"
```

---

## 四、平台支持对比

| 平台 | OpenCode | Claude Code |
|------|----------|-------------|
| **macOS（Intel）** | ✅ | ✅ |
| **macOS（Apple Silicon）** | ✅ | ✅ |
| **Linux（x86_64）** | ✅ | ✅ |
| **Linux（arm64）** | ✅ | ✅ |
| **Windows（原生）** | ✅（WSL 推荐） | ✅（PowerShell 安装） |
| **Windows（WSL2）** | ✅ | ✅ |
| **Docker** | ✅ `ghcr.io/anomalyco/opencode` | ❌ |

---

## 五、项目初始化对比

安装并进入项目目录后的初始化步骤：

| 步骤 | OpenCode | Claude Code |
|------|----------|-------------|
| 启动 | `opencode` | `claude` |
| 初始化项目 | `/init` → 生成 `AGENTS.md` | `/init` → 生成 `CLAUDE.md` |
| 配置提供商 | `/connect` 选择提供商并粘贴 API Key | `claude auth` 浏览器登录 |
| 规则文件 | `AGENTS.md`（项目根目录） | `CLAUDE.md`（项目根目录） |
| 查看帮助 | `/help` | `/help` |

---

## 六、常见问题

### 6.1 OpenCode

| 问题 | 解决 |
|------|------|
| `command not found` | 添加 `export PATH="$HOME/.opencode/bin:$PATH"` 到 shell 配置 |
| API Key 不识别 | 检查是否已在 `/connect` 中正确配置 |
| LSP 未启动 | 确认 language server binary 在 PATH 中 |
| 重置全部数据 | `rm -rf ~/.local/share/opencode/`（不影响配置文件） |

### 6.2 Claude Code

| 问题 | 解决 |
|------|------|
| `command not found` | 检查 `~/.local/bin` 是否在 PATH 中；Windows 需重开终端 |
| `npm install` 权限错误 | 配置 npm 前缀到用户目录：`npm config set prefix ~/.npm-global` |
| Git 未找到 | 安装 Git for Windows 并确保勾选"Add Git to PATH" |
| 认证失败 | 重新运行 `claude auth` |

---

## 七、总结

| 需求 | 推荐 |
|------|------|
| 开源免费、多提供商 | **OpenCode** — 单二进制安装，自带免费 Zen 模型，支持 75+ 提供商 |
| 深度 Anthropic 集成 | **Claude Code** — 官方 CLI，也支持第三方模型 API（如 OpenRouter） |
| Windows 原生体验 | **Claude Code** — 原生 PowerShell 安装器，无需 WSL |
| macOS 用户 | 两者均可，OpenCode 推荐 Homebrew Tap，Claude Code 推荐桌面 App |
| Docker/CI 环境 | **OpenCode** — 官方 Docker 镜像，开箱即用 |
| 离线/本地模型 | **OpenCode** — 支持 Ollama、LM Studio 本地部署 |
| 快速上手 | 两者均可在 **1-2 分钟** 内完成安装 + 认证 |
