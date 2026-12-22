# Moonshine：不做 30 秒填充，端侧 ASR 怎样把每一毫秒都花在说话上

## 一、项目背景：从 Useful Sensors 到 Moonshine AI

Moonshine 最初由 **Useful Sensors**（现 **Moonshine AI**）团队在 2024 年 10 月公开，论文题为 _Moonshine: Speech Recognition for Live Transcription and Voice Commands_（[arXiv:2410.15608](https://arxiv.org/abs/2410.15608)）。它瞄准的不是云端大模型榜单，而是**实时转录与语音命令**：用户一开口就应尽快出字，模型还要足够小，能跑在手机、单板机和其他端侧设备上。

ManySpeech 模型库中的 `moonshine-tiny` / `moonshine-base` ONNX 系列，是很多开发者第一次接触 Moonshine 的入口。但需要先分清时间线：**ManySpeech 表里的 tiny/base 是早期非流式架构的 ONNX 导出与多语种社区转换版；官方仓库到 2026 年已发展为 Moonshine Voice，新增了独立的 streaming 系列与更多语言。** 两者有血缘关系，却不是同一个 checkpoint，也不能把新版的流式能力自动归到旧版 ONNX 上。

## 二、原始 Moonshine 的设计：为什么“不填零”也能更快

Whisper 的一个经典工程做法，是把所有输入音频（包括很短的片段）补零或裁剪到 30 秒，再统一送入 Encoder。这简化了批处理，却带来了浪费：如果用户只说了一句 2 秒的“打开灯”，剩下 28 秒的静音或填充也会参与大量计算。对于实时语音命令，这种固定窗口的开销尤其突出。

Moonshine 的做法是针对这个痛点设计的：

1. **Encoder-Decoder Transformer 架构**：保留 Transformer 的序列建模能力；
2. **使用 Rotary Position Embedding（RoPE）**：替代传统的绝对位置编码，更适合变长输入；
3. **用不同长度的语音片段训练，且不做零填充**：让模型真正学会处理“短音频就是短序列”。

官方论文报告，在转写 10 秒语音时，Moonshine Tiny 相比 OpenAI Whisper tiny-en 可把计算量降低约 **5 倍**，同时在标准评测集上没有增加词错误率（WER）。这是一个有明确对比对象的论文结论，不应外推成“任何音频、任何硬件都快 5 倍”。

按当前 Moonshine Voice 官方模型表，原始非流式模型为：

| 模型             | 参数量 | 语言 | WER（英文 Open ASR Leaderboard 平均） | 许可  |
| :------------- | :-- | :- | :------------------------------ | :-- |
| Moonshine Tiny | 26M | 英文 | 12.66%                          | MIT |
| Moonshine Base | 58M | 英文 | 10.07%                          | MIT |

这两个数字来自官方当前文档，适合说明 Tiny 到 Base 的精度/规模权衡；它们不构成对其他语言或 ManySpeech INT8 导出的统一承诺。同一年官方还发表了 _Flavors of Moonshine_，为多种低资源语言训练约 27M 的 Tiny 专用模型，说明“小模型按语言专门化”也是该团队的路线之一。

## 三、2026 年的 Moonshine Voice：从“非流式小模型”到流式工具包

截至 2026 年 12 月，官方仓库的主项目已经变成 **Moonshine Voice**：一套跨 Python、JavaScript/WASM、iOS、Android、macOS、Linux、Windows 与 Raspberry Pi 的本地语音工具包，目标是实时语音智能体与语音界面。

按官方 “Available Models” 文档，当前模型表与 ManySpeech 表里的早期模型差异很大：

- **流式系列（Streaming）**：Tiny Streaming 34M、Small Streaming 123M、Medium Streaming 245M；
- 英文之外，还提供西班牙语、德语、日语、中文（普通话）、越南语、他加禄语、阿拉伯语等流式或多语种 checkpoint；
- **许可默认是 MIT**，但官方同时明确：**非英语的旧版非流式模型**仍属于非商业的 Moonshine Community License。官方建议有新流式版本时优先使用 streaming checkpoint。
- 官方流式模型表中，Medium Streaming（245M）的英文平均 WER 为 6.65%，Small Streaming 为 7.84%，Tiny Streaming 为 12.00%。这些数字是当前 2026 版模型在八个英文数据集的平均，与早期 Tiny/Base 不可直接混用。

这对 ManySpeech 用户意味着：**不要把“2026 年官方流式模型”的指标、语言或许可，套到站内旧版 `moonshine-tiny-…` / `moonshine-base-…` 文件上。** ManySpeech 文档目前列出的是 tiny/base 的 ONNX 模型，语言覆盖包括英文以及 zh、vi、uk、ko、ja、ar、fr 等；这与官方当前模型表的语言组合并不一一对应，部分多语种转换版可能来自社区微调或旧版 Community 权重。

## 四、许可要特别小心：MIT 并不覆盖全部旧权重

这是 Moonshine 系列最容易被误读的一点。官方 2026 版文档写得很清楚：

- 新版流式模型、英文旧版模型等默认是 **MIT**；
- 非英语的旧版非流式模型（例如旧版中文、日文、韩文、越南语等）仍受 **Moonshine Community License** 约束，官方标注为 **非商业**；
- 个别语言（如韩语、乌克兰语）在流式替代出现前仍默认到旧的非流式 Community 模型。

因此，如果你打算把 ManySpeech 的 `moonshine-base-zh-onnx` 或 `moonshine-tiny-ja-onnx` 用于商业产品，不能看到 GitHub 首页写着 MIT 就直接使用。必须核对**该具体转换模型页的许可标签、上游 checkpoint 来源与版本**；必要时只用官方英文 MIT 模型，或向模型发布方确认商业授权。本文不构成法律意见。

## 五、在 ManySpeech 中使用 Moonshine

ManySpeech 文档中的 Moonshine 模型统一标注为：

- **非流式**；
- 支持标点；
- 不支持时间戳；
- 提供 Tiny / Base 的 FP32、INT8 版本，以及 en、zh、vi、uk、ko、ja、ar、fr 等语言版本。

常用命令示例：

```bash
# 英文短语音：Tiny INT8，适合快速验证低资源场景
manyspeech asr -t offline -i file -f "voice_command_en.wav" \
  --model moonshine-tiny-int8-onnx

# 中文短音频：使用社区转换的 Base 中文 INT8 版本
manyspeech asr -t offline -i file -f "short_zh.wav" \
  --model moonshine-base-zh-int8-onnx
```

如果音频比较长，建议先用 ManySpeech 的 VAD 切分为语音段；Moonshine 的优势在于短语音与端侧低延迟，不是“一次吞下几小时录音”。ManySpeech 模型表没有为这些 Moonshine 模型标注时间戳能力，所以不要直接指望它生成逐字/逐句 SRT；若要字幕，需要用 VAD 分段结果另行映射时间轴，并验证边界质量。

## 六、适用场景与边界

**适合：**

- 端侧语音命令、唤醒后的短句识别；
- 低算力设备上的离线转写原型，尤其是内存/存储受限的环境；
- 英文轻量实时转录的本地验证（但请使用官方最新流式运行时做真实低延迟评估）；
- 作为端侧 ASR 的对照基线，比较 Tiny/Base 的精度与资源开销。

**需要谨慎：**

- **需要麦克风真正流式出字**：ManySpeech 的 Moonshine ONNX 表是非流式；官方 2026 年的 Moonshine Streaming 是独立的新模型与运行时，不要混淆；
- **商业使用非英语旧模型**：先确认 Community License 与转换版条款；
- **需要原生时间戳、长音频或极高准确率**：优先考虑 Paraformer timestamp、Whisper、Parakeet 等；
- **需要 50 种以上语言**：Moonshine 当前不是覆盖最广的选择，Whisper 或 Fun-ASR/Cohere 更合适。

## 七、开源渠道与许可

| 资源                       | 地址                                                                                            |
| :----------------------- | :-------------------------------------------------------------------------------------------- |
| Moonshine 官方 GitHub      | [github.com/moonshine-ai/moonshine](https://github.com/moonshine-ai/moonshine)                |
| Moonshine Voice 文档       | [moonshine-voice.readthedocs.io](https://moonshine-voice.readthedocs.io/en/latest/)           |
| 可用模型与许可表                 | [Available Models](https://moonshine-voice.readthedocs.io/en/latest/models/available-models/) |
| 原始论文                     | [arXiv:2410.15608](https://arxiv.org/abs/2410.15608)                                          |
| ManySpeech Moonshine 模型表 | [moonshine 系列](/manyspeech/models/asr/moonshine.md)                                           |

## 八、参考资料

1. Jeffries N, King E, Kudlur M, et al. _Moonshine: Speech Recognition for Live Transcription and Voice Commands_\[EB/OL]. arXiv:2410.15608, 2024. [https://arxiv.org/abs/2410.15608](https://arxiv.org/abs/2410.15608)。
2. Moonshine AI. _Moonshine Voice — Models: Available Models_\[EB/OL]. [https://moonshine-voice.readthedocs.io/en/latest/models/available-models/](https://moonshine-voice.readthedocs.io/en/latest/models/available-models/)，访问日期：2026-12-22。
3. Moonshine AI. _moonshine_ GitHub README\[EB/OL]. [https://github.com/moonshine-ai/moonshine](https://github.com/moonshine-ai/moonshine)，访问日期：2026-12-22。
4. ManySpeech 文档. _moonshine 系列_\[EB/OL]. 站内路径：`/models/asr/moonshine`，访问日期：2026-12-22。

> 说明：模型架构、论文数据、当前流式模型参数与许可来自 Moonshine 官方论文与文档；ManySpeech 旧版 tiny/base ONNX 的模型名、能力表来自本站文档。官方 2026 版流式模型与 ManySpeech 当前导出版本不是同一批 checkpoint，请勿混用指标与许可。
