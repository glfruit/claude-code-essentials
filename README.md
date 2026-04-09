# Claude Code Essentials

从 [awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) 中精选的高质量 Claude Code 资源。去掉了水分，只留实用的。

原仓库号称 176+ plugins、135 agents、35 skills，但实际上大量 plugin 只有空壳 markdown，marketplace.json 格式都写错了装不上。这个仓库是筛过之后的精华。

## 内容

| 目录 | 数量 | 说明 |
|------|------|------|
| `agents/` | 53 | 角色化 agent prompt，可直接用作 subagent |
| `skills/` | 21 | 技术知识文档，参考学习用 |
| `hooks/` | 13 脚本 | Claude Code hooks，可直接配置使用 |
| `rules/` | 15 | 编码规范，可放入 `.claude/rules/` |

## Agents

每个 agent 是一个带 YAML frontmatter 的 markdown 文件，定义了角色、可用工具、推荐模型和详细工作流程。

**core-development** (13): fullstack-engineer, frontend-architect, backend-developer, api-designer, graphql-architect, microservices-architect, monorepo-architect, mobile-developer, electron-developer, event-driven-architect, api-gateway-engineer, ui-designer, websocket-engineer

**developer-experience** (6): mcp-developer, refactoring-specialist, documentation-engineer, legacy-modernizer, build-engineer, tooling-engineer

**infrastructure** (7): devops-engineer, deployment-engineer, security-engineer, kubernetes-specialist, terraform-engineer, sre-engineer, cloud-architect

**orchestration** (8): multi-agent-coordinator, task-coordinator, workflow-director, context-manager, error-coordinator, performance-monitor, knowledge-synthesizer, agent-installer

**quality-assurance** (5): code-reviewer, security-auditor, performance-engineer, test-architect, penetration-tester

**data-ai** (7): ai-engineer, llm-architect, mlops-engineer, prompt-engineer, vector-database-engineer, data-engineer, ml-engineer

**language-experts** (7): python-engineer, golang-developer, rust-systems, react-specialist, nextjs-developer, java-architect, kotlin-specialist

## Skills

技术知识文档，覆盖具体模式和最佳实践：

tdd-mastery, llm-integration, mcp-development, prompt-engineering, python-best-practices, react-patterns, typescript-advanced, testing-strategies, security-hardening, docker-best-practices, kubernetes-operations, database-optimization, ci-cd-pipelines, api-design-patterns, git-advanced, golang-idioms, nextjs-mastery, authentication-patterns, performance-optimization, microservices-design, redis-patterns

## Hooks

可配合 Claude Code hooks 系统直接使用的脚本：

| 脚本 | 触发时机 | 功能 |
|------|----------|------|
| `secret-scanner.js` | PreToolUse (Write/Edit) | 写文件前扫描密钥泄露 |
| `auto-test.js` | PostToolUse (Write/Edit) | 编辑后自动跑相关测试 |
| `context-loader.js` | SessionStart | 加载项目上下文（git 状态、项目类型） |
| `commit-guard.js` | PreToolUse (Bash) | 校验 conventional commit 格式 |
| `session-start.js` | SessionStart | 加载上下文和检测包管理器 |
| `session-end.js` | SessionEnd | 保存会话状态 |
| `pre-compact.js` | PreCompact | 压缩前保存重要上下文 |
| `pre-push-check.js` | PreToolUse (Bash) | push 前检查分支和远程 |
| `stop-check.js` | Stop | 提醒跑测试 |
| `prompt-check.js` | UserPromptSubmit | 检测模糊 prompt 建议澄清 |
| `learning-log.js` | SessionEnd | 保存会话学到的东西 |
| `suggest-compact.js` | PostToolUse (Bash) | 编辑次数多时建议压缩 |
| `lint-fix.js` | PostToolUse (Write/Edit) | 自动修复 lint 问题 |

## Rules

编码规范文档，可直接放入项目的 `.claude/rules/` 目录：

security, code-review, testing, performance, api-design, error-handling, database, git-workflow, naming, coding-style, documentation, monitoring, dependency-management, accessibility, agents

## 使用方式

```bash
# 克隆到本地
git clone https://github.com/glfruit/claude-code-essentials.git

# 复制 agents 到项目
cp -r agents/core-development/fullstack-engineer.md /your-project/.claude/agents/

# 复制 rules
cp rules/security.md /your-project/.claude/rules/

# 配置 hooks — 在 .claude/settings.json 中添加 hooks 配置
# 参考 hooks/hooks.json 中的配置格式
```

## 致谢

内容来源于 [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit)，Apache-2.0 许可。
