# 系统配置与环境

## 💻 操作系统

| 项目 | 值 |
|------|-----|
| OS | Windows 11 Pro |
| Build | 26200 |
| Shell | Git Bash (Unix-style) |
| 主目录 | C:\Users\user |

## 🔧 Claude Code 配置

| 配置 | 值 |
|------|-----|
| 后端 API | DeepSeek (via ANTHROPIC_BASE_URL) |
| 主模型 | `deepseek-v4-flash` |
| 子代理模型 | `deepseek-v4-flash` |
| Effort | `max` |
| Base URL | `https://api.deepseek.com/anthropic` |

## ⚙️ 开发工具

| 工具 | 版本 | 路径 |
|------|------|------|
| Git | 2.54.0.windows.1 | 系统 PATH |
| Node.js | v20.18.0 | `E:\workspace\千帆迁移_2026-05-01\node-v20.18.0-win-x64\node.exe` |
| Python | 3.12 | ComfyUI venv |
| gh | 2.8.9 | npm 安装（非官方CLI） |

## 🔌 Git 配置

- Credential Helper: `manager`（Windows 凭据管理器）
- Gitee Provider: generic
- GitHub 账号: `641024330-bit`

## 📂 目录结构

```
C:\Users\user\
├── CLAUDE.md              # 项目级全局指令
├── .claude/               # Claude Code 配置
│   ├── projects/
│   │   └── C--Users-user/
│   │       └── memory/    # 记忆系统
│   │           ├── MEMORY.md
│   │           ├── user_profile.md
│   │           ├── project_mobile_automation.md
│   │           ├── feedback_no_confirm.md
│   │           ├── no_permission_prompts.md
│   │           └── no_c_drive.md
│   ├── settings.json
│   └── scheduled_tasks.json
│
E:\workspace\              # 主工作目录
├── ComfyUI/               # AI 绘图/视频
├── 千帆迁移_2026-05-01/   # 视频审核系统
├── 视频审核工具/           # 视频审核（增强版）
├── 多平台发布工具-Windows/ # 多平台发布
├── 抽奖系统/              # GitHub 仓库
├── 抽矿系统/
├── 视频/                  # 视频素材
├── AI视频/                # AI 视频生成
├── video_work/            # 视频工作文件
├── videocut-skills/       # 剪辑技能
├── Claude学习/            # 学习资料
└── Claude知识库/          # ← 本文档所在仓库
```

## 🧠 记忆系统

记忆文件位于: `C:\Users\user\.claude\projects\C--Users-user\memory\`

| 文件 | 说明 |
|------|------|
| MEMORY.md | 索引 |
| user_profile.md | 用户信息（杰米哥，中文沟通） |
| feedback_no_confirm.md | 直接干不确认 |
| no_permission_prompts.md | 不要权限弹窗 |
| no_c_drive.md | 所有文件放 E 盘 |
| project_mobile_automation.md | 手机自动化项目 |

## 🛠️ MCP 服务器

| 服务器 | 说明 | 工具数 |
|--------|------|--------|
| mcp-video | 视频编辑全套工具 | ~91 |
