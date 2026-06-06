# AI 赋能 · 智慧校园 — HyperFrames 宣传视频

由 HyperFrames 驱动的智慧校园 + AI 宣传视频项目，包含**旁白、字幕、数据动效**。

## 快速开始

### 前置要求
- Node.js >= 22
- FFmpeg（用于渲染视频）
- espeak-ng（中文 TTS 需要，`winget install espeak-ng` 或见下方）
- Python 3.8+（TTS 引擎需要）

### 1. 生成旁白

```bash
# 查看可用的中文语音
npx hyperframes tts --list | grep "z_"

# 生成旁白音频（选一个中文语音，如 zf_xiaobei）
npx hyperframes tts narration.txt --voice zf_xiaobei --output assets/narration.wav

# 如果 zf_xiaobei 不行，试试 zf_xiaoyi 或 zm_yunjian
```

> 注意：中文 TTS 需要安装 espeak-ng。Windows 上可以用：
> ```bash
> winget install espeak-ng
> # 或从 https://github.com/espeak-ng/espeak-ng/releases 下载安装
> ```

### 2. 转录（获取字幕时间戳）

```bash
npx hyperframes transcribe assets/narration.wav
# 生成 transcript.json，包含词级别时间戳
```

拿到 transcript.json 后，可以用其中的时间戳替换 index.html 中 captions 数组的 start/end 值，获得精准字幕同步。

### 3. 预览和渲染

```bash
npx hyperframes install    # 安装依赖（首次）
npx hyperframes preview    # 浏览器预览（热重载）
npx hyperframes lint       # 语法检查
npx hyperframes inspect    # 视觉布局检查
npx hyperframes render     # 渲染 MP4
```

预览 URL：`http://localhost:3002/#project/smart-campus-ai`

## 内容结构

总时长约 **58 秒**，11 个场景：

| # | 场景 | 时长 | 旁白 |
|---|------|------|------|
| 1 | 片头 — "AI 赋能 · 智慧校园" | 0-5s | AI 赋能智慧校园 |
| 2 | 传统校园的挑战（含动态柱状图） | 5.5-10.5s | 四大核心挑战 |
| 3 | AI 重新定义校园 | 11-15.5s | 四位一体智慧校园 |
| 4 | 智慧教学 — AI 个性化教学 | 16-21s | 自适应学习和 AI 助教 |
| 5 | 智慧管理 — 一屏管全校 | 21.5-26s | 排课到后勤全自动化 |
| 6 | 智慧生活 — AI 让校园更温暖 | 26.5-31s | 食堂到宿舍全场景覆盖 |
| 7 | 智慧安全 — 7x24 无死角守护 | 31.5-36s | AI 视频分析和消防联动 |
| 8 | 强大 AI 基础设施 | 36.5-41.5s | 大模型和边缘计算双引擎 |
| 9 | 核心优势 — 数据不说谎（动态数字滚动） | 42-47.5s | 200+学校验证数据 |
| 10 | 灵活的合作方式 | 48-52.5s | 四种合作模式 |
| 11 | 结尾 — "一起构建未来校园" | 53.5-58s | 预约演示 免费试用 |

## 视觉风格

- **配色**：深蓝 #0A1628 + 青蓝 #00D4FF + 金色数据 #FFD700
- **字体**：Noto Sans SC（中文）+ Inter（英文/数字）
- **转场**：Push slide（主）+ 色块交错（话题切换）+ 交叉淡出（结尾）
- **动效**：
  - 场景 2：四大挑战柱状图自动生长
  - 场景 9：统计数字从 0 滚动到目标值
  - 全场景：底部字幕条跟随旁白同步显示
  - 背景光晕呼吸动画

## 项目文件

| 文件 | 说明 |
|------|------|
| `index.html` | 主合成文件（810行，含所有转场、动效、字幕） |
| `narration.txt` | 旁白脚本（用于 `npx hyperframes tts`） |
| `DESIGN.md` | 视觉标识定义 |
| `hyperframes.json` | 项目配置 |
| `index.html.bak` | 增强前备份 |
| `assets/` | 存放 `narration.wav` 等素材 |
| `render/` | 渲染输出目录 |

## 工作流程建议

1. 先生成旁白（TTS）
2. 转录获得精准时间戳
3. 用真实时间戳更新 caption 数组
4. 预览微调
5. 渲染最终 MP4
