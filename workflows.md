# 工作流与最佳实践

## 🏗️ 核心工作流

### 1. 视频剪辑工作流
```
输入素材 → video_info(分析) → video_trim(裁剪) → 
video_merge(合并+转场) → video_add_text(标题) → 
video_add_audio(配乐) → video_normalize_audio(音量标准化) → 
video_export(导出)
```

### 2. AI 视频分析
```
video_analyze(综合分析) → 获取转录+场景+质量报告 →
根据需要 video_ai_remove_silence 或 video_ai_color_grade
```

### 3. 多平台发布（Python + Playwright）
```
登录平台 → 导入文章 → 勾选目标平台 → 
--dry-run 干跑测试 → 正式发布
```
覆盖 26 个平台：知乎、CSDN、百家号、头条号、B站、简书、微博、豆瓣等

### 4. 飞书表格审核
```
配置飞书 API（App ID/Secret/Token）→ 
读取多维表格 → Playwright 检查抖音链接 → 
写入审核结果 → 飞书 Webhook 通知
```

### 5. 视频去背景
```
hyperframes_remove_background(input_path) → 获得透明背景视频
```

### 6. 绿幕抠像工作流
```
video_chroma_key(input) → video_shape_mask(可选遮罩) → 
合并到新背景
```

### 7. 字幕制作工作流
```
video_ai_transcribe(语音转文字) → 生成 SRT →
video_subtitles_styled(烧录+样式)
```

### 8. TDD 工作流
```
/test-driven-development → 
先写测试 → 运行失败 → 实现代码 → 运行通过 → 重构
```

### 9. 调试工作流
```
/systematic-debugging → 
复现 bug → 定位根因 → 修复 → 验证
```

### 10. PR 审查工作流
```
/review → 审查 PR → 反馈问题 → 确认修复
```

## 💡 最佳实践

### 文件路径
- 始终使用绝对路径
- Windows 路径：`E:\workspace\...`
- Git Bash 路径：`/e/workspace/...`

### 视频处理
- RTX 3070 4GB 显存 → 低分辨率 + --lowvram
- 优先用 `output_path` 自动生成（避免命名冲突）
- 复杂多步操作用 `video_edit`（JSON 时间线，单次编码）

### 并发控制
- Playwright 自动化控制在 5 并发以内
- 观察内存和响应时间动态调整

### 记忆系统
- 重要用户偏好存 memory
- 项目状态定期更新
- 跨会话上下文保持

### Git 操作
- 创建新 commit 而非 amend
- 不跳过 hooks
- 不 force push 到 main
