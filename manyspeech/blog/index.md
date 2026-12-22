MANYSPEECH JOURNAL / 本地语音笔记

# 把模型读懂，再把语音跑在本地。

这里记录新模型的技术脉络、公开评测与真实部署边界，也记录 ManySpeech 如何把它们变成可执行的本地命令。

12篇模型解读MODEL NOTES · 2026全部文章12模型图鉴8新模型速递4搜索文章**12** / 12 篇文章官方资料为据 · 全部可本地运行01模型图鉴2026.12.22## [Whisper 与 Distil-Whisper：多语种识别的经典基线，怎样在 ONNX 上选对版本](/manyspeech/blog/post-012)

Whisper 以 68 万小时弱监督数据训练，提供从 tiny 到 large、turbo 的六档模型；Distil-Whisper 通过知识蒸馏实现约 6 倍速与更小体积，但官方版本只面向英语。本文整理两者官方规格、幻觉与翻译限制，并对照 ManySpeech 的 KV、INT8、多语种、粤语及社区微调 ONNX，给出可执行的选型清单。

ASRWhisperDistil-Whisper+4[阅读全文](/manyspeech/blog/post-012)02模型图鉴2026.11.25## [WeNet 与 U2++：一个模型，怎样同时照顾流式与离线两端](/manyspeech/blog/post-011)

WeNet 以生产落地为设计原则，U2 用共享 Encoder 统一流式 CTC 与离线 Attention 两遍解码，U2++ 再加入从右到左注意力解码器。WeNet 2.0 论文报告最高约 10% 相对提升。本文解释 U2++ 的工作方式，盘点 ManySpeech 的 AISHELL、WenetSpeech、GigaSpeech ONNX 模型，并明确它与 2026 年上游新功能的差别。

ASRWeNetU2+++4[阅读全文](/manyspeech/blog/post-011)03模型图鉴2026.11.17## [Parakeet-TDT：NVIDIA 的 0.6B 高吞吐语音识别家族，快与准怎样同时成立](/manyspeech/blog/post-010)

Parakeet-TDT 采用 FastConformer 编码器与同时预测 token 和帧时长的 TDT 解码器。v2 在官方博客中取得 6.05% 平均 WER 与 3386.02 RTFx；v3 扩展到 25 种欧洲语言，官方榜单平均 WER 6.34%。本文对比 v2/v3、110M 混合模型与日文版，说明 ManySpeech ONNX 用法以及容易混淆的许可和长音频边界。

ASRParakeetNVIDIA+4[阅读全文](/manyspeech/blog/post-010)04模型图鉴2026.11.09## [Moonshine：不做 30 秒填充，端侧 ASR 怎样把每一毫秒都花在说话上](/manyspeech/blog/post-009)

Moonshine 用 RoPE 编码器—解码器与变长、不补零的训练方式，把端侧实时转录的计算花在真实语音上。官方论文报告转写 10 秒音频时计算量约为 Whisper tiny-en 的 1/5。本文对照 2026 年 Moonshine Voice 流式新模型与 ManySpeech 旧版 tiny/base ONNX，厘清语言、许可和实时能力，避免混用两代模型。

ASRMoonshine端侧AI+4[阅读全文](/manyspeech/blog/post-009)05模型图鉴2026.11.01## [MedASR：Google 的 105M 医疗听写模型，以及本地部署前必须弄清的边界](/manyspeech/blog/post-008)

MedASR 是 Google Health AI Developer Foundations 的 105M 参数 Conformer 模型，基于约 5,000 小时去标识化医生口述训练。官方报告在胸部 X 光口述上 WER 为 5.2%，但它是英语医疗听写专用模型，适用 HAI-DEF 条款而非 Apache/MIT。本文同时梳理 ManySpeech 的 medasr-onnx 用法、隐私合规与人工复核清单。

ASRMedAsr医疗语音+4[阅读全文](/manyspeech/blog/post-008)06模型图鉴2026.10.24## [K2TransducerAsr 与 Zipformer：为实时语音而生的流式识别引擎](/manyspeech/blog/post-007)

K2TransducerAsr 背后是 k2-fsa 的 icefall 训练生态与 sherpa-onnx 部署生态。Zipformer 以类 U-Net 多尺度编码器、BiasNorm、Swoosh 激活与 ScaledAdam 优化器降低计算与内存开销。本文介绍 Transducer/CTC 的差别、ManySpeech 在线与离线模型版图、2pass 双流融合，以及实时字幕选型的关键边界。

ASRK2Zipformer+4[阅读全文](/manyspeech/blog/post-007)←0102→第 1 / 2 页