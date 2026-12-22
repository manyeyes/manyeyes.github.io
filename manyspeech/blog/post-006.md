# FunASR 家族：Paraformer 与 SenseVoice，怎样把速度、时间戳和富文本放进同一张选型表

## 一、项目背景与研发团队

**FunASR** 是由阿里巴巴达摩院语音实验室开源并持续维护的基础端到端语音识别工具包。按照官方仓库介绍，它不只做语音识别，还提供 VAD、标点恢复、语言模型、说话人验证、说话人分离与多说话人 ASR 等能力，目标是把学术研究与工业应用连接起来。其代表性模型 **Paraformer-large** 是工业级非自回归端到端语音识别模型，论文发表于 INTERSPEECH 2022。

**SenseVoice** 则属于 **FunAudioLLM** 模型家族，论文题为 _FunAudioLLM: Voice Understanding and Generation Foundation Models for Natural Interaction Between Humans and LLMs_（[arXiv:2407.04051](https://arxiv.org/abs/2407.04051)）。目前公开的 checkpoint 是 **SenseVoiceSmall**，官方仓库已迁移至 QwenAudio/SenseVoice；ManySpeech 将它与其他 FunASR 模型统一归在“FunASR 系列”页面下，方便按 ONNX 文件名选型。本文也沿用这一站内归类，但会区分二者在上游的团队、论文与许可口径。

## 二、家族里到底有哪些模型

初学者最容易把“FunASR”当成某一个模型名。实际上，它更像一个工具箱加一组模型；在 ManySpeech 的模型表中，和它直接相关的是以下几类：

| 类别                | 代表模型                          | 官方公开定位                                             | ManySpeech 里的常见形态                                             |
| :---------------- | :---------------------------- | :------------------------------------------------- | :------------------------------------------------------------ |
| Paraformer        | Paraformer-large              | 220M 参数，非流式/流式，擅长中文与英文；官方仓库列出中文 6 万小时、英文 5 万小时训练口径 | `paraformer-large-zh-en-…-offline`、`…-online`，部分带 `timestamp` |
| 多语言/方言 Paraformer | zh / yue / en 多语言版            | 面向中、粤、英混合场景的社区训练版本                                 | `paraformer-large-zh-yue-en-…` 系列                             |
| SeACo-Paraformer  | `paraformer-seaco-large-zh-…` | 面向中文的热词定制模型，解耦热词模块与 ASR，用后验概率融合进行激励                | `paraformer-seaco-large-zh-timestamp-onnx-offline`            |
| SenseVoice        | SenseVoiceSmall               | 非自回归、多语种、带情感与音频事件等富文本输出能力                          | `sensevoice-small-onnx`、`sensevoice-small-int8-onnx` 等        |

一个非常重要的口径差异：SenseVoice 的研究论文描述的是覆盖 **50 多种语言**、使用超过 40 万小时数据的更广泛研究，但当前对外发布的 **SenseVoiceSmall checkpoint 只支持中文、粤语、英文、日文和韩文** 的 ASR 与语种识别。不能把论文中的研究范围直接写成“这个开源权重支持 50 多种语言”。

## 三、架构：一条“更快地并行输出”，一条“读出更多信息”

### 3.1 Paraformer：非自回归并不等于牺牲精度

自回归（AR）Transformer 逐 token 生成，精度好，但推理时延难以压缩。单步非自回归（NAR）虽然能并行输出，却有两个难点：一是不知道该生成多少个 token，二是输出 token 之间缺少上下文依赖建模。

Paraformer 的论文给出了两项关键设计：

1. **CIF-based predictor**：用连续积分与激发（Continuous Integrate-and-Fire）预测输出 token 数量，并生成对应的隐变量；
2. **Glancing Language Model（GLM）sampler**：生成语义嵌入，加强非自回归解码器对上下文相互依赖的建模。

论文还引入负样本策略做最小词错误率训练，并在 AISHELL-1、AISHELL-2 与一个工业级 2 万小时任务上报告：在达到与当时最先进 AR Transformer 可比性能的同时，实现 **10 倍以上加速**。这是一个有明确实验条件的论文结论，不应理解为“在任何机器、任一模型上都比所有自回归模型快 10 倍”。

### 3.2 SenseVoiceSmall：识别之外还输出标签

SenseVoiceSmall 采用非自回归端到端框架。官方 README 列出的能力包括：

- 中文、粤语、英文、日文、韩文五语种语音识别；
- 语种识别（LID）；
- 语音情感识别（SER）；
- 声学事件分类与检测（AEC / AED），如音乐、掌声、笑声、哭声、咳嗽等。

官方给出的效率对比是：在所设定的 benchmark 中，SenseVoiceSmall 的推理速度比 Whisper-Small 快 5 倍以上、比 Whisper-Large 快 15 倍。这里同样要连同模型配置、硬件与测试脚本一起理解，不能当作所有部署环境下的固定倍数。

需要特别提醒：**ManySpeech 当前模型表主要承诺的是 ASR 转写、标点与时间戳等信息；是否输出情感/音频事件标签，不在这些 ONNX 模型页的统一能力说明里。** 如果你的业务需要 SER/AED，请先在目标转换版上验证输出结构，或者回到官方 FunASR/SenseVoice 运行时评估，不要仅凭上游论文推断 ManySpeech CLI 已暴露这些富文本字段。

## 四、许可：代码、模型权重和转换版要分开看

FunASR 仓库代码采用 **MIT License**，但它的预训练模型另有独立的模型许可协议。SenseVoice 的代码同样采用 MIT，模型权重则单独发布，当前官方仓库明确提醒：SenseVoiceSmall 的许可讨论仍在进行，使用前应核对具体模型卡、版本与 `MODEL_LICENSE` 文本。ManySpeech 的 ONNX 导出又是另一层产物，需核对它在 ModelScope 上的模型页说明。

因此，企业落地时不要只看到“项目是 MIT”就认为所有模型都可无条件商用。更稳妥的做法是：分别记录“代码许可、上游权重许可、ManySpeech 转换版权重许可”，并把你实际下载的模型版本号一起归档。

## 五、在 ManySpeech 中选择与调用

ManySpeech 把 Paraformer、SeACo-Paraformer 与 SenseVoice 都做成了 ONNX 模型，统一通过 `manyspeech asr` 调用。站内模型表给出的关键差异可以浓缩成这张表：

| 你的首要目标            | 建议优先看                                              | 注意点                                 |
| :---------------- | :------------------------------------------------- | :---------------------------------- |
| 中文/英文离线转写 + 原生时间戳 | `paraformer-large-zh-en-timestamp-onnx-offline`    | 模型表标注非流式；输出时间戳，适合做字幕与段落定位           |
| 麦克风低延迟            | `paraformer-large-zh-en-onnx-online`               | 流式精度通常与离线会有差异，重要内容可用 2pass 精修       |
| 中文热词/专名           | `paraformer-seaco-large-zh-timestamp-onnx-offline` | 热词能力来自 SeACo；具体热词参数以当前 CLI 帮助为准     |
| 中/粤/英混合           | `paraformer-large-zh-yue-en-…`                     | 注意 2024 年社区版本的命名与来源，必要时对比质量         |
| 短音频、多语种、富文本标签     | `sensevoice-small-int8-onnx`                       | 五语种；ManySpeech ONNX 表未承诺情感/事件字段，需实测 |

几条可直接使用的命令：

```bash
# 中文会议录音：Paraformer 离线 + 时间戳 + SRT
manyspeech asr -t offline -i file -f "meeting_zh.wav" --format srt \
  --model paraformer-large-zh-en-timestamp-onnx-offline

# 麦克风实时出字：Paraformer online
manyspeech asr -t online -i mic --model paraformer-large-zh-en-onnx-online

# 短音频多语种：SenseVoiceSmall 的 INT8 ONNX 版
manyspeech asr -t offline -i file -f "short_multilingual.wav" --model sensevoice-small-int8-onnx

# 2pass：online 负责快速草稿，离线 SeACo-Paraformer 负责最终精修与时间戳
manyspeech asr -t 2pass -i mic \
  --model paraformer-large-zh-en-onnx-online \
  --model2 paraformer-seaco-large-zh-timestamp-onnx-offline
```

ManySpeech CLI 默认会启用标点恢复；如果你要评估模型原生标点，可以在全局选项中传入 `--punc ""` 关闭它。对于 SenseVoice 这种自带标点与逆文本正则化能力的模型，建议分别测试“原生输出”和“再经过 PUNC”的差异，避免重复处理或把中文/英文标点规则混在一起。

## 六、典型应用场景

- **会议与课程录音转写**：Paraformer 离线带时间戳版本配合 VAD 分块和 SRT 输出，适合长音频归档与回看；
- **实时字幕、语音输入**：Paraformer online 做低延迟草稿，必要时接入 2pass 或离线后处理；
- **领域热词**：品牌名、人名、产品名集中的中文场景，可优先验证 SeACo-Paraformer；
- **多语种短音频或混合语料**：SenseVoiceSmall 对中、粤、英、日、韩有统一模型，适合先做基线；
- **情感/事件分析研究**：请使用官方 SenseVoice 运行时，或在转换版中确认支持这些输出后再投入生产。

## 七、开源渠道与许可信息

| 资源              | 地址                                                                         |
| :-------------- | :------------------------------------------------------------------------- |
| FunASR 官方仓库     | [github.com/modelscope/FunASR](https://github.com/modelscope/FunASR)       |
| Paraformer 论文   | [arXiv:2206.08317](https://arxiv.org/abs/2206.08317)                       |
| SenseVoice 官方仓库 | [github.com/QwenAudio/SenseVoice](https://github.com/QwenAudio/SenseVoice) |
| FunAudioLLM 论文  | [arXiv:2407.04051](https://arxiv.org/abs/2407.04051)                       |
| ManySpeech 模型文档 | [FunASR 系列](/manyspeech/models/asr/funasr.md)                              |

## 八、参考资料

1. Gao Z, Zhang S, McLoughlin I, Yan Z. _Paraformer: Fast and Accurate Parallel Transformer for Non-autoregressive End-to-End Speech Recognition_\[C]. INTERSPEECH 2022. [https://arxiv.org/abs/2206.08317](https://arxiv.org/abs/2206.08317)。
2. An K, Chen Q, Deng C, et al. _FunAudioLLM: Voice Understanding and Generation Foundation Models for Natural Interaction Between Humans and LLMs_\[EB/OL]. arXiv:2407.04051, 2024. [https://arxiv.org/abs/2407.04051](https://arxiv.org/abs/2407.04051)。
3. modelscope/FunASR. _FunASR: A Fundamental End-to-End Speech Recognition Toolkit_ README\[EB/OL]. [https://github.com/modelscope/FunASR](https://github.com/modelscope/FunASR)，访问日期：2026-12-22。
4. QwenAudio/SenseVoice. _SenseVoice_ README\[EB/OL]. [https://github.com/QwenAudio/SenseVoice](https://github.com/QwenAudio/SenseVoice)，访问日期：2026-12-22。
5. ManySpeech 文档. _FunASR 系&#x5217;_&#x4E0E;_模型选型指南_\[EB/OL]. 站内路径：`/models/asr/funasr`、`/cli/models/selection-guide/`，访问日期：2026-12-22。

> 说明：本文的模型规格、训练数据口径、论文结论与许可以官方论文/仓库为准；ManySpeech 模型名、导出形态与命令来自本站文档。上游 README 与许可声明可能更新，正式发布前请再次核对对应模型卡。
