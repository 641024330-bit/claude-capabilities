# 全部可用 Skills（技能）

> Skills 是 Claude Code 的可插拔能力模块，按需加载。
> 使用方式: `/skill-name` 或由 AI 根据上下文自动触发。

## 📦 Skills 完整列表

### 开发与编码

| Skill | 说明 | 触发场景 |
|-------|------|---------|
| `test-driven-development` | TDD 工作流 | 实现功能或修复前先写测试 |
| `systematic-debugging` | 系统化调试 | 遇到 bug、测试失败或意外行为 |
| `simplify` | 代码质量审查+优化 | 审查改动的代码 |
| `review` | PR 审查 | 审查 Pull Request |
| `security-review` | 安全审查 | 需要安全审计时 |
| `init` | 初始化 CLAUDE.md | 项目初始化时 |
| `ai-slop-cleaner` | 清理 AI 生成的垃圾代码 | 删除优先、回归安全 |
| `prompt-optimizer` | Prompt 优化 | 需要优化提示词时 |

### Claude API / SDK

| Skill | 说明 | 触发场景 |
|-------|------|---------|
| `claude-api` | Claude API 应用构建 | 使用 anthropic SDK 的项目 |
| `update-config` | 配置 settings.json | 修改钩子/权限/环境变量 |
| `keybindings-help` | 键盘快捷键绑定 | 自定义快捷键 |

### 视频与多媒体

| Skill | 说明 |
|-------|------|
| `jianying-editor` | 剪映 (JianYing) AI 自动化剪辑 API |
| `jianying-video-gen` | 使用 Seedance 2.0 模型生成 AI 视频 |

### 研究与写作

| Skill | 说明 |
|-------|------|
| `academic-researcher` | 学术研究助手，文献综述、论文分析 |
| `andrej-karpathy-perspective` | Karpathy 思维框架（AI 技术分析） |

### 测试与质量

| Skill | 说明 |
|-------|------|
| `ultraqa` | QA 循环：测试→验证→修复→重复 |
| `verify` | 验证代码改动是否正常工作 |
| `visual-verdict` | 视觉 QA 对比判定 |
| `using-superpowers` | 高级能力使用指导 |

### 其他

| Skill | 说明 |
|-------|------|
| `deep-interview` | 苏格拉底式提问，将模糊需求转为可行需求 |
| `loop` | 定时循环执行任务 |
| `claude-hud-statusline` | 终端 HUD 状态栏 |
| `ralplan` | 共识规划入口 |
| `skill-creator` | 创建/修改/优化 Skill |
| `run` | 启动项目应用 |
| `fewer-permission-prompts` | 减少权限提示 |
| `claude-code-guide` | Claude Code 使用指南 |

## 🆕 如何创建新 Skill

```bash
# 通过 /skill-creator 命令
/skill-creator "创建一个帮我自动化部署的 skill"
```
