# 并行 Agent 会话：同一仓库跑多个独立会话

## 问题

一个仓库只能 checkout 一个分支。如果两个 agent 会话同时修改同一份文件，会互相覆盖、冲突不断。

## 解决方案：git worktree

`git worktree` 是 git 原生功能，让你把同一个仓库的不同分支 checkout 到**独立的目录**中。每个 worktree 有自己的文件系统和分支，互不干扰。

```powershell
# 为每个任务创建独立的 worktree
git worktree add ../project-task-a -b feat/task-a
git worktree add ../project-task-b -b fix/task-b

# 查看所有 worktree
git worktree list

# 完成后移除
git worktree remove ../project-task-a
```

## 各工具的支持方式

| 工具 | 并行会话方式 |
|------|------------|
| **Claude Code** | 原生 `--worktree` / `-w` 标志：`claude -w task-name`，自动创建/清理 worktree |
| **OpenCode** | 无原生 worktree 标志。手动 `git worktree add` 后进入目录运行 `opencode` |
| 纯终端 | 开 N 个终端/标签页，各进一个 worktree 目录，分别启动 agent |

## 第三方管理工具

| 工具 | 说明 | 链接 |
|------|------|------|
| **Baton** | GUI 工具，自动化 worktree 创建 + 会话监控 + diff 审查 | getbaton.dev |
| **Shep** | 开源仪表盘，同时管理多个 agent（Claude Code / OpenCode / Cursor 等），prompt → PR 全自动 | shep.bot |
| **ccswitch** | Go CLI，集中管理 worktree 会话 | github.com/ksred/ccswitch |
| **opencode-parallel** | 专为 OpenCode 设计的并行 TUI 包装器，自动分解任务并发执行 | github.com/pkanellidis/opencode-parallel |

## 最佳实践

- 任务之间**不修改同一文件**时最适合并行（一个修 bug，一个加文档，一个重构）
- 若必须改同一文件，串行执行或手动合并冲突
- Claude Code 的 `-w` 会在退出时询问是否保留 worktree，省去手动清理
