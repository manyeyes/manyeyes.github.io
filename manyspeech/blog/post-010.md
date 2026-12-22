# Parakeet-TDT：NVIDIA 的 0.6B 高吞吐语音识别家族，快与准怎样同时成立

## 一、项目背景：来自 NVIDIA NeMo 的语音模型线

**Parakeet** 是 NVIDIA NeMo 团队推出的一系列自动语音识别模型，覆盖英文、多语种与不同参数规模。它与 Canary 系列一起，是 NVIDIA 在开源语音模型与 Riva/NIM 服务中重点展示的模型家族。2025 年 6 月，NVIDIA 在技术博客中称 Parakeet TDT 0.6B v2 以 **6.05% 平均 WER** 与 **3386.02 RTFx** 登顶 Hugging Face Open ASR Leaderboard；同年 8 月，官方又发布了支持 25 种欧洲语言的 v3。

ManySpeech 对这些模型做了 ONNX 转换，目前表里可以看到：

- `parakeet-tdt-0.6b-v2-en-onnx` 与 INT8 版：英文，0.6B；
- `parakeet-tdt-0.6b-v3-multilingual-onnx` 与 INT8 版：25 种欧洲语言，0.6B；
- `parakeet-tdt_ctc-110m-en-onnx` 与 INT8 版：英文，约 110M 的 TDT-CTC 混合模型；
- `parakeet-tdt_ctc-0.6b-ja-onnx` 与 INT8 版：日文，0.6B 的混合模型。

这说明 Parakeet 在 ManySpeech 里不是单一模型，而是“英文高精度、多语种、超大吞吐”三条产品线。下面以官方资料最完整的 **TDT 0.6B v2 / v3** 为主线，再补充 ManySpeech 中的其他衍生版。

## 二、架构：FastConformer + TDT，为什么能又快又准

### 2.1 FastConformer 编码器

Parakeet v2 / v3 采用 **FastConformer 编码器 + TDT（Token-and-Duration Transducer）解码器**。FastConformer 是对 Conformer 的高效改造，NVIDIA 在论文 _Fast Conformer with Linearly Scalable Attention for Efficient Speech Recognition_ 中提出，重点是用更高效的下采样与注意力设计，降低长音频编码的计算成本。对用户而言，直观结果是：在相同硬件上可以用更高吞吐处理长录音。

### 2.2 TDT：不只预测“下一个词”，还预测“说多久”

传统 Transducer 在每一步预测一个 token 或 blank；TDT 则把输出建模成 **token + duration** 的联合预测：一次预测不仅告诉模型“下一个 token 是什么”，还预测该 token 占据多少个时间帧。按 NVIDIA 的 TDT 论文思路，这能跳过大量 blank 预测，从而减少解码步数、提高推理速度。

这也是 ManySpeech 文档把 v2/v3 称为“非流式”模型的原因：它们主要面向完整音频的高精度、高吞吐识别，而不是流式麦克风字幕。不过 ManySpeech 可以用 VAD/chunk 分块编排长音频，实际分段方式会改变时延与边界质量。

## 三、v2 与 v3：英文旗舰与 25 语种扩展

| 项目     | Parakeet-TDT 0.6B v2                                                             | Parakeet-TDT 0.6B v3                     |
| :----- | :------------------------------------------------------------------------------- | :--------------------------------------- |
| 参数规模   | 约 600M                                                                           | 约 600M                                   |
| 语言     | 英文                                                                               | 25 种欧洲语言，可自动检测语种                         |
| 标点与大小写 | 支持                                                                               | 支持                                       |
| 时间戳    | 词级/字符级/片段级（官方）                                                                   | 词级与片段级（官方模型卡）                            |
| 长音频    | 官方称全注意力可单次处理最长约 24 分钟片段                                                          | 官方卡称 A100 80GB 全注意力最长 24 分钟；局部注意力最长 3 小时 |
| 许可     | 当前 NVIDIA NIM 模型卡：NVIDIA Community Model License（早期 Hugging Face 卡曾标注 CC-BY-4.0） | NVIDIA Open Model License                |
| 发布     | 2025 年 5 月                                                                       | 2025 年 8 月 14 日                          |

v3 的 25 种语言包括：保加利亚语、克罗地亚语、捷克语、丹麦语、荷兰语、英语、爱沙尼亚语、芬兰语、法语、德语、希腊语、匈牙利语、意大利语、拉脱维亚语、立陶宛语、马耳他语、波兰语、葡萄牙语、罗马尼亚语、斯洛伐克语、斯洛文尼亚语、西班牙语、瑞典语、俄语、乌克兰语。**注意：这 25 种并不包含中文、日语或韩语。** ManySpeech 另列的日文 0.6B 混合模型是独立条目，不能用 v3 的多语种描述它。

v3 官方模型卡还给出了训练数据的重要口径：它基于 **Granary** 多语种语料，并结合 NeMo ASR Set 3.0 人工转写数据；训练中使用约 66 万小时 Granary 伪标注数据与 1 万小时人工转写数据，并经过约 7,500 小时高质量人工转写数据做第二阶段微调。这套数据让 v3 不仅能识别英语，还能自动检测主要欧洲语言，而不需要在推理时显式告诉它“现在说的是德语还是法语”。

## 四、官方基准怎么读

### 4.1 v2：6.05% WER、RTFx 3386.02

NVIDIA 2025 年 6 月技术博客明确写到：

- Parakeet TDT 0.6B v2 在 Hugging Face Open ASR Leaderboard 上的平均 WER 为 **6.05%**；
- 吞吐指标 RTFx 为 **3386.02**，并用了“比替代方案快 50 倍”的营销表述；
- 官方还强调其词级时间戳、歌曲转歌词与标点等能力。

这些指标是在特定评测集与 NVIDIA 硬件/软件栈下得到的。RTFx 尤其受 batch、GPU、解码实现与运行时影响，**不能按比例换算成你笔记本 CPU 上的加速比**。ManySpeech 的 ONNX CPU 版更应关注实际延迟与内存，而不是直接套用 3386 这个数字。

### 4.2 v3：多语种榜单 6.34%，但语言间差异很大

v3 官方模型卡报告的 Hugging Face Open ASR Leaderboard 英文子集平均 WER 为 **6.34%**；在 Fleurs、MLS、CoVoST 多语种评测中，平均 WER 分别为 **11.97%、7.83%、11.98%**。语言间差异很明显：德语在 Fleurs 上为 5.04%，而拉脱维亚语为 22.84%。因此，做产品选型时不能只看整体平均，必须查你目标语言的官方分项，或直接做本地评测。

## 五、在 ManySpeech 中使用 Parakeet

ManySpeech 的 Parakeet 模型均为离线识别；表内标注 v2/v3 支持标点与时间戳，INT8 版体积更小、速度更快。常用命令：

```bash
# 英文长音频 / 高精度基线：v2 INT8
manyspeech asr -t offline -i file -f "english_podcast.wav" --format srt \
  --model parakeet-tdt-0.6b-v2-en-int8-onnx

# 欧洲多语种：v3 INT8，模型表标注支持自动语种识别
manyspeech asr -t offline -i file -f "european_meeting.wav" --format json \
  --model parakeet-tdt-0.6b-v3-multilingual-int8-onnx

# 资源更紧的英文场景：尝试 110M 混合模型
manyspeech asr -t offline -i file -f "english_notes.wav" \
  --model parakeet-tdt_ctc-110m-en-int8-onnx
```

在 ManySpeech 里，`--format srt` / `json` 可以提供带时间信息的输出；但字幕的最终可用性仍取决于你的音频与时间戳粒度。对长会议，ManySpeech 默认 VAD 会先切片，再交给 Parakeet；`-m chunk` 也能做分块处理。若需要复现官方“2 小时长音频一次处理”的局部注意力能力，要确认 ManySpeech 当前 ONNX 导出是否支持相应的长上下文设置，不能只看官方 NeMo 模型卡。

## 六、选型与部署建议

**优先选 Parakeet 的场景：**

- **英文高吞吐离线转写**：播客、访谈、会议、字幕生产；
- **欧洲多语种会议**：需要自动语种检测、标点与大小写，且以法、德、西、意、俄、乌等语言为主；
- **希望用 GPU 做批量生产**：NVIDIA 官方栈的吞吐优势明显，可按需选用 NeMo / Riva；
- **需要在 CPU/边缘设备上用 ONNX 推理**：ManySpeech 的 INT8/FP32 导出提供了低门槛路径，但要用你的硬件重新测 RTF 与内存。

**需要注意：**

- **中文、日文、韩文不在 v3 的 25 种语言里**。中文场景请看 Fun-ASR、Paraformer、FireRedASR 等；日文可单独验证 ManySpeech 的 `parakeet-tdt_ctc-0.6b-ja`，但不要混同 v3；
- **许可因版本与发布渠道而异**：当前 NVIDIA NIM 模型卡把 v2 列为 NVIDIA Community Model License，把 v3 列为 NVIDIA Open Model License；110M 英文与日语 0.6B 的 Hugging Face 官方卡则标注 CC-BY-4.0。早期 v2 的 Hugging Face 卡曾标注 CC-BY-4.0，ManySpeech 文档的旧汇总表还有把混合模型写作 Apache 2.0 的情况。请以实际下载版本对应的官方模型卡和 ModelScope 模型页为准；
- **标点和时间戳能力不等于输出格式**：ManySpeech 的 `--format` 与模型能力要一起看；例如模型原生无时间戳时，输出 SRT 可能依赖分段而非原生对齐；
- **长音频显存/内存**：官方“24 分钟 / 3 小时”是模型在指定 GPU 和注意力模式下的测试上限，不等于 ManySpeech CPU ONNX 的默认能力。

## 七、资源与许可

| 资源                         | 地址                                                                                                                                                                                        |
| :------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| NVIDIA 技术博客（v2 发布与榜单）      | [NVIDIA Speech AI Models Deliver Industry-Leading Accuracy and Performance](https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/) |
| Parakeet TDT 0.6B v3 官方模型卡 | [build.nvidia.com/nvidia/parakeet-tdt-0\_6b/modelcard](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard)                                                                       |
| Parakeet TDT 0.6B v2 官方模型卡 | [build.nvidia.com/nvidia/parakeet-tdt-0\_6b-v2/modelcard](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b-v2/modelcard)                                                                 |
| NVIDIA NeMo 开源仓库           | [github.com/NVIDIA/NeMo](https://github.com/NVIDIA/NeMo)                                                                                                                                  |
| ManySpeech Parakeet 模型表    | [Parakeet 系列](/manyspeech/models/asr/parakeet.md)                                                                                                                                         |

## 八、参考资料

1. Margolin A, Motamedi M, Koluguri N R. _NVIDIA Speech AI Models Deliver Industry-Leading Accuracy and Performance_\[EB/OL]. NVIDIA Technical Blog, 2025-06-04. [https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/](https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/)，访问日期：2026-12-22。
2. NVIDIA. _Model Card: parakeet-tdt-0.6b-v3_\[EB/OL]. [https://build.nvidia.com/nvidia/parakeet-tdt-0\_6b/modelcard](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard)，访问日期：2026-12-22。
3. NVIDIA. _Parakeet TDT 0.6B v2_\[EB/OL]. Hugging Face. [https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2)，访问日期：2026-12-22。
4. ManySpeech 文档. _Parakeet 系列_\[EB/OL]. 站内路径：`/models/asr/parakeet`，访问日期：2026-12-22。

> 说明：本文的参数量、语言、训练数据、许可与基准数字来自 NVIDIA 官方技术博客与模型卡；ManySpeech 的导出名称、能力表与命令来自本站文档。NVIDIA 官方模型卡更新频繁，尤其许可与长音频能力，请以实际下载版本的模型卡为准。
