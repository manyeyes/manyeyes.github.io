# WeNet 与 U2++：一个模型，怎样同时照顾流式与离线两端

## 一、项目背景：为“落地”而生的语音识别工具包

**WeNet** 是由 WeNet 开源社区维护的端到端语音识别工具包，口号是 _Production First and Production Ready_。它的第一篇论文发表于 INTERSPEECH 2021，介绍了统一的 **U2（Unified Two-pass）** 框架与内置运行时；2022 年的 **WeNet 2.0** 又提出了 U2++、n-gram/WFST 解码、上下文偏置与统一 IO 等生产能力。

与许多只关注模型结构的研究项目不同，WeNet 从第一天就把“如何部署到真实产品”放在核心位置：训练框架、流式/非流式统一、C++ 运行时、ONNX 导出，以及后来的语言模型与热词偏置，都是围绕生产落地展开的。这也是 ManySpeech 模型库选择其 U2++ Conformer 模型做 ONNX 转换的原因。

ManySpeech 目前收录的 WeNet 模型包括：

- AISHELL 中文、WenetSpeech 中文、GigaSpeech 英文的 U2++ Conformer；
- 上述主要模型的 **online / offline** 两种导出；
- WenetSpeech 的 **INT8** 版（online 与 offline 各一）。

这些是 WeNet 在 2021–2022 年前后公开的 U2++ 模型资产，不是 2026 年 WeNet 仓库里的全部最新模型。理解这一点很重要：**选 ManySpeech 的 WeNet，就是选一组成熟、轻量、经典的流式/非流式统一方案；它不是追踪 WeNet 最新榜单的唯一入口。**

## 二、U2 与 U2++：为什么需要“双向”两遍解码

### 2.1 原始 U2：共享 Encoder，两种解码

在传统流式 ASR 中，模型通常只使用从左到右的注意力，因果性限制了它对未来上下文的利用；离线模型可以使用完整双向上下文，精度往往更好，但不能实时。U2 的要点是：

- Encoder 共享；
- 流式时使用 **CTC 前缀贪心解码**，逐块输出，时延低；
- 非流式时使用 **Attention Decoder** 对整个序列重新打分，精度更高；
- 同一个模型，可通过开关切换两种模式。

这解决了一个生产痛点：过去往往要维护一套流式模型和一套离线模型，现在可以只用一套编码器。当然，流式与离线最终用的解码器不同，性能与行为也不同；ManySpeech 目前把 online 与 offline 分别导出成两个模型文件，并不是在同一个 ONNX 文件里动态切换。

### 2.2 U2++：加入从右到左的注意力解码器

U2++ 的改动是：在原有从左到右的 Attention Decoder 之外，再加入一个**从右到左的注意力解码器**。论文的解释是，这可以把未来上下文信息引入共享 Encoder，并改进第二轮重打分（rescoring）的质量。WeNet 2.0 论文报告：在多个语料上，U2++ 相对原始 WeNet 取得最高约 **10% 的相对识别性能提升**。

WeNet 2.0 同时加入了几项很“产品”的能力：

- **n-gram 语言模型 + WFST Decoder**：把大规模纯文本语料用于解码，提高领域适配能力；
- **统一上下文偏置（Contextual Biasing）**：利用联系人、术语表等用户上下文快速适配；
- **统一 IO**：支撑大规模数据训练；
- **U2++ 双向解码**：提高最终重打分精度。

这些是论文与官方仓库展示的 2.0 更新。ManySpeech 的 ONNX 模型是否启用 WFST、LM 或上下文偏置，取决于转换实现与 CLI 暴露的参数；从模型表看，ManySpeech 当前主要提供的是模型本身的推理，不能因为有热词/语言模型就推断 ONNX 版默认带上了全部 2.0 组件。

## 三、ManySpeech 中的 WeNet 模型怎么选

站内模型表相对简洁：

| 语言 / 训练集       | 流式                                                                             | 非流式                                                                              |
| :------------- | :----------------------------------------------------------------------------- | :------------------------------------------------------------------------------- |
| 中文 AISHELL     | `wenet-u2pp-conformer-aishell-onnx-online-20210601`                            | `wenet-u2pp-conformer-aishell-onnx-offline-20210601`                             |
| 中文 WenetSpeech | `…-wenetspeech-onnx-online-20220506`、`…-wenetspeech-int8-onnx-online-20220506` | `…-wenetspeech-onnx-offline-20220506`、`…-wenetspeech-int8-onnx-offline-20220506` |
| 英文 GigaSpeech  | `wenet-u2pp-conformer-gigaspeech-onnx-online-20210728`                         | `wenet-u2pp-conformer-gigaspeech-onnx-offline-20210728`                          |

选择原则很直观：

- **普通话实时输入**：WenetSpeech 或 AISHELL 的 online 版；前者训练数据更大，但模型体积与耗时也更大，先用 INT8 测延迟；
- **英文录音离线转写**：GigaSpeech offline；
- **较长的中文录音**：WenetSpeech offline + 默认 VAD + `-m chunk`；
- **需要低资源或快速试用**：AISHELL 模型更小，领域适配到 AISHELL 朗读风格时可能很合适；但对口音、噪声和自由对话，不要直接假设它和 WenetSpeech 版一样好。

ManySpeech 表中 WeNet 模型**不原生输出标点，也不原生输出时间戳**。实际使用时，CLI 默认的 PUNC 模型会补上标点；若要字幕，需要明确它没有字级对齐，不能把 VAD 或 chunk 边界直接当作精确字幕时间戳。

## 四、在 ManySpeech 中使用 WeNet

```bash
# 中文麦克风实时识别：WenetSpeech U2++ online 的 INT8 版
manyspeech asr -t online -i mic \
  --model wenet-u2pp-conformer-wenetspeech-int8-onnx-online-20220506

# 中文长音频离线识别：WenetSpeech U2++ offline 的 INT8 版
manyspeech asr -t offline -i file -f "lecture_zh.wav" \
  --model wenet-u2pp-conformer-wenetspeech-int8-onnx-offline-20220506

# 英文文件识别：GigaSpeech U2++ offline
manyspeech asr -t offline -i file -f "talk_en.wav" \
  --model wenet-u2pp-conformer-gigaspeech-onnx-offline-20210728
```

首次使用 `--model` 指定的模型时，ManySpeech 会从 ModelScope 下载对应模型包并缓存。若想先验证 U2++ 的“同一模型兼顾两端”理念在 ManySpeech 中能否一套模型通用，需要查看当前 CLI 是否支持将同一个 ONNX 文件同时用于 online 与 offline；从现有模型表看，两种模式分别提供了独立的模型名称，建议按表分别选择。

## 五、WeNet 在今天的位置：适合谁，不适合谁

**适合：**

- 需要一套**国产开源、文档与论文完整、可离线部署**的中英文 ASR 基线；
- 中文实时字幕、语音输入、长音频转写的教学与工程原型；
- 低资源 CPU 部署：U2++ Conformer 模型规模适中，配 INT8 很适合拿来建立性能基线；
- 希望理解“流式 CTC + 离线 Attention 重打分”这类统一两遍架构的开发者。

**需要注意：**

- **不是 2026 年的最新模型排行**：ManySpeech 收录的 WeNet 权重较老；对精度有高要求，应同时比较 Fun-ASR、FireRedASR、Paraformer 等更新模型；
- **没有原生时间戳**：WeNet 表未标注时间戳能力，做精细字幕要准备额外的强制对齐工具，或换选有时间戳的模型；
- **2026 年官方 WeNet 仓库已扩展**：官方当前已支持更多模型与部署路线（README 中出现了 `paraformer`、`firered`、`whisper-large-v3` 等模型名），但这不等于 ManySpeech 的 WeNet 系列同样已更新；
- **许可要逐个模型看**：WeNet 仓库为 Apache 2.0，但预训练模型可能各有来源和条款，ModelScope 转换版也需单独核对。

## 六、开源渠道与论文

| 资源                         | 地址                                                                                                                                                                  |
| :------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| WeNet 官方 GitHub            | [github.com/wenet-e2e/wenet](https://github.com/wenet-e2e/wenet)                                                                                                    |
| WeNet 文档                   | [wenet-e2e.github.io/wenet](https://wenet-e2e.github.io/wenet)                                                                                                      |
| WeNet 论文（Interspeech 2021） | [WeNet: Production Oriented Streaming and Non-streaming End-to-End Speech Recognition Toolkit](https://www.isca-archive.org/interspeech_2021/yao21_interspeech.pdf) |
| WeNet 2.0 论文               | [arXiv:2203.15455](https://arxiv.org/abs/2203.15455)                                                                                                                |
| ManySpeech WeNet 模型表       | [WeNet 系列](/manyspeech/models/asr/wenet.md)                                                                                                                         |

WeNet 的代码仓库采用 Apache 2.0。站点内的 ManySpeech WeNet 模型是社区 ONNX 导出，具体版权与使用条件请以 [ModelScope 模型页](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-int8-onnx-online-20220506) 为准。

## 七、参考资料

1. Yao Z, Wu D, Wang X, et al. _WeNet: Production Oriented Streaming and Non-streaming End-to-End Speech Recognition Toolkit_\[C]. Interspeech 2021. [https://www.isca-archive.org/interspeech\_2021/yao21\_interspeech.pdf](https://www.isca-archive.org/interspeech_2021/yao21_interspeech.pdf)。
2. Zhang B, Wu D, Peng Z, et al. _WeNet 2.0: More Productive End-to-End Speech Recognition Toolkit_\[EB/OL]. arXiv:2203.15455, 2022. [https://arxiv.org/abs/2203.15455](https://arxiv.org/abs/2203.15455)。
3. WeNet 开源社区. _WeNet_ GitHub README\[EB/OL]. [https://github.com/wenet-e2e/wenet](https://github.com/wenet-e2e/wenet)，访问日期：2026-12-22。
4. ManySpeech 文档. _WeNet 系列_\[EB/OL]. 站内路径：`/models/asr/wenet`，访问日期：2026-12-22。

> 说明：WeNet/U2++ 的架构与论文结论来自原始论文及官方仓库；ManySpeech 的模型名称、能力表与命令来自本站模型文档。ManySpeech 中的 WeNet 模型是特定历史版本的 ONNX 导出，不应与 WeNet 上游 2026 年的全部功能混同。
