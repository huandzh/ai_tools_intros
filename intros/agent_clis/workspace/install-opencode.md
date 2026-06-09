# 安装 OpenCode — 演讲补充 Deck

## 概述

面向 Windows 用户的 OpenCode 安装指南。配合现场演示使用，3 步完成安装到运行。

**前置条件**：Windows 10+，管理员权限

---

## Step 1: 安装前置软件

打开管理员模式 PowerShell：
- Win + S → 输入 `powershell`
- 右键 → 以管理员身份运行

```powershell
winget source remove winget
winget source add winget https://mirrors.ustc.edu.cn/winget-source
winget source update
winget install OpenJS.NodeJS
Set-ExecutionPolicy RemoteSigned
```

安装 Node.js（包含 npm），安装完成后重启终端。

---

## Step 2: 安装 OpenCode

管理员 PowerShell（或普通用户模式）：

```powershell
npm i -g opencode-ai@latest
```

等待安装完成。验证安装：

```powershell
opencode --version
```

---

## Step 3: 运行 OpenCode

进入工作目录：

```powershell
cd G:\Sandbox
```

如果路径包含空格，用引号括起来：

```powershell
cd "G:\My Projects\test"
```

启动 OpenCode：

```powershell
opencode
```

---

## 注意事项

- **管理员权限**：winget 安装 Node.js 需要管理员 PowerShell
- **npm 全局安装**：`-g` 参数将 OpenCode 安装到系统 PATH
- **首次运行**：OpenCode 会自动初始化配置文件
- **工作目录**：建议在项目目录中启动 OpenCode

---

## 参考链接

- OpenCode 官网：https://opencode.ai
- Node.js 下载：https://nodejs.org
- Winget 文档：https://learn.microsoft.com/windows/package-manager/winget/
