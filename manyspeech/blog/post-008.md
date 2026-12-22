# MedASR：Google 的 105M 医疗听写模型，以及本地部署前必须弄清的边界

## 一、项目背景：为医疗口述而生的专用 ASR

MedASR 是 **Google Research** 推出的医疗语音转文字模型，属于 **Health AI Developer Foundations（HAI-DEF）** 系列。Google 在 2026 年初介绍 MedGemma 1.5 的同一篇研究博客中发布了 MedASR，定位是帮助开发者构建医疗听写、临床文档等语音应用的基础模型。模型卡给出的更完整技术报告是一篇 2026 年预印本（[arXiv:2605.16555](https://arxiv.org/abs/2605.16555)）。

把它理解成“医疗场景里的专用词库”是不准确的：MedASR 是一个完整的声学—文本模型，在去标识化的医生口述数据上训练，重点提升放射科、内科、家庭医学等专科听写中的医学术语与真实口述模式。它和通用 ASR 的关系更像“专科医生”与“全科医生”：通用模型覆盖广，专用模型在目标场景更细致，但不能自动胜任其他语种或通用场景。

## 二、模型概览与能力边界

根据 Google HAI-DEF 模型卡与官方博客，MedASR 的公开规格可以概括为：

| 项目   | 官方信息                                                            |
| :--- | :-------------------------------------------------------------- |
| 研发方  | Google Research / Health AI Developer Foundations               |
| 参数量  | 105M                                                            |
| 架构   | 基于 **Conformer** 的语音转文本模型                                       |
| 输入   | 单声道音频，16 kHz，int16 波形                                           |
| 输出   | 纯文本转写（text-only）                                                |
| 语言   | 英语，面向医疗听写与转录                                                    |
| 训练数据 | 约 5,000 小时去标识化的医生口述；覆盖放射科、内科、家庭医学等多个专科                          |
| 许可   | HAI-DEF 条款（Hugging Face 模型卡标注为 `other`），并非 Apache/MIT 这类通用宽松许可证 |

以上“105M、Conformer、16 kHz 单声道、5,000 小时、英语医疗听写”是官方模型卡与 Google 博客给出的口径。模型卡同时把 MedASR 定位为一个**起点模型**，鼓励开发者在此基础上继续适配自己的临床业务，而不是宣称它能对所有医院、所有专科、所有口音直接达到生产可用。

需要额外注意的是，ManySpeech/ModelScope 上的 `medasr-onnx` 是社区转换版。它的输入输出约定、量化方式与下游再分发条款，应以 ManySpeech 模型页为准；官方原始模型位于 Hugging Face 且为 gated 访问，使用前通常需要登录并同意条款。

## 三、它为什么值得关注：用更小的模型解决更窄的问题

MedASR 只有 105M 参数，这在今天动辄数亿、数十亿参数的语音模型里非常小。它选择的是“缩小范围、做深场景”的路线：

- **术语密度高**：医生口述里充满解剖结构、药物、检查名称与缩写，通用 ASR 的通用语言先验未必帮得上忙；
- **口述结构特殊**：放射科报告常有固定句式与模板化表达，与日常对话、播客和会议差异很大；
- **数据获取难**：高质量医疗语音—文本对昂贵且涉及隐私，公开数据集远少于通用语料；
- **本地部署敏感**：医疗音频隐私要求高，能否在院内或本机离线处理，往往比“云端多几个点 WER”更重要。

因此，MedASR 不是去和 Whisper、Parakeet 抢通用榜单，而是在医疗听写这个垂直方向上，提供一个参数效率较高、可继续微调的起点。

## 四、官方公开评测：5.2% WER 应该怎样读

Google Research 博客对 MedASR 的公开评测给出两组值得记住的数字：

- **胸部 X 光片相关口述**：MedASR 的词错误率（WER）为 **5.2%**，对比 Whisper large-v3 的 **12.5%**，Google 称其错误数减少约 **58%**；
- **内部多专科、多说话人医疗听写基准**：MedASR 同样为 **5.2%**，Whisper large-v3 为 **28.2%**，Google 称错误数减少约 **82%**。

这两个结果传递的信号很明确：在医疗口述这一分布上，专用模型的收益远大于一味堆大通用模型。但它并不等于：

1. 不是“MedASR 在任何医疗音频上都是 5.2% WER”——5.2% 是特定评测集的点估计；
2. 不是“MedASR 全面超过 Whisper”——通用多语种、非医疗内容、翻译或其他任务不在这个结论内；
3. 不是“换成 ManySpeech 的 ONNX 版也保证同样数字”——导出、量化、解码实现与音频前处理都会影响实际结果。

## 五、在 ManySpeech 中使用 MedASR

ManySpeech 的模型库目前提供一个 `medasr-onnx` 非流式模型，表中标注支持语种为英语、标点与时间戳均为“否”。因此它的典型用法是：先把医疗音频转成 16 kHz 单声道 WAV，再用离线 ASR 得到文本。

```bash
# 用 ManySpeech 的 medasr-onnx 对一段英文医疗口述做离线转写
manyspeech asr -t offline -i file -f "dictation_en.wav" --model medasr-onnx
```

如果输入是长录音，建议保留默认的前置 VAD 分块，或在外部先把录音切成有明确边界的段落。需要字幕时，不要假设 MedASR 原生输出时间戳：ManySpeech 表中该模型没有时间戳能力，需要用 VAD 分段信息或额外对齐工具另行生成，且要对分段误差做抽检。

ManySpeech 默认会在 ASR 后接入标点模型。MedASR 的模型表虽然标注不原生输出标点，但这不影响最终文本在默认流程下被补上标点；相反，如果你要评估模型本身的标点习惯，需要使用 `--punc ""` 关闭后处理再对比。医疗文本里的药名、剂量、日期与缩写对标点非常敏感，建议把“原始输出”和“加标点后输出”都保存一份，人工核对关键数值。

## 六、适用场景与上线前的风险清单

**值得尝试的场景：**

- 放射科、内科、家庭医学等英文口述的离线转写原型；
- 需要处理敏感医疗音频，希望先在本地 ONNX 环境做验证；
- 有院内标注数据，计划在 MedASR 基础上继续微调；
- 通用 ASR 对医学术语识别不佳，想引入医疗专用模型做对比或模型集成。

**上线前必须核对：**

1. **合规与许可**：HAI-DEF 有专门的使用条款，不等同于 Apache 2.0；请由法务/合规确认用途、地区与再分发边界。
2. **语言与口音**：模型卡面向英语医疗听写；非英语或强口音场景不能直接按英文效果外推。
3. **结构化数据准确性**：ManySpeech 文档提醒，对非标准药名、日期时间等结构化信息的识别可能存在波动。涉及处方、剂量与诊断的内容必须有人工复核。
4. **幻觉与静音**：任何生成式 ASR 都可能在静音或噪声上生成不合理文本；保留 VAD、置信度检查与关键字段校验比盲目追求速度更重要。
5. **数据治理**：本地推理可以降低数据离开机构的风险，但录音的访问控制、去标识化、日志留存与模型文件权限仍需单独设计，工具本身不构成合规认证。

MedASR 的定位不是替代医生或病历审核人员，而是把结构化程度较低的语音口述变成可编辑的初稿。把这一点写进产品流程与交互设计，比单纯宣传“医疗大模型”更有价值。

## 七、资源与许可

| 资源                                 | 地址                                                                                                                                                                                                                                          |
| :--------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Google HAI-DEF: MedASR 总览          | [developers.google.com/health-ai-developer-foundations/medasr](https://developers.google.com/health-ai-developer-foundations/medasr)                                                                                                        |
| MedASR Model Card                  | [developers.google.com/health-ai-developer-foundations/medasr/model-card](https://developers.google.com/health-ai-developer-foundations/medasr/model-card)                                                                                  |
| Health AI Developer Foundations 条款 | [developers.google.com/health-ai-developer-foundations/terms](https://developers.google.com/health-ai-developer-foundations/terms)                                                                                                          |
| Google Research 发布博客               | [Next generation medical image interpretation with MedGemma 1.5 and medical speech to text with MedASR](https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/) |
| Hugging Face 原始模型                  | [google/medasr](https://huggingface.co/google/medasr)                                                                                                                                                                                       |
| ManySpeech ONNX 模型页                | [manyeyes/medasr-onnx](https://www.modelscope.cn/models/manyeyes/medasr-onnx)                                                                                                                                                               |

## 八、参考资料

1. Google for Developers. _MedASR | Health AI Developer Foundations_\[EB/OL]. 更新至 2026-01-26. [https://developers.google.com/health-ai-developer-foundations/medasr](https://developers.google.com/health-ai-developer-foundations/medasr)，访问日期：2026-12-22。
2. Google for Developers. _MedASR Model Card_\[EB/OL]. [https://developers.google.com/health-ai-developer-foundations/medasr/model-card](https://developers.google.com/health-ai-developer-foundations/medasr/model-card)，访问日期：2026-12-22。
3. Google Research. _Next generation medical image interpretation with MedGemma 1.5 and medical speech to text with MedASR_\[EB/OL]. [https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/](https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/)，访问日期：2026-12-22。
4. Google. _google/medasr_ Model Card\[EB/OL]. Hugging Face. [https://huggingface.co/google/medasr](https://huggingface.co/google/medasr)，访问日期：2026-12-22。
5. ManySpeech 文档. _MedAsr 系列_\[EB/OL]. 站内路径：`/models/asr/medasr`，访问日期：2026-12-22。

> 说明：官方规格、WER 与许可信息来自 Google HAI-DEF 页面/模型卡与 Google Research 博客；ManySpeech 的导出形态、能力边界与命令来自本站文档。医疗模型的实际表现高度依赖数据分布与使用流程，本文不构成医疗或法律建议。
