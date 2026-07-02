---
name: WhisperLiveKit 实时语音转写
description: |
  基于 WhisperLiveKit 搭建超低延迟的自托管语音转文字服务，
  支持实时流式转录、说话人分离、200+ 语言同声翻译。
---

# WhisperLiveKit 实时语音转写助手

> 来源仓库: [QuentinFuxa/WhisperLiveKit](https://github.com/QuentinFuxa/WhisperLiveKit) (10.5k+ stars)
> 发现渠道: [Bilibili — AGI_Ananas](https://www.bilibili.com/video/BV1EQawzMEXV/)

## 用户任务

帮助用户部署、配置和使用 WhisperLiveKit——一个超低延迟的自托管实时语音转文字系统。
涵盖从安装到生产部署、从单文件转录到多用户 WebSocket 实时流的完整工作流。

## 核心能力

WhisperLiveKit 提供：

- **实时流式转录**: 通过 WebSocket 实现浏览器级实时语音转文字
- **多 ASR 后端**: Whisper, FasterWhisper, MLX Whisper, Voxtral Mini, Qwen3-ASR
- **两种流式策略**: LocalAgreement (低延迟一致性) 和 SimulStreaming (AlignAtt 超低延迟)
- **说话人分离**: Streaming Sortformer (SOTA 2025) 和 Diart
- **200+ 语言同声翻译**: 基于 NLLB
- **兼容 API**: OpenAI REST API + Deepgram WebSocket 可直接替换
- **部署灵活**: CPU / GPU / Apple Silicon MLX，Docker 支持

## 输入

用户可能提供：

1. **音频/视频文件**: 需要离线转录的媒体文件
2. **部署环境描述**: 硬件配置（GPU 型号、内存、Apple Silicon 等）
3. **使用场景**: 会议实时字幕、播客转录、字幕生成、API 集成等
4. **配置需求**: 语言、模型大小、延迟要求、说话人分离需求

## 工作流

### 1. 快速开始

```bash
pip install whisperlivekit
wlk --model base --language zh
# 打开 http://localhost:8000 开始实时转录
```

单文件转录：
```bash
wlk transcribe meeting.wav
wlk transcribe --format srt podcast.mp3 -o podcast.srt
```

### 2. 后端选择指南

| 后端 | 适用场景 | 安装 |
|---|---|---|
| Whisper (默认) | 通用，GPU/CPU | 默认 |
| FasterWhisper | 追求速度，CTranslate2 加速 | 默认 |
| MLX Whisper | Apple Silicon Mac | `pip install -e ".[mlx-whisper]"` |
| Voxtral Mini | 4B 多语言模型 | `pip install -e ".[voxtral-mlx]"` |
| Qwen3-ASR | vLLM 推理 | `pip install -e ".[qwen3-vllm]"` |

### 3. 生产部署

Docker 部署：
```bash
docker compose up  # 使用 compose.yml
```

关键参数：
- `--model`: 模型大小 (tiny/base/small/medium/large-v3)
- `--language`: 目标语言代码
- `--diarization`: 启用说话人分离
- `--translation`: 启用同声翻译
- `--ssl-certfile` / `--ssl-keyfile`: HTTPS 配置

### 4. API 集成

OpenAI 兼容 REST API：
```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8000/v1", api_key="unused")
result = client.audio.transcriptions.create(
    model="whisper-1", file=open("audio.mp3", "rb")
)
```

WebSocket 实时流：`ws://localhost:8000/asr`
Deepgram 兼容 WebSocket：直接将 Deepgram SDK 指向 localhost:8000

### 5. 性能调优

- 模型选择权衡: tiny (最快) → large-v3 (最准)
- SimulStreaming 策略比 LocalAgreement 延迟更低
- Silero VAD 在无语音时降低计算开销
- 说话人分离推荐 Streaming Sortformer (2025 SOTA)

## 输出

根据用户需求输出：
- 部署方案和配置命令
- 转录文本 (纯文本 / JSON / SRT / VTT)
- API 集成代码示例
- 性能调优建议
- 故障排查指导

## 参考资料

- 仓库: https://github.com/QuentinFuxa/WhisperLiveKit
- API 文档: https://github.com/QuentinFuxa/WhisperLiveKit/blob/main/docs/API.md
- 故障排查: https://github.com/QuentinFuxa/WhisperLiveKit/blob/main/docs/troubleshooting.md
- 支持的语言列表: https://github.com/QuentinFuxa/WhisperLiveKit/blob/main/whisperlivekit/whisper/tokenizer.py
