# K2TransducerAsr 与 Zipformer：为实时语音而生的流式识别引擎

## 一、项目背景：k2-fsa 生态里的“训练”和“部署”

很多读者第一次看到 `k2transducer-zipformer-…-online-…` 这样的文件名，会以为它是一个单独的模型或公司产品。更准确的理解是：它来自 **k2-fsa** 开源生态，底层训练框架主要是 **icefall**，面向端侧和多语言部署的推理运行时则是 **sherpa-onnx**；ManySpeech 把这些生态中由不同研究者与社区训练、发布的模型统一转换为 ONNX，并以 `K2TransducerAsr` 这一推理类别进行封装。

因此，K2TransducerAsr 并不是“一个模型”，而是一整个模型仓库：既有 LSTM、Conformer，也有大量 **Zipformer** 与 Zipformer-CTC 模型；既有英文、中文，也有粤语、泰语、日语、俄语、越南语、韩语等语种；既有在线流式版，也有离线非流式版。ManySpeech 的价值，是把这些原本分散在 sherpa-onnx / icefall 的成果整理成同一套 CLI 与模型命名后，可以用 `--model` 直接切换。

## 二、Transducer 与 Zipformer 各自解决什么问题

### 2.1 Transducer：把“边听边出字”写进模型结构

Transducer（RNN-T 及其后续变体）通常由三部分组成：

- **Encoder**：把音频帧映射为声学表示；
- **Predictor / Decoder**：根据已经输出的 token 维护预测状态；
- **Joiner**：将 Encoder 与 Predictor 的输出结合，联合预测“下一个 token 是什么”或“输出 blank（继续听）”。

这种结构天然支持流式：只要 Encoder 按块（chunk）接收音频，Joiner 就能随着时间步不断产生新 token，不必等整句话结束。也正因为如此，Transducer 特别适合麦克风实时字幕、语音输入与语音命令。代价是解码路径与训练目标比 CTC 更复杂；ManySpeech 文档中带有 `ctc` 后缀的 Zipformer 模型，则是采用 CTC 解码目标的另一条分支，通常更简单直接，但不能与 Transducer 版混为一谈。

### 2.2 Zipformer：把 Encoder 做得更快、更省内存

Zipformer 是 k2-fsa 团队发表在 **ICLR 2024** 的 Encoder 结构，论文标题是 _Zipformer: A faster and better encoder for automatic speech recognition_（[arXiv:2310.11230](https://arxiv.org/abs/2310.11230)）。按论文摘要，它相对 Conformer 的主要改动包括：

1. **类 U-Net 的多尺度结构**：中间若干层在更低的帧率上运算，减少计算量；
2. **重排的 Block 结构**：模块更多，同时复用注意力权重以提升效率；
3. **BiasNorm**：改良 LayerNorm，以保留一定的长度信息；
4. **SwooshR / SwooshL 激活函数**：论文报告优于 Swish；
5. **ScaledAdam 优化器**：按张量当前尺度缩放更新，帮助更快收敛。

论文在 LibriSpeech、AISHELL-1 与 WenetSpeech 上报告了相比其他当时先进 ASR 模型的效果。需要强调的是，这是**Encoder 层面的研究结论**，不是一个可以直接套用到所有 ManySpeech `K2TransducerAsr` 模型上的统一精度承诺。不同 Zipformer 模型的参数量、训练数据、语言与是否量化都不同，最终要看具体模型卡与自己的测试集。

## 三、ManySpeech 里的 K2TransducerAsr 模型版图

站内模型表把 K2TransducerAsr 分为流式与非流式两组，覆盖了从经典小模型到 2025–2026 年新发布模型的一条很长的产品线。按用途可以这样理解：

| 需求                | 可优先关注的系列                                 | 说明                                               |
| :---------------- | :--------------------------------------- | :----------------------------------------------- |
| 中文/英文麦克风实时识别      | `k2transducer-zipformer-…-online-…`      | 包含中文、英文与中英混合的在线模型；部分带 `large` / `xlarge` 或 `ctc` |
| 中文离线转写            | `k2transducer-zipformer-…-zh…-offline-…` | 如 zipformer、WenetSpeech、multi-zh-hans 等训练版本      |
| 粤语、泰语、日语、俄语、越南语等  | 对应语言后缀的非流式模型                             | ManySpeech 表中有多语种离线模型，适合按语言直接选                   |
| 低延迟中英双语           | 带 `x-asr-zh-en-160ms` / `480ms` 的在线模型    | 2026 年新增条目，名称中的毫秒数提示了其对延迟档位的定位                   |
| 希望用 2pass 兼顾实时与精度 | 一个 online 模型 + 一个 offline 模型             | 通过 `--model` 与 `--model2` 分别指定                   |

站内表还列出了一个容易被忽略的点：ManySpeech 的 K2TransducerAsr **通常不原生输出标点，也不原生输出时间戳**。因此它更适合实时识别引擎本身，而不是“开箱即用生成精确字级字幕”的模型。CLI 默认的标点模型会为结果补标点；若要生成 SRT，则通常依赖 VAD 或流式分块形成的时间边界，字幕粒度与精度应以实际输出来判断。

## 四、在 ManySpeech 中跑起来

### 4.1 在线麦克风识别

```bash
manyspeech asr -t online -i mic \
  --model k2transducer-zipformer-ctc-large-zh-onnx-online-yuekai-20250630
```

`-t online` 与麦克风输入配合，适合边说边出字。这里的 `ctc-large-zh` 是 Zipformer-CTC 在线模型；若你更看重 Transducer 的统一解码框架，也可以在表中换成非 `ctc` 的 `k2transducer-zipformer-large-zh-…-online-…` 版本，重点是比较延迟、资源占用与目标口音下的准确率。

### 4.2 离线文件转写

```bash
manyspeech asr -t offline -i file -f "podcast_zh_en.wav" \
  --model k2transducer-zipformer-zh-en-onnx-offline-20231122
```

这是一条中英双语离线模型命令。对于长音频，可以加上 `-m chunk` 让 ManySpeech 按块处理；但要注意，ManySpeech 的 chunk 是推理编排层，不等同于模型原生流式能力。离线模型一次看到更多上下文，通常更适合归档与转写。

### 4.3 2pass：在线草稿 + 离线精修

```bash
manyspeech asr -t 2pass -i mic \
  --model k2transducer-zipformer-ctc-large-zh-onnx-online-yuekai-20250630 \
  --model2 k2transducer-zipformer-zh-onnx-offline-wenetspeech-20230615
```

2pass 的核心不是“两个模型同时说话”，而是：online 模型负责低延迟的首轮结果，offline 模型在 utterance 结束后对同一段音频进行更高质量的重打分/重识别。ManySpeech 的参数说明中，`--model2` 就是 2pass 的副模型。具体融合策略与输出刷新行为，建议在桌面端或 2pass 模式下实地观察。

## 五、选型建议：什么时候选 K2/Zipformer

**适合的场景：**

- 需要**麦克风实时字幕、语音输入、语音命令**，且对延迟敏感；
- 需要**多语种、多地区模型**，不想为每种语言接入不同框架；
- 希望使用 **ONNX / ONNX Runtime** 在 CPU、边缘设备或桌面端运行，且可接受按模型分别验证精度；
- 希望对比 **Transducer 与 CTC、small/large/xlarge、量化与非量化** 的延迟—精度曲线。

**不太适合直接套用的场景：**

- 需要模型原生输出高精度逐字时间戳与现成字幕：请看 Paraformer timestamp、Whisper、Parakeet 等原生支持时间戳的模型，或先验证 K2 在 VAD/chunk 下的字幕效果；
- 需要内置标点、富文本或热词：K2TransducerAsr 在 ManySpeech 表中不以这些为强项，需要靠 CLI 后处理或另选 SeACo-Paraformer 等模型；
- 只要中文离线长音频且追求更成熟的现成组合：Paraformer/FunASR 与 Fun-ASR 系列可能更省心；K2 更适合愿意自己调流式参数与模型档位的团队。

## 六、开源渠道与许可

| 资源                          | 地址                                                                                                                                             |
| :-------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| k2-fsa / icefall 训练框架       | [github.com/k2-fsa/icefall](https://github.com/k2-fsa/icefall)                                                                                 |
| k2-fsa / sherpa-onnx 推理运行时  | [github.com/k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)                                                                         |
| Zipformer 在线模型列表（sherpa 文档） | [Zipformer-transducer-based Models](https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/zipformer-transducer-models.html) |
| Zipformer 论文                | [arXiv:2310.11230](https://arxiv.org/abs/2310.11230)                                                                                           |
| ManySpeech 离线/在线模型表         | [K2TransducerAsr 系列](/manyspeech/models/asr/k2.md)                                                                                             |

K2 生态中的代码与模型许可并不统一：icefall、sherpa-onnx 是开源项目，但每个预训练模型还可能有自己的来源、训练数据与许可声明。ManySpeech 的 ModelScope 模型页是转换版的实际发布页，商业使用前必须逐个模型核对，而不是笼统地写“K2 全家桶可商用”。

## 七、进一步阅读

1. Yao Z, Guo L, Yang X, et al. _Zipformer: A faster and better encoder for automatic speech recognition_\[C]. ICLR 2024. [https://arxiv.org/abs/2310.11230](https://arxiv.org/abs/2310.11230)。
2. k2-fsa. _icefall_\[EB/OL]. [https://github.com/k2-fsa/icefall](https://github.com/k2-fsa/icefall)，访问日期：2026-12-22。
3. k2-fsa. _sherpa-onnx Pretrained Models_\[EB/OL]. [https://k2-fsa.github.io/sherpa/onnx/pretrained\_models/online-transducer/zipformer-transducer-models.html](https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/zipformer-transducer-models.html)，访问日期：2026-12-22。
4. ManySpeech 文档. _K2TransducerAsr 系&#x5217;_&#x4E0E;_典型使用示例_\[EB/OL]. 站内路径：`/models/asr/k2`、`/cli/usage/examples`，访问日期：2026-12-22。

> 说明：本文架构与论文数据来自 ICLR 2024 论文与 k2-fsa 官方文档；ManySpeech 的模型名、能力表与命令来自本站文档。由于 k2-fsa 生态的模型更新频繁，模型列表与可用性请以 ManySpeech 当前模型页和各上游模型卡为准。
