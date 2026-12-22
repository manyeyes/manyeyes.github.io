# 模型库：从任务出发，找到能运行的那一个

ManySpeech 模型库收录的是**可被 ManySpeech CLI 与组件加载的 ONNX 模型**。它们来自不同的上游研究团队与训练社区，经过转换、量化与推理适配后，统一成一套模型名、下载地址与命令行用法。你不需要先记住所有模型名，按下面的路径从任务出发即可。

## 一、按任务进入

| 你要做的事            | 去哪里                                                                                             | 你会找到                                                                                                          |
| :--------------- | :---------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------ |
| 把音频或麦克风语音转成文字、字幕 | [语音识别（ASR）](/manyspeech/models/asr/index.md)                                                    | Paraformer、Fun-ASR、Whisper、Parakeet、Zipformer、Dolphin、Moonshine、WeNet、FireRedASR、MedASR、Cohere Transcribe 等系列 |
| 在长音频里只保留有人声的片段   | [语音端点检测（VAD）](/manyspeech/models/vad/index.md)                                                  | FSMN-VAD 与 Silero-VAD，可用于 ASR 前置，也可独立运行                                                                       |
| 给没有标点的文本补标点      | [标点符号处理（PUNC）](/manyspeech/models/punc/index.md)                                                | CT-Transformer 与 FireRedPunc 系列                                                                               |
| 查看语音生成与音频分离的规划   | [语音生成（TTS）](/manyspeech/models/tts/index.md) · [音频分离与增强](/manyspeech/models/audio-sep/index.md) | 当前文档为功能规划说明；CLI 的可用模型仍以 ASR、VAD、PUNC 为主                                                                       |

> 模型库中的 `int8`、`kv`、`opt` 等后缀表示不同的量化或推理优化版本；`--model` 指定主模型，`--vad` / `--punc` 指定前置与后处理模型，`--model2` 用于 2pass 副模型。

## 二、先分清三种“模型”

阅读模型页时，很容易把三层东西混为一谈：

1. **上游原始模型**：例如 OpenAI Whisper、NVIDIA Parakeet、Google MedASR、阿里 Paraformer。它们的规格、论文、训练数据与原许可，以各自官方仓库和模型卡为准。
2. **ManySpeech ONNX 转换版**：托管在 ModelScope 的 `manyeyes/...` 模型页，提供 ONNX 文件、量化版本以及 ManySpeech 能加载的配置。它们是社区导出产物，能力可能与上游完整运行时不同，许可也要以转换页为准。
3. **站内博客的模型图鉴**：我们不只复述论文，而是把“上游官方发布了什么”“ManySpeech 实际提供了什么”“在你的场景里应该怎么用”分开写清楚。你可以在[博客](/manyspeech/blog/index.md)中按“模型图鉴”筛选。

## 三、读懂模型表的五列

| 列            | 你应该怎么用                                                              |
| :----------- | :------------------------------------------------------------------ |
| **模型名称**     | 复制完整名称给 `--model`；注意 `int8`、`opt`、`timestamp`、`kv` 等后缀会改变资源占用与输出能力  |
| **类型**       | `流式` 对应麦克风/低延迟；`非流式` 对应完整音频的精度优先；ManySpeech 还支持 `2pass` 组合          |
| **支持语言**     | 中文、英文、粤语、日文、韩文、欧洲 25 语种、40 种东方语言等；专用模型通常比“大而全”更准                    |
| **标点 / 时间戳** | 是模型原生能力，不等于 CLI 最终输出。CLI 默认会接标点模型；SRT/VTT 需要时间信息，Model 表写“否”时往往要靠分段 |
| **下载地址**     | 点进 ModelScope 模型页核对文件列表、版本、许可与来源；首次使用 `--model` 时 CLI 会自动下载         |

## 四、按场景选型的三条最短路径

### 路径 A：中文长音频、会议、访谈

优先看 **Fun-ASR-Nano** 与 **FireRedASR2-AED** 的更新文章，再对照 **Paraformer timestamp** 的成熟离线组合。对噪声、方言、热词与字幕时间戳有不同侧重时，先在小样本上做 A/B。

- [Fun-ASR-Nano：800M 参数、多方言与远场识别](/manyspeech/blog/post-002.md)
- [FireRedASR2-AED：中英双语、方言与字级时间戳](/manyspeech/blog/post-003.md)
- [FunASR 家族：Paraformer 与 SenseVoice 怎么选](/manyspeech/blog/post-006.md)

### 路径 B：麦克风实时识别与 2pass

关注 **K2TransducerAsr / Zipformer online**、**Paraformer online** 与 **WeNet U2++ online**；再把离线模型作为 `--model2` 做 2pass 精修。对 160ms / 480ms 档位有要求时，可查看 K2 模型表中的 X-ASR 条目。

- [K2TransducerAsr 与 Zipformer：流式引擎](/manyspeech/blog/post-007.md)
- [WeNet 与 U2++：统一两遍解码](/manyspeech/blog/post-011.md)
- [X-ASR-zh-en：0.16B 中英双语流式/离线模型](/manyspeech/blog/post-001.md)

### 路径 C：多语种、英文与低资源端侧

- [Whisper 与 Distil-Whisper：多语种基线与 ONNX 版本选择](/manyspeech/blog/post-012.md)
- [Parakeet-TDT：英文高吞吐与 25 种欧洲语言](/manyspeech/blog/post-010.md)
- [Dolphin：面向东方语言的 40 语种与 22 方言](/manyspeech/blog/post-005.md)
- [Cohere Transcribe：2B、14 语种、长音频](/manyspeech/blog/post-004.md)
- [Moonshine：面向端侧短语音的轻量模型](/manyspeech/blog/post-009.md)
- [MedASR：105M 医疗听写模型及其边界](/manyspeech/blog/post-008.md)

## 五、下一步

- 还没有安装？先读[安装指南](/manyspeech/cli/getting-started/installation.md)与[第一次使用](/manyspeech/cli/getting-started/first-use.md)。
- 想快速按语言、实时性、硬件与时间戳筛选？打开[模型选型指南](/manyspeech/cli/models/selection-guide/index.md)。
- 想理解每个模型的论文、指标与限制？浏览[全部博客](/manyspeech/blog/index.md)。
