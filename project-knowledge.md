# 项目知识索引

> 用户本地项目的快速参考

## 📁 千帆迁移（视频审核系统）

| 项目 | 详情 |
|------|------|
| 路径 | `E:\workspace\千帆迁移_2026-05-01\` |
| 技术栈 | Node.js + Playwright |
| 用途 | 自动化审核飞书多维表格中的抖音视频链接 |
| 运行 | `node-v20.18.0-win-x64/node.exe audit_stable.js "<URL>"` |
| 并发 | 固定5并发，动态2~8范围 |

**核心脚本：**
- `audit_stable.js` — 稳定版（5并发）
- `audit_dynamic.js` — 动态并发版
- `monitor_audit.js` — 实时监控
- `video_audit_final.js` — 原始版

**审核规则：** 只检查视频链接问题，跳过已标注"自查确认"的记录

## 📁 多平台发布工具

| 项目 | 详情 |
|------|------|
| 路径 | `E:\workspace\多平台发布工具-Windows\` |
| 技术栈 | Python + Playwright + FastAPI |
| 用途 | 自动发布内容到 26 个平台 |
| Web 端口 | localhost:8888 |
| 启动 | `双击 启动工具.bat` |

**平台适配：**
- contenteditable：简书、知乎、微博
- quill：B站、头条号
- codemirror：CSDN
- ueditor：百家号、搜狐号
- textarea：豆瓣、百度知道
- draftjs：知乎

## 📁 视频审核工具（增强版）

| 项目 | 详情 |
|------|------|
| 路径 | `E:\workspace\视频审核工具\` |
| 技术栈 | Node.js + Playwright + axios |
| 架构 | 模块化（config-loader / feishu-api / video-checker）|

**架构文件：**
- `config.json` — 飞书配置 + 并发策略 + 平台检测规则
- `lib/config-loader.js` — 配置加载验证
- `lib/feishu-api.js` — 飞书 API 客户端
- `scripts/feishu-reader.js` — 读表格
- `scripts/feishu-writer.js` — 写表格
- `scripts/video-checker.js` — Playwright 视频检查

**并发策略（动态调整）：**
- 初始 4，范围 2~8
- 每 5s 根据内存和响应时间调整
- 内存 < 50% 且响应 < 3s → 提高
- 内存 > 70% 或响应 > 8s → 降低

## 📁 ComfyUI（AI 绘图/视频）

| 项目 | 详情 |
|------|------|
| 路径 | `E:\workspace\ComfyUI\` |
| 技术栈 | Python + PyTorch + CUDA |
| GPU | RTX 3070 (4GB) |
| Venv | `venv/` (Python 3.12 + PyTorch 2.6 + CUDA 12.4) |

**已安装插件：**
- VideoHelperSuite — 视频 I/O
- AnimateDiff-Evolved — 视频生成
- WAS-Node-Suite — 220+ 通用节点

## 📁 其他项目

| 项目 | 路径 | 说明 |
|------|------|------|
| 抽奖系统 | `E:\workspace\抽奖系统\` | GitHub: `641024330-bit/lottery-system` |
| 抽矿系统 | `E:\workspace\抽矿系统\` | — |
| 视频 | `E:\workspace\视频\` | 视频素材 |
| AI视频 | `E:\workspace\AI视频\` | AI 生成视频 |
| video_work | `E:\workspace\video_work\` | 视频工作文件 |
| videocut-skills | `E:\workspace\videocut-skills\` | GitHub: `Ceeon/videocut-skills` |
| Claude学习 | `E:\workspace\Claude学习\` | 学习资料 |
