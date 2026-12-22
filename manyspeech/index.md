# MANYSPEECH / 本地语音工具包

把声音留在本地，<br/>写成可用文字。

> 离线文件转写、麦克风实时识别、字幕生成与标点恢复，统一在一条 ONNX 本地流水线里。无需 GPU，也无需把音频交给云端。

[快速开始](/cli/getting-started/) | [按场景选模型](/cli/models/selection-guide/)

## Features

- **离线文件转写**: VAD 自动分段 + ASR 识别，长音频分块处理，输出纯文本、JSON、SRT 或 VTT。
- **麦克风实时识别**: online 流式与 2pass 双流：边说边出字，重要内容再用离线模型精修。
- **模型自由组合**: ONNX Runtime 本地推理，覆盖 Whisper、Paraformer、Fun-ASR、Parakeet、Moonshine、Zipformer 等模型。
- **下载一次，离线运行**: 用 --model 指定模型，首次使用时自动下载并缓存，之后音频无需离开自己的机器。
- **端点检测与标点**: 内置 FSMN-VAD、Silero-VAD 与 CT-Transformer 标点模型，也能通过 vad、punc 子命令单独调用。
- **跨平台，零配置**: Windows / Linux 开箱即用，不需要 GPU 或云端账号；C# 组件可用于 .NET 应用集成。
