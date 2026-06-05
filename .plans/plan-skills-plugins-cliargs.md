# 计划：Claude Code vs OpenCode 对比 — Skills / Plugins / CLI Args

## 目标

编写对比文档（输出文件待定），全面比较 Claude Code 和 OpenCode 在以下三个维度的异同：

1. **Skills（技能）** — 定义、加载机制、权限控制
2. **Plugins / 自定义工具** — 插件生态、SDK、扩展方式
3. **CLI Args（命令行参数）** — 启动参数、模式、环境变量

现有 `.plans/compare-claude-code-opencode.md` 已覆盖斜杠命令对比，本计划聚焦上述三个新维度，产出独立文档。

输出文件：`G:\Sandbox\qcode_testing\compare-claude-code-opencode-ext.md`

> also schedule report filename and path >(close)

## 步骤

### 1. 调研数据收集

**安全规则：**

- 每次 fetch/websearch 检查返回有效性，失败自动走 fallback 链路
- 不允许静默失败

**来源：**

| 维度       | Claude Code                           | OpenCode                            |
| -------- | ------------------------------------- | ----------------------------------- |
| Skills   | code.claude.com/docs/en/skills        | opencode.ai/docs/skills             |
| Plugins  | code.claude.com/docs/en/plugins       | opencode.ai/docs/custom-tools + SDK |
| CLI Args | code.claude.com/docs/en/cli-reference | opencode.ai/docs/cli                |

备选来源：blakecrosley.com、opentools.ai、GitHub README

### 2. 文档结构

计划用中文撰写，每个维度单独成章：

**（一）Skills 对比**

> also mention how to write skill, e.g. in claude code there is a skill for writing skill >(close)

- Skills 定义方式（SKILL.md frontmatter、YAML 字段）
- 如何编写 Skill：Claude Code 的 `/run-skill-generator` 自动生成 + 手动 `.claude/skills/`；OpenCode 手动 `.opencode/skills/`
- 发现路径与加载机制（始终加载 vs 按需加载 skill tool）
- 权限控制（allow/deny/ask）
- 捆绑 Skills 列表对比

**（二）Plugins / 自定义工具对比**

> use frontend-design plugin as one of the example >(close)

- 插件架构对比（以 `frontend-design` 插件为实例）
- SDK 支持情况
- 自定义工具定义方式
- 生态规模

**（三）CLI Args 对比**

> make sure include how to resume sessions >(close)

- 启动命令与模式（交互式、Print 模式、CI 模式）
- 会话管理参数（continue/resume/session-id 三种恢复方式对比）
- 工具权限参数
- 模型选择参数
- 输出格式控制
- 环境变量

**（四）总结**

- 各自优劣势
- 适用场景建议

### 3. 交付物

- 输出文件：`G:\Sandbox\qcode_testing\compare-claude-code-opencode-ext.md`
- 格式：标准 Markdown，中文
- 标注数据来源和抓取时间
