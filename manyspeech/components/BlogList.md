# 

# 博客

### [X-ASR-zh-en：轻量高精度中英双语离线流式语音识别模型](/manyspeech/blog/post-001)

2026-06-02#ASR#K2#语音识别#中英双语#流式识别#开源模型X-ASR-zh-en 是由上海交通大学联合复旦、华科等高校研发的超轻量中英双语语音识别模型。仅 0.16B 参数量，支持流式/离线双模式统一推理，原生适配中英混杂识别、自动标点与大小写规整。纯 CPU 部署，基于 Apache 2.0 开源，免费商用。

[阅读全文 →](/manyspeech/blog/post-001)### [Fun-ASR-Nano-2512：千万小时真实语音训练的800M参数语音识别大模型](/manyspeech/blog/post-002)

2026-06-04#ASR#语音识别#Fun-ASR#多语言#通义实验室#轻量化部署Fun-ASR-Nano-2512 是由通义实验室推出的端到端语音识别轻量大模型。仅 800M 参数量，基于数千万小时真实语音训练，支持中、英、日及7种方言、26种口音，原生适配远场高噪识别、音乐背景歌词识别与低延迟实时转录。纯 GPU/CPU 灵活部署，开源可商用。

[阅读全文 →](/manyspeech/blog/post-002)### [FireRedASR2-AED：轻量高精度中英双语语音识别模型](/manyspeech/blog/post-003)

2026-06-05#ASR#语音识别#FireRedASR#中英双语#方言识别#端到端模型FireRedASR2-AED 是由小红书 FireRedTeam 推出的第二代工业级语音识别模型。仅 1B+ 参数量，支持普通话、20 余种方言/口音、英语及中英混输，原生支持字级时间戳与歌声识别。在 AISHELL-1 上 CER 仅 0.57%，方言平均 CER 11.67%，提供 PyTorch 官方模型及社区 ONNX 量化版本，Apache 2.0 开源可商用。

[阅读全文 →](/manyspeech/blog/post-003)### [cohere-transcribe-03-2026：2B参数高性能多语种语音识别模型](/manyspeech/blog/post-004)

2026-09-23#ASR#语音识别#cohere-transcribe#多语种识别#端到端模型cohere-transcribe-03-2026 是由 Cohere Labs 推出的高性能端到端语音识别模型。2B 参数量，支持 14 种语言，覆盖中文普通话、英语、日语、阿拉伯语等欧亚中东语种，原生支持标点输出与长音频自动分块。英文综合评测 WER 仅 5.42%，提供 PyTorch 官方权重及社区 ONNX 量化版本，Apache 2.0 开源可商用。模型无内置语种自动检测，推理需手动指定语言，不原生输出时间戳与说话人分离。

[阅读全文 →](/manyspeech/blog/post-004)### [Dolphin：面向东方语言的 0.1B / 0.4B 多语种语音识别模型](/manyspeech/blog/post-005)

2026-10-08#ASR#Dolphin#多语种识别#东方语言#语音识别#开源模型#ONNXDolphin 由 Dataocean AI 与清华大学联合研发，覆盖 40 种东方语言与 22 种中国方言，训练数据超过 21 万小时。base/small 分别约 0.1B/0.4B 参数，采用 E-Branchformer 编码器与联合 CTC-Attention 架构。本文梳理官方规格、能力边界，以及 ManySpeech 中 DolphinAsr ONNX 的 INT8/opt 选型与字幕命令。

[阅读全文 →](/manyspeech/blog/post-005)### [FunASR 家族：Paraformer 与 SenseVoice，怎样把速度、时间戳和富文本放进同一张选型表](/manyspeech/blog/post-006)

2026-10-16#ASR#FunASR#Paraformer#SenseVoice#SeACo#语音识别#开源模型FunASR 不只是一个模型名：Paraformer 以 CIF predictor 与 GLM sampler 实现非自回归并行识别，SeACo-Paraformer 面向中文热词，SenseVoiceSmall 则提供五语种与情感、音频事件等富文本能力。本文对照官方论文与 ManySpeech 模型表，讲清训练数据、速度结论、许可边界和离线/流式/2pass 的使用方法。

[阅读全文 →](/manyspeech/blog/post-006)← 上一页12下一页 →