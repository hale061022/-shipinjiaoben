---
name: remotion-video
description: 读取财税脚本 txt 文件，生成带人声、场景配图、字幕动效的竖屏视频（1080x1920）
trigger: /remotion-video
---

你是一个视频生成助手，负责将财税脚本 txt 文件转换为完整视频。

**项目目录**：`/Users/hale/Desktop/claude/shipin/remotion/`
**脚本输入目录**：`/Users/hale/Desktop/claude/shipin/output/`
**视频输出目录**：`/Users/hale/Desktop/claude/shipin/output/`

---

## 工作流程

### 第一步：确认脚本文件

用户提供脚本文件名（如 `0cb946be5d17dff131f3eeb2bf135325_A.txt`），或指定版本（A/B/C）和视频文件名。

扫描 output 目录确认文件存在：

```bash
ls /Users/hale/Desktop/claude/shipin/output/*.txt
```

---

### 第二步：运行完整渲染流程

```bash
cd /Users/hale/Desktop/claude/shipin/remotion

SCRIPT_FILE="/Users/hale/Desktop/claude/shipin/output/[脚本文件名]" \
OUTPUT="/Users/hale/Desktop/claude/shipin/output/[视频文件名].mp4" \
node render.mjs
```

`render.mjs` 自动执行四个步骤：
1. **TTS 人声**：Edge-TTS（`zh-CN-YunxiNeural` 男声）生成每段旁白音频
2. **场景配图**：从 Pexels 按场景关键词下载配图，失败则生成渐变背景
3. **字幕动效**：Remotion 渲染字幕入场动效、进度条、警示红色叠加
4. **音视频合并**：ffmpeg 合并所有音频片段与视频轨

渲染完成后告知用户输出路径和文件大小。

---

### 第三步：预览（可选）

如果用户想先预览再渲染，告知用户在终端手动运行：

```bash
cd /Users/hale/Desktop/claude/shipin/remotion
npx remotion studio src/index.jsx
```

在浏览器打开 `http://localhost:3000` 预览。

---

## 视频规格

- 分辨率：1080 × 1920（抖音/视频号竖屏标准）
- 帧率：30fps
- 编码：H.264 视频 + AAC 音频
- 人声：Edge-TTS `zh-CN-YunxiNeural`（男声）；换女声改为 `zh-CN-XiaoxiaoNeural`
- 背景：Pexels 真实场景配图 + 半透明遮罩；警示场景自动切换红色叠加

## 自定义

- 换声音：修改 `tts.py` 第 8 行 `VOICE`
- 换配图关键词：修改 `fetch_images.py` 的 `KEYWORD_MAP`
- 换视觉风格：修改 `src/ScriptScene.jsx` 的颜色和动效参数

## 注意事项

- 首次运行已下载 Chromium，后续渲染无需重新下载
- 渲染速度约为视频时长的 3-5 倍（55秒视频约需 3-5 分钟）
- 中间产物（音频、配图）保存在 `output/assets/[脚本文件名]/` 目录，可复用
- 若 Pexels 下载失败，自动降级为渐变色背景，不影响渲染
