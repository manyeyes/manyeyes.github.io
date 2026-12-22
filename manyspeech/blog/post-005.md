# Dolphin：面向东方语言的 0.1B / 0.4B 多语种语音识别模型

## 一、项目背景与研发团队

Dolphin 是由 **Dataocean AI 与清华大学**联合研发的多语种、多任务语音识别模型，相关技术报告于 **2025 年 3 月 26 日**公开（[arXiv:2503.20212](https://arxiv.org/abs/2503.20212)）。它不是只针对单一语言的通用 Whisper 复刻，而是把研究重点放在东亚、南亚、东南亚与中东的 **40 种东方语言**，并同时覆盖 **22 种中国方言**。

官方仓库明确以 **Apache 2.0** 协议开放代码与模型权重。到 2026 年 5 月，上游又发布了 Dolphin-CN-Dialect 系列，加入中文方言的 base、small 以及 streaming、prompt 等变体。需要区分的是：**ManySpeech 当前模型表收录的是 DolphinAsr 的 base 与 small 两个多语种 ONNX 系列**；上游新增的方言、流式或热词变体，是否已有对应 ONNX 导出，应以 ManySpeech 模型页为准。

## 二、模型概览与能力边界

根据官方 README 与论文，Dolphin 的主要规格如下：

| 项目       | 官方公开信息                                  |
| :------- | :-------------------------------------- |
| 研发方      | Dataocean AI、清华大学                       |
| 语言覆盖     | 40 种东方语言，另支持 22 种中国方言                   |
| 已公开的通用型号 | base：0.1B 参数；small：0.4B 参数              |
| 训练数据     | 超过 210,000 小时，包含 DataoceanAI 自有数据与开源数据集 |
| 任务       | 语音识别、语音活动检测（VAD）、语音分段、语种识别（LID）         |
| 许可       | Apache 2.0                              |

上游 README 的型号表中，medium（0.9B）与 large（1.7B）列在规划中，未标注为已公开。因此，当我们在 ManySpeech 里讨论 Dolphin 的“轻量部署”时，对象主要是 **base 与 small**，不宜把未发布的 larger 型号算进可选范围。

Dolphin 的一个关键设计是**两级语言标记**：第一级指定语言（如 `<zh>`、`<ja>`），第二级再指定地区（如 `<CN>`、`<JP>`）。这样做是为了在同一套模型中更细致地区分地区差异与方言变体，也解释了为什么论文强调“Eastern languages”而不是笼统的多语言。官方同时明确，Dolphin **不支持翻译任务**，并移除了 Whisper 中的 previous text 及其相关 token。

## 三、架构与训练思路

按官方论文与仓库说明，Dolphin 整体沿用 Whisper / OWSM 一类 Encoder-Decoder 思路，但做了面向东方语言的多项调整：

1. **联合 CTC-Attention 架构**：编码器输出同时服务 CTC 与 Attention 解码，而不是纯自回归解码一条路径。
2. **E-Branchformer 编码器 + 标准 Transformer 解码器**：官方 README 明确写出这一组合，而不是简单照搬 Whisper 的编码器。
3. **多任务数据格式**：一个模型除了转写，还能完成 VAD、分段与语种识别；这让 Dolphin 不只是一段“声学模型 + 语言模型”的拼接。
4. **两层语言与地区 token**：把“说什么语言”和“带哪里的口音”拆开建模，更适合东方语言中相近语种、跨地区口音并存的场景。
5. **不预测 previous text、不做翻译**：减少 Whisper 式多任务中与 Dolphin 目标无关的分支，把容量集中在目标语言方向的识别上。

训练数据方面，官方只给出“超过 21 万小时、自有与开源数据结合”的总体口径，没有在 README 中逐项披露语言配比、私有/公开数据比例或训练轮数。因此更严谨的写法是：**21 万小时是官方公开的数据规模口径，不能据此推算每个语种的实际监督时长，也不能直接推导某一个语种的精度排名。**

## 四、公开评测应该怎么读

论文摘要给出的核心结论是：Dolphin 在多种东方语言上相较当时的开源模型取得更好的识别表现。但这不是一个可以脱离测试集、语言和指标口径直接引用的“总冠军”数字：不同语言的书写系统、分词方式与 CER/WER 定义差异很大，同一个词错误率并不能跨语言直接比较。

更可靠的选型方式，是把自己的真实音频切成一小批验证集，用同一套文本归一化与评测脚本比较：

- 你的目标语种或方言是否在模型的语言/地区标记表内；
- 近场、远场、噪声、口音与语速是否与官方训练口径接近；
- 如果使用 int8 或 `opt` 导出，量化后字错率与吞吐是否仍可接受；
- 是否需要默认标点后处理，以及标点是否会改变专有名词或数字的可读性。

## 五、在 ManySpeech 中如何使用 Dolphin

ManySpeech 把官方权重转换为 ONNX，并在模型表中提供 `base` / `small` 的 FP32、INT8 以及 `opt` 版本，识别类型均为**非流式**。其中：

- `DolphinAsr-base-onnx`、`DolphinAsr-small-onnx`：标准 ONNX 导出；
- 名称带 `int8`：INT8 量化，适合 CPU 与内存受限环境；
- 名称带 `opt`：站内文档说明为优化版本，把音频特征提取模块移出模型以降低推理开销。

站内模型表还标注 Dolphin 的两个能力边界：**不原生输出标点、支持时间戳**。ManySpeech CLI 默认会调用标点模型进行后处理，所以“模型不输出标点”不等于最终结果一定没有标点。若你要做字幕，可以在离线识别时直接输出 SRT：

```bash
# 先用 base + int8 + opt 做低成本验证
manyspeech asr -t offline -i file -f "east_asia_sample.wav" --model DolphinAsr-base-int8-onnx-opt

# 对质量要求更高、需要字幕的长音频，再切到 small 并输出 SRT
manyspeech asr -t offline -m chunk --format srt -f "documentary.wav" --model DolphinAsr-small-onnx-opt
```

第一条命令使用 `-f` 指定文件，`-t offline` 表示完整音频非流式识别；第二条通过 `-m chunk` 分块处理，`--format srt` 生成字幕。首次使用某个 `--model` 时，ManySpeech 会按需从 ModelScope 下载对应模型包，之后即可在本地离线推理。

## 六、适用场景与部署建议

Dolphin 的定位决定了它适合以下任务：

- **跨区域的多语种语音归档**：同一批录音里包含南亚、东南亚或中东语言，希望用一个本地模型减少多套工具链的切换；
- **方言与口音研究**：需要覆盖多种中国方言或地区变体，且可接受先进行语言/地区标记；
- **离线字幕与内容审核预处理**：需要时间戳，且愿意通过 ManySpeech 的标点模型补齐可读性；
- **CPU 或边缘设备原型**：先用 base / int8 验证资源与精度，再决定是否换 small 或 FP32。

需要注意，ManySpeech 当前 Dolphin 模型不是流式模型。如果目标是麦克风边说边出字，应优先选择模型表中的 online 系列（如 Paraformer online、K2/Zipformer online 等），或使用站内文档所述的离线模型 + chunk 分块方案，但要接受延迟与精度权衡。对极低资源环境，建议先用 `int8`，再在真实数据上做 A/B；不要仅凭“参数量小”就认为识别质量一定满足业务。

## 七、开源渠道与许可

| 资源                      | 地址                                                                                                                |
| :---------------------- | :---------------------------------------------------------------------------------------------------------------- |
| Dolphin 官方 GitHub       | [github.com/DataoceanAI/Dolphin](https://github.com/DataoceanAI/Dolphin)                                          |
| 技术报告                    | [arXiv:2503.20212](https://arxiv.org/abs/2503.20212)                                                              |
| ManySpeech ONNX 模型页（示例） | [manyeyes/DolphinAsr-base-int8-onnx-opt](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-int8-onnx-opt) |
| ManySpeech 离线模型列表       | [DolphinAsr 系列](/manyspeech/models/asr/dolphin.md)                                                                |

上游代码和模型权重为 Apache 2.0；ManySpeech 的 ONNX 转换版是社区导出产物，具体模型文件、量化方式与再分发条款请以 ModelScope 模型页为准，不要把它等同于上游官方仓库发布。

## 八、参考资料

1. DataoceanAI, Tsinghua University. _Dolphin_ GitHub README\[EB/OL]. [https://github.com/DataoceanAI/Dolphin](https://github.com/DataoceanAI/Dolphin)，访问日期：2026-12-22。
2. Meng Y, Li J, Lin G, et al. _Dolphin: A Large-Scale Automatic Speech Recognition Model for Eastern Languages_\[EB/OL]. arXiv:2503.20212, 2025-03-26. [https://arxiv.org/abs/2503.20212](https://arxiv.org/abs/2503.20212)。
3. ManySpeech 文档. _DolphinAsr 系列_\[EB/OL]. 站内路径：`/models/asr/dolphin`，访问日期：2026-12-22。
4. ManySpeech 文档. _模型选型指南与 ASR 模型表_\[EB/OL]. 站内路径：`/cli/models/selection-guide/`，访问日期：2026-12-22。

> 说明：本文涉及官方模型规格、语言覆盖、数据规模与许可的内容来自上游 README 与论文；ManySpeech 的 ONNX 名称、量化/优化后缀及命令来自本站模型表与 CLI 文档。上游能力与站内导出能力并不总是同步，实际使用前请以对应模型页与当前版本 `manyspeech asr --help` 为准。
