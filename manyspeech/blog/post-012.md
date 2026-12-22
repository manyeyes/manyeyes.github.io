# Whisper 与 Distil-Whisper：多语种识别的经典基线，怎样在 ONNX 上选对版本

## 一、项目背景：大规模弱监督带来的通用语音模型

**Whisper** 是 OpenAI 在 2022 年 9 月公开的通用语音识别模型系列，论文题为 _Robust Speech Recognition via Large-Scale Weak Supervision_（[arXiv:2212.04356](https://arxiv.org/abs/2212.04356)）。它的核心思路是用互联网上大量带噪声的音频—文本对做**弱监督训练**，将规模扩展到 **680,000 小时**，从而获得较强的零样本泛化能力。官方模型卡显示，这些数据中约 65%（43.8 万小时）是英语音频配英文文本，约 18%（12.6 万小时）是非英语音频配英文文本，其余约 17%（11.7 万小时）是非英语音频配对应语言文本，覆盖 98 种不同语言。

官方代码与模型权重均采用 **MIT License**。这使得 Whisper 成为过去几年本地语音转写、字幕工具与多语种原型的默认基线之一。 ManySpeech 也提供了 Whisper 的 ONNX 版本，并额外加入了 `kv` 缓存、INT8 量化以及若干社区微调版。

## 二、六档模型与两个关键分支

官方 README 列出的模型规格如下：

| 型号       |      参数量（README）     |     英语专用    | 多语种 | 说明                |
| :------- | :------------------: | :---------: | :-: | :---------------- |
| `tiny`   |         39 M         |  `tiny.en`  |  ✓  | 最小最快，适合低资源或快速草稿   |
| `base`   |         74 M         |  `base.en`  |  ✓  | 比 tiny 略稳，端侧常见起点  |
| `small`  |         244 M        |  `small.en` |  ✓  | 精度与速度的常用折中        |
| `medium` |         769 M        | `medium.en` |  ✓  | 更高精度，资源占用明显增加     |
| `large`  |        1550 M        |      —      |  ✓  | 原始多语种大模型          |
| `turbo`  | 官方不同页面标注 798M / 809M |      —      |  ✓  | large-v3 的推理加速优化版 |

几点容易踩的坑：

1. **`.en` 不是“更强的英语版”这么简单**：官方说明，`.en` 模型在英语专用任务上更好，尤其 tiny/base；但如果你需要混合语种或非英语，应该用多语种型号。
2. **`turbo` 不是翻译模型**：官方 README 明确写到 turbo 没有为翻译任务训练，即使指定 `--task translate` 也会返回原语言；需要非英语到英语翻译时，应使用 `medium` / `large` 等多语种型号。
3. **`large-v3` 与 `large-v2` 不同**：官方模型卡记录 large-v2 发布于 2022 年 12 月、large-v3 发布于 2023 年 11 月、turbo 发布于 2024 年 9 月；ManySpeech 表里分别列出了 v1、v2、v3 的 ONNX 文件，不要只写 `whisper-large`。

## 三、架构与训练：多任务为何能放进同一个模型

官方 README 把 Whisper 描述为一个 Transformer 序列到序列（Encoder-Decoder）模型，在多种语音处理任务上联合训练：多语种语音识别、语音翻译、口语语种识别与语音活动检测。这些任务通过特殊 token 的任务说明符统一表达，由 Decoder 预测 token 序列。这样做的结果是：Whisper 不仅能转写，也能在模型内部完成“语言是什么”“是不是语音”“是否翻译成英文”等判断。

但“多任务训练”也带来了使用上的边界。ManySpeech 当前是本地语音识别 CLI，主要暴露的是 ASR 转写能力；不要因为 Whisper 上游支持翻译，就默认 `manyspeech asr` 已经提供翻译参数或同等质量的翻译输出。若要使用翻译任务，应基于官方 openai-whisper 或相应的 ONNX 推理脚本另行验证。

Whisper 的另一个经典工程细节是**30 秒滑动窗口**：`transcribe()` 将整段音频按 30 秒窗口切分，再自回归预测每个窗口的结果。这也是为什么它会比某些非自回归模型慢，并且对长音频、静音和跨窗口上下文比较敏感。ManySpeech 在 ONNX 推理层通过 VAD、chunk 与 KV Cache 等优化来缓解这些问题，但模型本身的结构并没有变成流式实时模型。

## 四、Distil-Whisper：把大模型蒸馏成更快的英文转写器

**Distil-Whisper** 是 Hugging Face 团队提出的蒸馏版本，官方仓库与论文为 [github.com/huggingface/distil-whisper](https://github.com/huggingface/distil-whisper) 和 [arXiv:2311.00430](https://arxiv.org/abs/2311.00430)。按官方 README，它在英语 ASR 上做到了：

- 比 Whisper 教师模型 **约 6 倍更快**；
- 模型体积缩小约 **49%**；
- 在分布外语料上词错误率与教师模型相差约 **1% 以内**；
- 使用 **MIT** 许可。

它的训练方法并不神秘：复制并冻结 Whisper 的 Encoder，只保留初始化自教师模型首尾两层的 Decoder，再用教师模型生成的大规模伪标签，通过 KL 散度与交叉熵做知识蒸馏。官方报告训练用了约 22,000 小时伪标注音频，并用 WER 过滤掉教师模型错转或幻觉的片段。

Distil-Whisper 的重要边界是 **只面向英语语音识别**。官方 README 明确建议：多语种场景应使用 OpenAI 的 Whisper Turbo，而不是把 Distil-Whisper 当成多语种模型。ManySpeech 表里出现的 `distil-whisper-large-v2-multi-hans-onnx`、`distil-whisper-small-cantonese-onnx-…` 等，属于社区微调/转换版本，不能直接等同于官方英文 Distil-Whisper 的能力与结论；使用前要分别核对来源、许可与目标语言精度。

## 五、ManySpeech 中的 Whisper 系列怎么选

站内模型表的目录很清楚：

- **Tiny / Small / Medium**：各有标准多语种、部分英文专用、部分 INT8/KV 优化版；
- **Large**：v1、v2、v3、v3-turbo，以及带中文微调标识的版本（如 `…-zh-onnx`、`…-belle-20241016`）；
- **Distil-Whisper**：small/medium/large-v2/large-v3 的英文 ONNX 版本，以及若干社区多语种/粤语微调；
- 表中还列出了粤语 Whisper small/medium 等社区版本。

以下命令覆盖最常见的三条路线：

```bash
# 1) 轻量多语种草稿：tiny 的 KV 优化版
manyspeech asr -t offline -i file -f "voice_note_multilingual.wav" \
  --model whisper-tiny-onnx-kv

# 2) 多语种高质量转写 + 字幕：large-v3
manyspeech asr -t offline -i file -f "interview_multilingual.wav" \
  --format srt --model whisper-large-v3-onnx

# 3) 英文高吞吐离线转写：Distil-Whisper large-v3
manyspeech asr -t offline -i file -f "english_podcast.wav" \
  --format srt --model distil-whisper-large-v3-en-onnx
```

ManySpeech 文档中的 Whisper 系列默认带有标点与时间戳，并支持输出 SRT、VTT 等格式。`kv` 后缀表示启用了 KV Cache 的推理优化导出，`int8` 表示量化版本；它们的实际加速与内存占用受处理器、线程数和模型大小影响，建议在当前机器上用同一段音频分别测 RTF 与结果一致性。

## 六、选型建议与避坑清单

**什么时候优先选 Whisper：**

- 需要**广泛的多语种覆盖**，尤其是小语种、混合语种和零样本场景；
- 需要成熟的时间戳与字幕工作流，且能接受离线/批量处理；
- 想用一个模型同时做语言识别、转写，或基于官方任务做翻译研究；
- 做多语种项目的**通用基线**，再与 Paraformer、Parakeet、Fun-ASR、Cohere 等专用模型对比。

**什么时候选 Distil-Whisper：**

- 目标音频**确定为英语**，更看重速度与显存/内存；
- 已有 Whisper 管线，希望作为近似的 drop-in 替代；
- 关注官方蒸馏版时，优先选 `distil-large-v3` / `distil-small.en` 等上游明确列出的型号；对 ManySpeech 中的社区改版要单独评估。

**上线前务必注意：**

- **幻觉是官方明确的局限**：Whisper 模型卡指出，弱监督训练会生成音频中并未说出的文本，序列到序列结构也容易产生重复，在低资源语言、静音与噪声上可能更严重。ManySpeech 默认 VAD 与分块对缓解有帮助，但不能替代抽检。
- **语言表现差异大**：官方模型卡写的是约 10 种语言有较强 ASR 结果，低资源语言会明显下降；不要按“支持 98/99 种语言”就假设所有语言同等可用。
- **许可要看转换版**：OpenAI 原始权重与官方 Distil-Whisper 是 MIT；ManySpeech 的社区微调（Cantonese、Belle、多语种 Distil 等）可能来自第三方，权重许可与来源需要逐个核对。
- **turbo 不要用于翻译**：官方 README 明确限制；如需翻译，用 medium/large 并确认你的推理工具真正暴露该任务。

## 七、资源与许可

| 资源                     | 地址                                                                                     |
| :--------------------- | :------------------------------------------------------------------------------------- |
| Whisper 官方 GitHub      | [github.com/openai/whisper](https://github.com/openai/whisper)                         |
| Whisper 官方模型卡          | [model-card.md](https://github.com/openai/whisper/blob/main/model-card.md)             |
| Whisper 论文             | [arXiv:2212.04356](https://arxiv.org/abs/2212.04356)                                   |
| Distil-Whisper 官方仓库    | [github.com/huggingface/distil-whisper](https://github.com/huggingface/distil-whisper) |
| Distil-Whisper 论文      | [arXiv:2311.00430](https://arxiv.org/abs/2311.00430)                                   |
| ManySpeech Whisper 模型表 | [Whisper 系列](/manyspeech/models/asr/whisper.md)                                        |

## 八、参考资料

1. Radford A, Kim J W, Xu T, et al. _Robust Speech Recognition via Large-Scale Weak Supervision_\[EB/OL]. arXiv:2212.04356, 2022. [https://arxiv.org/abs/2212.04356](https://arxiv.org/abs/2212.04356)。
2. OpenAI. _Whisper_ GitHub README 与 Model Card\[EB/OL]. [https://github.com/openai/whisper](https://github.com/openai/whisper)、[model-card.md](https://github.com/openai/whisper/blob/main/model-card.md)，访问日期：2026-12-22。
3. Gandhi S, von Platen P, Rush A M. _Distil-Whisper: Robust Knowledge Distillation via Large-Scale Pseudo Labelling_\[EB/OL]. arXiv:2311.00430, 2023. [https://arxiv.org/abs/2311.00430](https://arxiv.org/abs/2311.00430)。
4. Hugging Face. _Distil-Whisper_ GitHub README\[EB/OL]. [https://github.com/huggingface/distil-whisper](https://github.com/huggingface/distil-whisper)，访问日期：2026-12-22。
5. ManySpeech 文档. _Whisper 系列_\[EB/OL]. 站内路径：`/models/asr/whisper`，访问日期：2026-12-22。

> 说明：Whisper 与 Distil-Whisper 的参数量、训练数据、论文结论、任务限制与许可来自 OpenAI / Hugging Face 官方 README、Model Card 与论文；ManySpeech 的 ONNX 名称、KV/INT8 版本、社区微调与能力表来自本站文档。官方 README 与 Model Card 对 turbo 参数量的记法存在细微差异，本文已并列标注。
