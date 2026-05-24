# 视频编辑 MCP 工具集

> 通过 `mcp-video` MCP 服务器提供，共约 91 个工具。
> 所有文件路径需使用绝对路径，output_path 可自动生成。

## 📁 基础操作

### 信息获取
| 工具 | 功能 | 关键参数 |
|------|------|---------|
| `video_info` | 获取基本元数据 | input_path |
| `video_info_detailed` | 获取扩展元数据（含场景、颜色） | input_path |
| `video_read_metadata` | 读取元数据标签 | input_path |

### 裁剪/合并/分割
| 工具 | 功能 |
|------|------|
| `video_trim` | 裁剪视频（start + duration/end） |
| `video_merge` | 合并多个视频（支持转场） |
| `video_crop` | 裁剪画面区域（像素或百分比） |
| `video_split_screen` | 画中画/分屏 |

### 格式转换
| 工具 | 功能 |
|------|------|
| `video_convert` | 格式转换（mp4/webm/gif/mov） |
| `video_export` | 高质量导出 |
| `video_resize` | 调整分辨率/宽高比 |

### 变速/旋转/翻转
| 工具 | 功能 |
|------|------|
| `video_speed` | 变速（快放/慢放） |
| `video_rotate` | 旋转/翻转 |
| `video_reverse` | 倒放 |

## 🎨 特效

| 工具 | 功能 | 关键参数 |
|------|------|---------|
| `video_filter` | 通用滤镜（blur/sharpen/sepia/noir...） | filter_type + params |
| `video_fade` | 淡入淡出 | fade_in/fade_out (秒) |
| `effect_chromatic_aberration` | RGB 色差分离 | intensity, angle |
| `effect_glow` | 辉光/泛光 | intensity, radius, threshold |
| `effect_noise` | 胶片颗粒/数字噪点 | intensity, mode (film/digital/color) |
| `effect_scanlines` | CRT 扫描线 | line_height, opacity, flicker |
| `effect_vignette` | 暗角 | intensity, radius, smoothness |
| `video_chroma_key` | 绿幕抠像 | color, similarity, blend |
| `video_luma_key` | 亮度键控 | threshold |
| `video_shape_mask` | 几何形状遮罩 | shape (circle/rounded_rect/oval) |
| `video_apply_mask` | 图片遮罩 | mask_path, feather |
| `video_stabilize` | 防抖 | smoothing, zooming |

## 🔄 转场

| 工具 | 功能 |
|------|------|
| `transition_glitch` | 故障转场 |
| `transition_morph` | 变形转场 |
| `transition_pixelate` | 像素化转场 |

## 📝 文字与字幕

| 工具 | 功能 | 关键参数 |
|------|------|---------|
| `video_add_text` | 叠加文字（标题/水印） | text, position, size, color |
| `video_text_animated` | 动画文字（fade/slide/typewriter） | animation type |
| `video_subtitles` | 烧录 SRT/VTT 字幕 | subtitle_path |
| `video_subtitles_styled` | 自定义样式字幕 | style 配置 |
| `video_generate_subtitles` | 从文本生成 SRT | entries (time+text) |

## 🔊 音频

| 工具 | 功能 |
|------|------|
| `video_extract_audio` | 提取音频（mp3/aac/wav/ogg/flac） |
| `video_add_audio` | 添加/替换音轨 |
| `video_normalize_audio` | 音频标准化（LUFS） |
| `video_add_generated_audio` | 添加程序化生成音频 |
| `video_audio_waveform` | 提取波形数据 |
| `video_audio_spatial` | 3D 空间音频定位 |
| `audio_synthesize` | 程序化音频合成 |
| `audio_compose` | 多音轨混音 |
| `audio_effects` | 音频效果链 |
| `audio_sequence` | 音频事件序列 |
| `audio_preset` | 预设音效（UI/Ambient/Notification/Data） |

## 🧠 AI 能力

| 工具 | 功能 | 关键参数 |
|------|------|---------|
| `video_analyze` | 综合分析（转录+场景+音频+质量+章节+颜色） | 可选分析模块 |
| `video_ai_transcribe` | Whisper 语音转文字 | model (tiny~turbo) |
| `video_ai_scene_detect` | AI 场景检测 | threshold |
| `video_ai_remove_silence` | 自动去静音 | silence_threshold |
| `video_ai_color_grade` | AI 自动调色 | style, reference_path |
| `video_ai_upscale` | AI 超分辨率 | scale, model |
| `video_ai_stem_separation` | 人声/乐器分离 | model (htdemucs) |
| `video_auto_chapters` | 自动生成章节 | threshold |
| `video_quality_check` | 视觉质量检测 | fail_on_warning |
| `video_design_quality_check` | 设计质量检测 | auto_fix, strict |
| `video_fix_design_issues` | 自动修复设计问题 | — |
| `video_release_checkpoint` | 发布检查点 | min_score, frame_count |

## 🖼️ 图片分析

| 工具 | 功能 |
|------|------|
| `image_extract_colors` | 提取主色调（K-means） |
| `image_generate_palette` | 生成配色方案 |
| `image_analyze_product` | 商品图分析（颜色+AI描述） |

## 📐 布局

| 工具 | 功能 |
|------|------|
| `video_layout_grid` | 网格多视频布局 |
| `video_layout_pip` | 画中画 |
| `video_overlay` | 视频叠加（类似画中画） |

## 🎬 帧操作

| 工具 | 功能 |
|------|------|
| `video_thumbnail` | 提取缩略图 |
| `video_export_frames` | 批量导出帧 |
| `video_storyboard` | 生成故事板 |
| `video_create_from_images` | 图片序列→视频 |
| `video_mograph_count` | 数字计数动画 |
| `video_mograph_progress` | 进度条动画 |

## 🎞️ Hyperframes 项目

| 工具 | 功能 |
|------|------|
| `hyperframes_init` | 脚手架新项目 |
| `hyperframes_info` | 项目元数据 |
| `hyperframes_preview` | 启动预览 |
| `hyperframes_render` | 渲染视频 |
| `hyperframes_still` | 渲染单帧 |
| `hyperframes_capture` | 捕获网页为组件 |
| `hyperframes_catalog` | 浏览组件目录 |
| `hyperframes_add_block` | 安装组件块 |
| `hyperframes_compositions` | 列出合成 |
| `hyperframes_snapshot` | 截图验证 |
| `hyperframes_validate` | 验证项目就绪 |
| `hyperframes_inspect` | 检查布局溢出 |
| `hyperframes_remove_background` | AI 去背景 |
| `hyperframes_transcribe` | 音视频转写 |
| `hyperframes_tts` | 文本转语音 |
| `hyperframes_to_mcpvideo` | 渲染+后期处理一步完成 |
| `hyperframes_doctor` | 环境诊断 |
| `hyperframes_benchmark` | 性能基准测试 |

## 🛠️ 实用工具

| 工具 | 功能 |
|------|------|
| `video_watermark` | 图片水印 |
| `video_batch` | 批量处理 |
| `video_cleanup` | 删除中间文件 |
| `video_compare_quality` | 质量对比（PSNR/SSIM） |
| `video_hls_segment` | HLS 分片 |
| `video_preview` | 快速低分辨率预览 |
| `video_write_metadata` | 写入元数据标签 |
| `video_project_create` | 脚手架视频项目 |
| `video_template_preview` | 模板预览 |
| `video_repurpose` | 多平台适配打包 |
| `video_repurpose_plan` | 适配方案规划 |

## 🎵 独立音频工具

| 工具 | 功能 |
|------|------|
| `audio_synthesize` | 波形合成（sine/square/saw/triangle/noise） |
| `audio_compose` | 多轨混音 |
| `audio_effects` | 效果链（lowpass/reverb/normalize/fade） |
| `audio_preset` | 预设音效（UI/Ambient/Notification/Data） |
| `audio_sequence` | 时序音频事件合成 |

## 🔍 辅助工具

| 工具 | 功能 |
|------|------|
| `search_tools` | 按关键词搜索工具 |
| `shot_prompt_render` | 故事板镜头→提示词 |
| `storyboard_read` | 读取故事板 |
| `style_pack_read` | 读取风格包 |
