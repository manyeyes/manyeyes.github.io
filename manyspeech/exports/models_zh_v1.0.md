## v1.0/zh/models/getting-started/index.md

# 模型库：从任务出发，找到能运行的那一个

ManySpeech 模型库收录的是**可被 ManySpeech CLI 与组件加载的 ONNX 模型**。它们来自不同的上游研究团队与训练社区，经过转换、量化与推理适配后，统一成一套模型名、下载地址与命令行用法。你不需要先记住所有模型名，按下面的路径从任务出发即可。

## 一、按任务进入

| 你要做的事 | 去哪里 | 你会找到 |
| :--- | :--- | :--- |
| 把音频或麦克风语音转成文字、字幕 | [语音识别（ASR）](../asr/index.md) | Paraformer、Fun-ASR、Whisper、Parakeet、Zipformer、Dolphin、Moonshine、WeNet、FireRedASR、MedASR、Cohere Transcribe 等系列 |
| 在长音频里只保留有人声的片段 | [语音端点检测（VAD）](../vad/index.md) | FSMN-VAD 与 Silero-VAD，可用于 ASR 前置，也可独立运行 |
| 给没有标点的文本补标点 | [标点符号处理（PUNC）](../punc/index.md) | CT-Transformer 与 FireRedPunc 系列 |
| 查看语音生成与音频分离的规划 | [语音生成（TTS）](../tts/index.md) · [音频分离与增强](../audio-sep/index.md) | 当前文档为功能规划说明；CLI 的可用模型仍以 ASR、VAD、PUNC 为主 |

> 模型库中的 `int8`、`kv`、`opt` 等后缀表示不同的量化或推理优化版本；`--model` 指定主模型，`--vad` / `--punc` 指定前置与后处理模型，`--model2` 用于 2pass 副模型。

## 二、先分清三种“模型”

阅读模型页时，很容易把三层东西混为一谈：

1. **上游原始模型**：例如 OpenAI Whisper、NVIDIA Parakeet、Google MedASR、阿里 Paraformer。它们的规格、论文、训练数据与原许可，以各自官方仓库和模型卡为准。
2. **ManySpeech ONNX 转换版**：托管在 ModelScope 的 `manyeyes/...` 模型页，提供 ONNX 文件、量化版本以及 ManySpeech 能加载的配置。它们是社区导出产物，能力可能与上游完整运行时不同，许可也要以转换页为准。
3. **站内博客的模型图鉴**：我们不只复述论文，而是把“上游官方发布了什么”“ManySpeech 实际提供了什么”“在你的场景里应该怎么用”分开写清楚。你可以在[博客](/blog/)中按“模型图鉴”筛选。

## 三、读懂模型表的五列

| 列 | 你应该怎么用 |
| :--- | :--- |
| **模型名称** | 复制完整名称给 `--model`；注意 `int8`、`opt`、`timestamp`、`kv` 等后缀会改变资源占用与输出能力 |
| **类型** | `流式` 对应麦克风/低延迟；`非流式` 对应完整音频的精度优先；ManySpeech 还支持 `2pass` 组合 |
| **支持语言** | 中文、英文、粤语、日文、韩文、欧洲 25 语种、40 种东方语言等；专用模型通常比“大而全”更准 |
| **标点 / 时间戳** | 是模型原生能力，不等于 CLI 最终输出。CLI 默认会接标点模型；SRT/VTT 需要时间信息，Model 表写“否”时往往要靠分段 |
| **下载地址** | 点进 ModelScope 模型页核对文件列表、版本、许可与来源；首次使用 `--model` 时 CLI 会自动下载 |

## 四、按场景选型的三条最短路径

### 路径 A：中文长音频、会议、访谈

优先看 **Fun-ASR-Nano** 与 **FireRedASR2-AED** 的更新文章，再对照 **Paraformer timestamp** 的成熟离线组合。对噪声、方言、热词与字幕时间戳有不同侧重时，先在小样本上做 A/B。

- [Fun-ASR-Nano：800M 参数、多方言与远场识别](/blog/post-002)
- [FireRedASR2-AED：中英双语、方言与字级时间戳](/blog/post-003)
- [FunASR 家族：Paraformer 与 SenseVoice 怎么选](/blog/post-006)

### 路径 B：麦克风实时识别与 2pass

关注 **K2TransducerAsr / Zipformer online**、**Paraformer online** 与 **WeNet U2++ online**；再把离线模型作为 `--model2` 做 2pass 精修。对 160ms / 480ms 档位有要求时，可查看 K2 模型表中的 X-ASR 条目。

- [K2TransducerAsr 与 Zipformer：流式引擎](/blog/post-007)
- [WeNet 与 U2++：统一两遍解码](/blog/post-011)
- [X-ASR-zh-en：0.16B 中英双语流式/离线模型](/blog/post-001)

### 路径 C：多语种、英文与低资源端侧

- [Whisper 与 Distil-Whisper：多语种基线与 ONNX 版本选择](/blog/post-012)
- [Parakeet-TDT：英文高吞吐与 25 种欧洲语言](/blog/post-010)
- [Dolphin：面向东方语言的 40 语种与 22 方言](/blog/post-005)
- [Cohere Transcribe：2B、14 语种、长音频](/blog/post-004)
- [Moonshine：面向端侧短语音的轻量模型](/blog/post-009)
- [MedASR：105M 医疗听写模型及其边界](/blog/post-008)

## 五、下一步

- 还没有安装？先读[安装指南](/cli/getting-started/installation)与[第一次使用](/cli/getting-started/first-use)。
- 想快速按语言、实时性、硬件与时间戳筛选？打开[模型选型指南](/cli/models/selection-guide/)。
- 想理解每个模型的论文、指标与限制？浏览[全部博客](/blog/)。


---

## v1.0/zh/models/asr/index.md

# 语音识别模型总览

ManySpeech 当前提供 **11 个 ASR 模型家族**：从专注东方语言的 Dolphin，到中文生态的 FunASR / Fun-ASR / FireRedASR，再到实时流式的 Zipformer、经典两遍解码的 WeNet，以及覆盖全球多语种的 Whisper、Parakeet、Cohere Transcribe 和垂直医疗的 MedASR。

下面这张表回答三个问题：**每个系列最擅长什么？它覆盖哪些语言和模式？想深入了解时读哪篇官方资料与站内解读？** 具体参数、显存/内存与每个文件名的对应关系，请进入各系列模型页。

| 系列 | 最值得关注的特点 | 语言、模式与输出 | 站内模型页 | 深度解读 |
| :--- | :--- | :--- | :--- | :--- |
| **Dolphin** | 40 种东方语言 + 22 种中国方言；E-Branchformer + 联合 CTC-Attention；base 0.1B / small 0.4B | 多语种、非流式；支持时间戳，不原生输出标点 | [DolphinAsr](./dolphin) | [Dolphin 模型图鉴](/blog/post-005) |
| **FunASR** | Paraformer 非自回归并行解码；SeACo-Paraformer 中文热词；SenseVoiceSmall 五语种、情感与音频事件等富文本能力 | 中/英/粤/日/韩；Paraformer 有 offline 与 online，SenseVoice 为非流式；部分 Paraformer 版本带时间戳 | [FunASR 系列](./funasr) | [FunASR 家族：Paraformer 与 SenseVoice](/blog/post-006) |
| **Fun-ASR** | 通义实验室新一代端到端大模型；Nano 约 800M，多方言/口音、远场与音乐背景歌词识别；另有 MLT 多语种 | 中/英/日及方言，MLT 覆盖 31 种多语言；非流式；ManySpeech 导出支持标点与时间戳 | [Fun-ASR 系列](./fun-asr) | [Fun-ASR-Nano：800M 真实语音模型](/blog/post-002) |
| **K2TransducerAsr** | k2-fsa / icefall + sherpa-onnx 生态；LSTM、Conformer、Zipformer 与 CTC 分支；大量中英及多语种模型 | 中/英/粤/韩/泰/日/俄/越等；同时有 online 与 offline；多数不原生输出标点与时间戳 | [K2TransducerAsr 系列](./k2) | [K2TransducerAsr 与 Zipformer：流式引擎](/blog/post-007) · [X-ASR-zh-en](/blog/post-001) |
| **FireRedAsr** | 小红书 FireRedTeam 的 AED 系列；v1/v2 中英双语；v2 覆盖 20+ 方言/口音、字级时间戳与歌声识别 | 中文、英文及方言；非流式；v2 支持时间戳，部分版本带 KV 优化 | [FireRedAsr 系列](./fireredasr) | [FireRedASR2-AED 模型解读](/blog/post-003) |
| **MedAsr** | Google HAI-DEF 的 105M Conformer 医疗听写专用模型；约 5,000 小时去标识化医生口述 | 英文医疗听写；非流式；站内表标注无原生标点与时间戳；适用 HAI-DEF 条款 | [MedAsr 系列](./medasr) | [MedASR：105M 医疗听写模型与边界](/blog/post-008) |
| **moonshine** | 面向端侧/实时命令的 Encoder-Decoder Transformer，RoPE 与不补零的变长输入；tiny/base 与多语种导出 | 英文及 zh/vi/uk/ko/ja/ar/fr 等；非流式；支持标点、不原生输出时间戳 | [moonshine 系列](./moonshine) | [Moonshine：端侧 ASR 怎样花好每一毫秒](/blog/post-009) |
| **Parakeet** | NVIDIA FastConformer + TDT 高吞吐架构；v2 英文、v3 欧洲 25 语种；另有 110M TDT-CTC 与日文 0.6B 混合版 | 英文/25 种欧洲语言/日文；非流式；支持标点、大小写和时间戳 | [Parakeet 系列](./parakeet) | [Parakeet-TDT：NVIDIA 的 0.6B 高吞吐家族](/blog/post-010) |
| **WeNet** | 生产导向的 U2 / U2++ 统一两遍框架；Conformer 流式与非流式模型；经典、轻量 | 中文 AISHELL / WenetSpeech、英文 GigaSpeech；online 与 offline；站内表未标注原生标点与时间戳 | [WeNet 系列](./wenet) | [WeNet 与 U2++：一个模型照顾两端](/blog/post-011) |
| **Whisper** | OpenAI 大规模弱监督模型；tiny→large 与 turbo；Distil-Whisper 英文蒸馏加速；社区多语种/粤语/中文微调 | 多语种（约 99/106 种口径）、英文专用与 Distil 英文版；非流式；支持标点与时间戳；部分带 KV 加速 | [Whisper 系列](./whisper) | [Whisper 与 Distil-Whisper：ONNX 选型清单](/blog/post-012) |
| **cohere-transcribe** | Cohere Labs 从零训练的专用 ASR；2B 参数、14 语种、长音频自动分块、高吞吐 | 14 种欧亚中东语言；非流式为 ManySpeech 导出；不支持自动语种检测、原生时间戳或说话人分离 | [cohere-transcribe 系列](./cohere-transcribe) | [cohere-transcribe：2B 多语种模型](/blog/post-004) |

## 怎么快速缩小范围

1. **先定语言**：中文长音频优先看 Fun-ASR / FireRedASR / Paraformer；实时看 Paraformer online / Zipformer / WeNet；英语和欧洲多语种看 Parakeet / Whisper / Dolphin；医疗英语单独看 MedASR。
2. **再定模式**：麦克风与低延迟看 `online`；文件归档与高精度看 `offline`；既要实时又要最终质量，用 `2pass` 组合 online + offline。
3. **最后核对输出**：要 SRT/VTT，优先选带时间戳的 Paraformer、FireRedASR、Whisper、Parakeet、Dolphin 等；做实时标点与热词时，再用 `--punc` 或专门的 SeACo 模型补齐。

> 所有模型名请以[模型选型指南](/cli/models/selection-guide/asr)与各 ModelScope 模型页的最新列表为准。本文表格中“原生”指模型本身输出的能力，不代表 ManySpeech CLI 的最终输出格式；ManySpeech 默认还会进行标点等后处理。


---

## v1.0/zh/models/asr/cohere-transcribe.md

# cohere-transcribe 系列
> **说明**
>
> - License: Apache 2.0，支持商用、二次分发
> - 基础模型源自 [`CohereLabs/cohere-transcribe-03-2026`](https://huggingface.co/CohereLabs/cohere-transcribe-03-2026)，**2B参数 Conformer 编码器 + 轻量Transformer解码器**，从零开始训练，使用50万小时精选音频文本对训练；同参数量下推理吞吐最高可达同类模型3倍
> - 输入预处理：音频自动重采样至16kHz，多通道立体声自动平均转为单声道，输出log-Mel频谱；长音频支持自动分块拼接，可处理小时级长音频
> - 输出特性：模型**默认开启标点，可通过参数关闭标点输出**
> - 能力限制：**不自带时间戳、说话人分离、自动语种识别**，推理前必须手动指定目标语种；混合语种音频识别效果不稳定；容易将背景噪声识别为文本，建议搭配VAD语音活动检测使用
> - 模型性能：在官方ASR榜单综合平均WER为5.42%，在会议、长音频等场景具备优秀识别效果，优于Whisper Large v3等主流开源ASR模型
> - 生态支持：原生支持Transformers、vLLM、MLX、Rust、WebGPU，支持浏览器、Apple Silicon、服务端多平台部署

完整支持语言及区域编码对照：
```
zh-CN: 中文(普通话)
en-US: 英语(美式)，en-GB: 英语(英式)
fr-FR: 法语(法国)
de-DE: 德语(德国)
it-IT: 意大利语(意大利)
es-ES: 西班牙语(西班牙)
pt-PT: 葡萄牙语(葡萄牙)
el-GR: 希腊语(希腊)
nl-NL: 荷兰语(荷兰)
pl-PL: 波兰语(波兰)
ja-JP: 日语
ko-KR: 韩语
vi-VN: 越南语
ar-GLA: 阿拉伯语，ar-MA: 阿拉伯语(摩洛哥)，ar-SA: 阿拉伯语(沙特)，ar-EG: 阿拉伯语(埃及)，ar-KW: 阿拉伯语(科威特)，ar-LY: 阿拉伯语(利比亚)，ar-JO: 阿拉伯语(约旦)，ar-AE: 阿拉伯语(阿联酋)，ar-LVT: 阿拉伯语(黎凡特)
```

### cohere-transcribe 模型
| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | 下载地址 |
| ----------------------------- | --- | ---- | -- | --- | ------------------------------------------------------------------------------------- |
| cohere-transcribe-03-2026-int8-onnx | 非流式 | 14语种 | 可开关 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/cohere-transcribe-03-2026-int8-onnx) |


---

## v1.0/zh/models/asr/dolphin.md

# DolphinAsr 系列

> **说明**  
> - License: Apache 2.0
> - `opt`：优化版本，将音频特征提取模块移出模型，降低推理开销  
> - 完整支持语言及区域编码对照：
> ```
> zh-CN: 中文(普通话)，zh-TW: 中文(台湾)，zh-WU: 中文(吴语)，zh-SICHUAN: 中文(四川话)，zh-SHANXI: 中文(山西话)，zh-ANHUI: 中文(安徽话)，zh-TIANJIN: 中文(天津话)，zh-NINGXIA: 中文(宁夏话)，zh-SHAANXI: 中文(陕西话)，zh-HEBEI: 中文(河北话)，zh-SHANDONG: 中文(山东话)，zh-GUANGDONG: 中文(广东话)，zh-SHANGHAI: 中文(上海话)，zh-HUBEI: 中文(湖北话)，zh-LIAONING: 中文(辽宁话)，zh-GANSU: 中文(甘肃话)，zh-FUJIAN: 中文(福建话)，zh-HUNAN: 中文(湖南话)，zh-HENAN: 中文(河南话)，zh-YUNNAN: 中文(云南话)，zh-MINNAN: 中文(闽南语)，zh-WENZHOU: 中文(温州话)
> ja-JP: 日语，th-TH: 泰语，ru-RU: 俄语，ko-KR: 韩语，id-ID: 印度尼西亚语，vi-VN: 越南语
> ct-NULL: 粤语，ct-HK: 粤语(香港)，ct-GZ: 粤语(广东)
> hi-IN: 印地语，ur-IN: 乌尔都语(印度)，ur-PK: 乌尔都语，ms-MY: 马来语，uz-UZ: 乌兹别克语
> ar-MA: 阿拉伯语(摩洛哥)，ar-GLA: 阿拉伯语，ar-SA: 阿拉伯语(沙特)，ar-EG: 阿拉伯语(埃及)，ar-KW: 阿拉伯语(科威特)，ar-LY: 阿拉伯语(利比亚)，ar-JO: 阿拉伯语(约旦)，ar-AE: 阿拉伯语(阿联酋)，ar-LVT: 阿拉伯语(黎凡特)
> fa-IR: 波斯语，bn-BD: 孟加拉语
> ta-SG: 泰米尔语(新加坡)，ta-LK: 泰米尔语(斯里兰卡)，ta-IN: 泰米尔语(印度)，ta-MY: 泰米尔语(马来西亚)
> te-IN: 泰卢固语，ug-NULL: 维吾尔语，ug-CN: 维吾尔语，gu-IN: 古吉拉特语
> my-MM: 缅甸语，tl-PH: 塔加洛语，kk-KZ: 哈萨克语，or-IN: 奥里亚语，ne-NP: 尼泊尔语
> mn-MN: 蒙古语，km-KH: 高棉语，jv-ID: 爪哇语，lo-LA: 老挝语，si-LK: 僧伽罗语
> fil-PH: 菲律宾语，ps-AF: 普什图语，pa-IN: 旁遮普语，kab-NULL: 卡拜尔语
> ba-NULL: 巴什基尔语，ks-IN: 克什米尔语，tg-TJ: 塔吉克语，su-ID: 巽他语
> mr-IN: 马拉地语，ky-KG: 吉尔吉斯语，az-AZ: 阿塞拜疆语
> ```

### DolphinAsr-base 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| DolphinAsr-base-onnx | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-onnx) |
| DolphinAsr-base-int8-onnx | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-int8-onnx) |
| DolphinAsr-base-onnx-opt | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-onnx-opt) |
| DolphinAsr-base-int8-onnx-opt | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-int8-onnx-opt) |

### DolphinAsr-small 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| DolphinAsr-small-onnx | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-small-onnx) |
| DolphinAsr-small-int8-onnx | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-small-int8-onnx) |
| DolphinAsr-small-onnx-opt | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-small-onnx-opt) |
| DolphinAsr-small-int8-onnx-opt | 非流式 | 多语种 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-small-int8-onnx-opt) |

---

## v1.0/zh/models/asr/funasr.md

# FunASR 系列

### Paraformer 中英模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| paraformer-large-zh-en-onnx-offline | 非流式 | 中文(zh), 英文(en) | 否 | 否 | [huggingface](https://huggingface.co/manyeyes/speech_paraformer-large_asr_nat-zh-cn-16k-common-vocab8404-onnx), [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-en-onnx-offline) |
| paraformer-large-zh-en-timestamp-onnx-offline | 非流式 | 中文、英文 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-en-timestamp-onnx-offline) |
| paraformer-large-en-onnx-offline | 非流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-en-onnx-offline) |
| paraformer-large-zh-en-onnx-online | 流式 | 中文、英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-en-onnx-online) |

### Paraformer 粤/中英多语言模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| paraformer-large-zh-yue-en-timestamp-onnx-offline-dengcunqin-20240805 | 非流式 | 中、粤、英 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-yue-en-timestamp-onnx-offline-dengcunqin-20240805) |
| paraformer-large-zh-yue-en-onnx-offline-dengcunqin-20240805 | 非流式 | 中、粤、英 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-yue-en-onnx-offline-dengcunqin-20240805) |
| paraformer-large-zh-yue-en-onnx-online-dengcunqin-20240208 | 流式 | 中、粤、英 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-yue-en-onnx-online-dengcunqin-20240208) |

### SeACo-Paraformer 热词定制模型

SeACoParaformer是阿里巴巴语音实验室提出的新一代热词定制化非自回归语音识别模型。相比于上一代基于CLAS的热词定制化方案，SeACoParaformer解耦了热词模块与ASR模型，通过后验概率融合的方式进行热词激励，使激励过程可见可控，并且热词召回率显著提升。

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| paraformer-seaco-large-zh-timestamp-onnx-offline | 非流式 | 中文,支持热词定制 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-seaco-large-zh-timestamp-onnx-offline) |

### SenseVoice 模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| sensevoice-small-onnx | 非流式 | 中、粤、英、日、韩 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/sensevoice-small-onnx) |
| sensevoice-small-int8-onnx | 非流式 | 中、粤、英、日、韩 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/sensevoice-small-int8-onnx) |
| sensevoice-small-wenetspeech-yue-onnx | 非流式 | 粤、中、英、日、韩 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/sensevoice-small-wenetspeech-yue-onnx) |
| sensevoice-small-wenetspeech-yue-int8-onnx | 非流式 | 粤、中、英、日、韩 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/sensevoice-small-wenetspeech-yue-int8-onnx) |
| sensevoice-small-split-embed-onnx | 非流式 | 中、粤、英、日、韩 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/sensevoice-small-split-embed-onnx) |


---

## v1.0/zh/models/asr/fun-asr.md

# Fun-ASR 系列

> **说明**  
> - 模型背景：由通义实验室推出的**端到端语音识别大模型**，基于数千万小时真实语音数据训练，具备强上下文理解与行业适配能力  
> - 功能特性：全系**非流式、支持标点、支持时间戳**，支持低延迟实时转写，远场高噪声场景识别准确率可达93%  
> - 版本标识释义：  
>   - `int8`：INT8 量化版本，体积更小、推理速度更快、适合端侧部署  
>   - `LLM`：大模型增强版，上下文理解更强，抑制识别幻觉  
>   - `CTC`：经典 CTC 架构轻量版，推理轻量化  
>   - `MLT`：多语言通用版，覆盖31种语言  
>   - `split-adaptor`：特征适配模块分离部署版本
> - 语种与能力说明：  
>   - **Fun-ASR-Nano**：支持中文、英文、日语；7种方言（吴语、粤语、闽语、客家话、赣语、湘语、晋语）；26种地方口音（河南、山西、湖北、四川、重庆、云南、贵州、广东、广西、陕西、河北、山东、安徽、天津、宁夏、辽宁、甘肃、湖南、黑龙江、吉林、内蒙古、江苏、浙江、福建、江西、海南）；额外支持歌词识别、说唱语音识别  
>   - **Fun-ASR-MLT-Nano**：共支持31种语言：中文、英文、粤语、日语、韩语、越南语、印尼语、泰语、马来语、菲律宾语、阿拉伯语、印地语、保加利亚语、克罗地亚语、捷克语、丹麦语、荷兰语、爱沙尼亚语、芬兰语、希腊语、匈牙利语、爱尔兰语、拉脱维亚语、立陶宛语、马耳他语、波兰语、葡萄牙语、罗马尼亚语、斯洛伐克语、斯洛文尼亚语、瑞典语  
> - 行业优势：在教育、金融等垂直领域表现优异，可精准识别专业术语，有效抑制幻觉生成与语言混淆问题

### Fun-ASR-Nano 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Fun-ASR-Nano-2512-LLM-onnx | 非流式 | 中、英、日语；含7种方言+26种地方口音 + 歌词/说唱识别 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-LLM-onnx) |
| Fun-ASR-Nano-2512-LLM-int8-onnx | 非流式 | 同上 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-LLM-int8-onnx) |
| Fun-ASR-Nano-2512-LLM-split-adaptor-onnx | 非流式 | 同上 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-LLM-split-adaptor-onnx) |
| Fun-ASR-Nano-2512-LLM-split-adaptor-int8-onnx | 非流式 | 同上 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-LLM-split-adaptor-int8-onnx) |
| Fun-ASR-Nano-2512-CTC-onnx | 非流式 | 同上 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-CTC-onnx) |
| Fun-ASR-Nano-2512-CTC-int8-onnx | 非流式 | 同上 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-CTC-int8-onnx) |

### Fun-ASR-MLT-Nano 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Fun-ASR-MLT-Nano-2512-onnx | 非流式 | 31种多语言 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-MLT-Nano-2512-onnx) |
| Fun-ASR-MLT-Nano-2512-int8-onnx | 非流式 | 31种多语言 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-MLT-Nano-2512-int8-onnx) |


---

## v1.0/zh/models/asr/k2.md

# K2TransducerAsr 系列

### 流式模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| k2transducer-lstm-en-onnx-online-csukuangfj-20220903 | 流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-lstm-en-onnx-online-csukuangfj-20220903) |
| k2transducer-lstm-zh-onnx-online-csukuangfj-20221014 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-lstm-zh-onnx-online-csukuangfj-20221014) |
| k2transducer-zipformer-en-onnx-online-weijizhuang-20221202 | 流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-en-onnx-online-weijizhuang-20221202) |
| k2transducer-zipformer-en-onnx-online-zengwei-20230517 | 流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-en-onnx-online-zengwei-20230517) |
| k2transducer-zipformer-multi-zh-hans-onnx-online-20231212 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-multi-zh-hans-onnx-online-20231212) |
| k2transducer-zipformer-ko-onnx-online-johnbamma-20240612 | 流式 | 韩文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ko-onnx-online-johnbamma-20240612) |
| k2transducer-zipformer-ctc-small-zh-onnx-online-20250401 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ctc-small-zh-onnx-online-20250401) |
| k2transducer-zipformer-large-zh-onnx-online-yuekai-20250630 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-large-zh-onnx-online-yuekai-20250630) |
| k2transducer-zipformer-xlarge-zh-onnx-online-yuekai-20250630 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-xlarge-zh-onnx-online-yuekai-20250630) |
| k2transducer-zipformer-ctc-large-zh-onnx-online-yuekai-20250630 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ctc-large-zh-onnx-online-yuekai-20250630) |
| k2transducer-zipformer-ctc-xlarge-zh-onnx-online-yuekai-20250630 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ctc-xlarge-zh-onnx-online-yuekai-20250630) |
| k2transducer-zipformer-x-asr-zh-en-160ms-onnx-online-20260601 | 流式 | 中英文 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-x-asr-zh-en-160ms-onnx-online-20260601) |
| k2transducer-zipformer-x-asr-zh-en-480ms-onnx-online-20260601 | 流式 | 中英文 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-x-asr-zh-en-480ms-onnx-online-20260601) |

### 非流式模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| k2transducer-conformer-en-onnx-offline-csukuangfj-20220513 | 非流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-conformer-en-onnx-offline-csukuangfj-20220513) |
| k2transducer-conformer-zh-onnx-offline-luomingshuang-20220727 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-conformer-zh-onnx-offline-luomingshuang-20220727) |
| k2transducer-zipformer-en-onnx-offline-yfyeung-20230417 | 非流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-en-onnx-offline-yfyeung-20230417) |
| k2transducer-zipformer-large-en-onnx-offline-zengwei-20230516 | 非流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-large-en-onnx-offline-zengwei-20230516) |
| k2transducer-zipformer-small-en-onnx-offline-zengwei-20230516 | 非流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-small-en-onnx-offline-zengwei-20230516) |
| k2transducer-zipformer-zh-onnx-offline-wenetspeech-20230615 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-zh-onnx-offline-wenetspeech-20230615) |
| k2transducer-zipformer-zh-onnx-offline-multi-zh-hans-20230902 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-zh-onnx-offline-multi-zh-hans-20230902) |
| k2transducer-zipformer-zh-en-onnx-offline-20231122 | 非流式 | 中英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-zh-en-onnx-offline-20231122) |
| k2transducer-zipformer-cantonese-onnx-offline-20240313 | 非流式 | 粤语 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-cantonese-onnx-offline-20240313) |
| k2transducer-zipformer-th-onnx-offline-yfyeung-20240620 | 非流式 | 泰语 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-th-onnx-offline-yfyeung-20240620) |
| k2transducer-zipformer-ja-onnx-offline-reazonspeech-20240801 | 非流式 | 日语 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ja-onnx-offline-reazonspeech-20240801) |
| k2transducer-zipformer-ru-onnx-offline-20240918 | 非流式 | 俄语 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ru-onnx-offline-20240918) |
| k2transducer-zipformer-vi-onnx-offline-20250420 | 非流式 | 越南语 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-vi-onnx-offline-20250420) |
| k2transducer-zipformer-ctc-zh-onnx-offline-20250703 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ctc-zh-onnx-offline-20250703) [github](https://github.moeyy.xyz/https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-zipformer-ctc-zh-int8-2025-07-03.tar.bz2) |
| k2transducer-zipformer-ctc-small-zh-onnx-offline-20250716 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ctc-small-zh-onnx-offline-20250716) |


---

## v1.0/zh/models/asr/fireredasr.md

# FireRedAsr 系列

## FireRedAsr-AED 中英模型（v1）

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| fireredasr-aed-large-zh-en-onnx-offline-20250124 | 非流式 | 中文、英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr-aed-large-zh-en-onnx-offline-20250124) |

## FireRedAsr2-AED 中英模型（v2）

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| fireredasr2-aed-large-zh-en-onnx-offline-20260212 | 非流式 | 中文、英文 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr2-aed-large-zh-en-onnx-offline-20260212) |
| fireredasr2-aed-large-zh-en-int8-onnx-offline-20260212 | 非流式 | 中文、英文 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr2-aed-large-zh-en-int8-onnx-offline-20260212) |
| fireredasr2-aed-large-zh-en-onnx-selfcrosskv-offline-20260212 | 非流式 | 中文、英文 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr2-aed-large-zh-en-onnx-selfcrosskv-offline-20260212) |
| fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskv-offline-20260212 | 非流式 | 中文、英文 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskv-offline-20260212) |
| fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskvstack-offline-20260212 | 非流式 | 中文、英文 | 否 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskvstack-offline-20260212) |


---

## v1.0/zh/models/asr/medasr.md

# MedAsr 系列

> **说明**  
> - 模型架构：基于 **Conformer** 架构，由 Google Health 推出医疗场景专用语音识别模型  
> - 适用场景：适合放射科口述、医患对话、医学病历转录等医疗听写任务  
> - 支持语种：仅 **英语**（美式英语为主）  
> - 模型特点：经约5000小时医疗语音数据预训练，医学专业术语识别能力强；对非标准药名、日期时间类结构化数据识别存在波动，适合二次微调适配业务场景

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| medasr-onnx | 非流式 | 英语 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/medasr-onnx) |

---

## v1.0/zh/models/asr/moonshine.md

# moonshine 系列

### moonshine-tiny 模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| moonshine-tiny-onnx | 非流式 | 英文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-onnx) |
| moonshine-tiny-int8-onnx | 非流式 | 英文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-int8-onnx) |
| moonshine-tiny-en-onnx | 非流式 | 英文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-en-onnx) |
| moonshine-tiny-zh-onnx | 非流式 | 中文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-zh-onnx) |
| moonshine-tiny-zh-int8-onnx | 非流式 | 中文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-zh-int8-onnx) |
| moonshine-tiny-vi-onnx | 非流式 | 越南语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-vi-onnx) |
| moonshine-tiny-vi-int8-onnx | 非流式 | 越南语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-vi-int8-onnx) |
| moonshine-tiny-uk-onnx | 非流式 | 乌克兰语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-uk-onnx) |
| moonshine-tiny-uk-int8-onnx | 非流式 | 乌克兰语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-uk-int8-onnx) |
| moonshine-tiny-ko-onnx | 非流式 | 韩语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ko-onnx) |
| moonshine-tiny-ko-int8-onnx | 非流式 | 韩语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ko-int8-onnx) |
| moonshine-tiny-ja-onnx | 非流式 | 日语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ja-onnx) |
| moonshine-tiny-ja-int8-onnx | 非流式 | 日语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ja-int8-onnx) |
| moonshine-tiny-ar-onnx | 非流式 | 阿拉伯语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ar-onnx) |
| moonshine-tiny-ar-int8-onnx | 非流式 | 阿拉伯语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ar-int8-onnx) |
| moonshine-tiny-fr-onnx | 非流式 | 法语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-fr-onnx) |
| moonshine-tiny-fr-int8-onnx | 非流式 | 法语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-fr-int8-onnx) |

### moonshine-base 模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| moonshine-base-onnx | 非流式 | 英文 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/moonshine-base-onnx) |
| moonshine-base-int8-onnx | 非流式 | 英文 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/moonshine-base-int8-onnx) |
| moonshine-base-en-onnx | 非流式 | 英文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-en-onnx) |
| moonshine-base-zh-onnx | 非流式 | 中文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-zh-onnx) |
| moonshine-base-zh-int8-onnx | 非流式 | 中文 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-zh-int8-onnx) |
| moonshine-base-vi-onnx | 非流式 | 越南语 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/moonshine-base-vi-onnx) |
| moonshine-base-vi-int8-onnx | 非流式 | 越南语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-vi-int8-onnx) |
| moonshine-base-uk-onnx | 非流式 | 乌克兰语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-uk-onnx) |
| moonshine-base-uk-int8-onnx | 非流式 | 乌克兰语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-uk-int8-onnx) |
| moonshine-base-ko-onnx | 非流式 | 韩语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ko-onnx) |
| moonshine-base-ko-int8-onnx | 非流式 | 韩语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ko-int8-onnx) |
| moonshine-base-ja-onnx | 非流式 | 日语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ja-onnx) |
| moonshine-base-ja-int8-onnx | 非流式 | 日语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ja-int8-onnx) |
| moonshine-base-ar-onnx | 非流式 | 阿拉伯语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ar-onnx) |
| moonshine-base-ar-int8-onnx | 非流式 | 阿拉伯语 | 是 | 否 | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ar-int8-onnx) |

---

## v1.0/zh/models/asr/parakeet.md

# Parakeet 系列

> **说明**  
> - 模型架构：基于 NVIDIA **FastConformer-TDT-CTC**（Hybrid 架构）  
> - 系列组成：  
>   - `tdt-0.6b`：标准 TDT 模型，0.6B 参数，支持标点、大写、时间戳  
>   - `tdt_ctc`：结合 CTC 的 TDT 模型（110M / 0.6B 参数），其中 110M 英文和 0.6B 日文模型支持标点  
> - 版本标识：  
>   - `v2`：英文模型，支持标点、大写、时间戳  
>   - `v3` / `multilingual`：多语言模型，支持 25 种欧洲语言，自动语言检测，支持标点、大写、时间戳  
> - 许可协议：随版本与发布渠道变化。当前 NVIDIA NIM 卡标注 v2 为 **NVIDIA Community Model License**、v3 为 **NVIDIA Open Model License**；110M 英文与 0.6B 日文混合模型的 Hugging Face 官方卡标注 **CC-BY-4.0**。以实际下载版本的官方模型卡与 ManySpeech 模型页为准  
> - 适用场景：高吞吐量语音转录、多语言会话 AI、字幕生成、语音分析等

### 1. Parakeet-TDT 英文模型（v2）

> **详细特性**  
> - **支持语言**：英文  
> - **标点与大写**：输出自带标点符号和正确大小写  
> - **时间戳**：支持准确的词级、字符级和片段级时间戳预测  
> - **长音频**：使用全注意力机制，可单次处理最长 24 分钟的音频片段  
> - **架构**：FastConformer 编码器 + TDT 解码器，600M 参数  
> - **输入**：16kHz 单声道 .wav 或 .flac  
> - **输出**：带标点和大写的文本字符串  
> - **性能**：在 Hugging Face ASR 排行榜上 RTFx 达 3386.02（NVIDIA 技术博客口径）  
> - **发布信息**：发布日期 2025-05-01；
> - **许可**：当前 NVIDIA NIM 模型卡为 NVIDIA Community Model License；早期 Hugging Face 模型卡曾标注 CC-BY-4.0，请以实际下载版本的官方卡为准  

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| parakeet-tdt-0.6b-v2-en-onnx | 非流式 | 英文 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt-0.6b-v2-en-onnx) |
| parakeet-tdt-0.6b-v2-en-int8-onnx | 非流式 | 英文 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt-0.6b-v2-en-int8-onnx) |

### 2. Parakeet-TDT 多语言模型（v3）

> **详细特性**  
> - **支持语言**（共 25 种欧洲语言）：保加利亚语（bg）、克罗地亚语（hr）、捷克语（cs）、丹麦语（da）、荷兰语（nl）、英语（en）、爱沙尼亚语（et）、芬兰语（fi）、法语（fr）、德语（de）、希腊语（el）、匈牙利语（hu）、意大利语（it）、拉脱维亚语（lv）、立陶宛语（lt）、马耳他语（mt）、波兰语（pl）、葡萄牙语（pt）、罗马尼亚语（ro）、斯洛伐克语（sk）、斯洛文尼亚语（sl）、西班牙语（es）、瑞典语（sv）、俄语（ru）、乌克兰语（uk）  
> - **自动语言检测**：无需额外提示，模型自动识别音频语言  
> - **标点与大写**：输出自带标点符号和正确大小写  
> - **时间戳**：支持准确的词级和片段级时间戳  
> - **长音频**：在 A100 80GB 上使用全注意力可处理最长 24 分钟音频；使用局部注意力可处理最长 3 小时音频  
> - **架构**：FastConformer 编码器 + TDT 解码器，600M 参数，基于 Granary 数据集（670,000+ 小时音频）训练  
> - **输入**：16kHz 单声道 .wav 或 .flac  
> - **输出**：带标点和大写的文本字符串  
> - **发布信息**：Hugging Face 发布日期 2025-08-14；
> - **许可**：NVIDIA Open Model License  

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| parakeet-tdt-0.6b-v3-multilingual-onnx | 非流式 | 25种欧洲语言（见上方列表） | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt-0.6b-v3-multilingual-onnx) |
| parakeet-tdt-0.6b-v3-multilingual-int8-onnx | 非流式 | 25种欧洲语言（见上方列表） | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt-0.6b-v3-multilingual-int8-onnx) |

### 3. Parakeet-TDT-CTC 英文模型（110M）

> **详细特性**  
> - **模型开发**：由 NVIDIA NeMo 与 Suno.ai 团队联合开发  
> - **架构**：Hybrid FastConformer-TDT-CTC，约 **114M 参数**  
> - **支持语言**：英文  
> - **标点与大写**：✅ 支持 Punctuations and Capitalizations（PnC）  
> - **时间戳**：默认使用 TDT 解码器可输出时间戳；切换至 CTC 解码器则仅输出文本（无时间戳）  
> - **长音频**：使用全注意力，可单次处理最长 **20 分钟**音频  
> - **性能**：在 Hugging Face ASR 评测集上平均 RTFx ~5300（A100）  
> - **输入**：16kHz 单声道 .wav 或 .flac  
> - **输出**：带标点和大写的文本字符串  
> - **许可**：CC-BY-4.0（NVIDIA Hugging Face 官方模型卡）  

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| parakeet-tdt_ctc-110m-en-onnx | 非流式 | 英文 | 是 | 是（TDT解码器） | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt_ctc-110m-en-onnx) |
| parakeet-tdt_ctc-110m-en-int8-onnx | 非流式 | 英文 | 是 | 是（TDT解码器） | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt_ctc-110m-en-int8-onnx) |

> **注意**：ONNX 导出版本可能默认使用 TDT 解码器，因此支持时间戳；具体以实际推理输出为准。若需切换为 CTC 解码器，请参考 NeMo 原生模型的使用说明。

### 4. Parakeet-TDT-CTC 日文模型（0.6B）

> **详细特性**  
> - **模型开发**：由 NVIDIA NeMo 团队开发  
> - **架构**：Hybrid FastConformer-TDT-CTC，**约 0.6B（600M）参数**  
>   - FastConformer：使用 8 倍深度可分离卷积下采样，优化推理速度  
>   - TDT（Token-and-Duration Transducer）：通过联合预测 token 和 duration，可跳过大部分 blank 预测（该模型 duration 最大 4 帧），显著提升推理速度  
> - **支持语言**：日语（Japanese）  
> - **标点**：✅ 支持标点符号（Punctuations）  
> - **时间戳**：默认使用 TDT 解码器可输出时间戳；  
> - **长音频**：未明确说明处理时长  
> - **输入**：16kHz 单声道 .wav 或 .flac  
> - **输出**：带标点的文本字符串  
> - **许可**：CC-BY-4.0（NVIDIA Hugging Face 官方模型卡）  

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| parakeet-tdt_ctc-0.6b-ja-onnx | 非流式 | 日语 | **是** | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt_ctc-0.6b-ja-onnx) |
| parakeet-tdt_ctc-0.6b-ja-int8-onnx | 非流式 | 日语 | **是** | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt_ctc-0.6b-ja-int8-onnx) |

---

> **补充说明**  
> - 标点和时间戳支持情况汇总：  
>   - ✅ **v2 英文模型**：支持标点、大写、时间戳  
>   - ✅ **v3 多语言模型**：支持标点、大写、时间戳  
>   - ✅ **CTC 110M 英文模型**：支持标点、大写；时间戳通过 TDT 解码器支持  
>   - ✅ **CTC 0.6B 日文模型**：支持标点；时间戳暂未确认  
> - 所有 ONNX 模型均适合边缘端和云端部署，int8 版本体积更小、推理更快  
> - 许可协议会随版本与发布渠道更新：当前 NIM 卡中 v2 为 NVIDIA Community Model License、v3 为 NVIDIA Open Model License；110M 与日文 0.6B 官方卡为 CC-BY-4.0。商业使用前请核对实际下载版本的模型卡与 ModelScope 模型页  
> - 日文模型的 TDT duration 为 4 帧，可带来显著推理加速，具体性能指标参考 NVIDIA 官方文档


---

## v1.0/zh/models/asr/wenet.md

# WeNet 系列

### 流式模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| wenet-u2pp-conformer-aishell-onnx-online-20210601 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-aishell-onnx-online-20210601) |
| wenet-u2pp-conformer-wenetspeech-onnx-online-20220506 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-onnx-online-20220506) |
| wenet-u2pp-conformer-wenetspeech-int8-onnx-online-20220506 | 流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-int8-onnx-online-20220506) |
| wenet-u2pp-conformer-gigaspeech-onnx-online-20210728 | 流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-gigaspeech-onnx-online-20210728) |

### 非流式模型

| 模型名称 | 类型 | 支持语言 | 标点 | 时间戳 | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| wenet-u2pp-conformer-aishell-onnx-offline-20210601 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-aishell-onnx-offline-20210601) |
| wenet-u2pp-conformer-wenetspeech-onnx-offline-20220506 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-onnx-offline-20220506) |
| wenet-u2pp-conformer-wenetspeech-int8-onnx-offline-20220506 | 非流式 | 中文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-int8-onnx-offline-20220506) |
| wenet-u2pp-conformer-gigaspeech-onnx-offline-20210728 | 非流式 | 英文 | 否 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-gigaspeech-onnx-offline-20210728) |

---

## v1.0/zh/models/asr/whisper.md

# Whisper 系列

> **说明**  
> 1. 后缀带 `-kv` 代表启用 KV Cache 推理加速  
> 2. 全系模型**支持标点、支持时间戳**，默认输出段落级时间戳，可通过参数开启词级时间戳  
> 3. 语种范围：  
>    - 标准多语言版（tiny/small/medium/large-v1/large-v2）：共支持 **99 种语言**（含中文、粤语、英语、日语、韩语、俄语、阿拉伯语、越南语、乌克兰语等全球主流语种）  
>    - large-v3 / large-v3-turbo 系列：在99种语言基础上扩充低资源语种，总计约 **106 种**，新增：**祖鲁语（zu）、毛利语（mi）、斯瓦希里语（sw）、豪萨语（ha）** 等，对应语种识别效果显著增强  

### whisper-tiny 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | KV | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| whisper-tiny-onnx | 非流式 | 99种多语言 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-tiny-onnx) |
| whisper-tiny-onnx-kv | 非流式 | 99种多语言 | 是 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-tiny-onnx-kv) |
| whisper-tiny-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-tiny-en-onnx) |

### whisper-small 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | KV | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| whisper-small-onnx | 非流式 | 99种多语言 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-small-onnx) |
| whisper-small-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-small-en-onnx) |
| whisper-small-cantonese-onnx | 非流式 | 粤语、中文、英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-small-cantonese-onnx) |

### whisper-medium 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | KV | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| whisper-medium-onnx | 非流式 | 99种多语言 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-medium-onnx) |
| whisper-medium-int8-onnx-kv | 非流式 | 99种多语言 | 是 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-medium-int8-onnx-kv) |
| whisper-medium-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-medium-en-onnx) |
| whisper-medium-yue-onnx-kv | 非流式 | 粤语 | 是 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-medium-yue-onnx-kv) |
| whisper-medium-yue-int8-onnx-kv | 非流式 | 粤语 | 是 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-medium-yue-int8-onnx-kv) |

### whisper-large 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | KV | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| whisper-large-v1-onnx | 非流式 | 99种多语言 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v1-onnx) |
| whisper-large-v2-onnx | 非流式 | 99种多语言 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v2-onnx) |
| whisper-large-v3-onnx | 非流式 | 约106种多语言 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v3-onnx) |
| whisper-large-v3-turbo-onnx | 非流式 | 约106种多语言 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v3-turbo-onnx) |
| whisper-large-v3-turbo-zh-onnx | 非流式 | 中文 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v3-turbo-zh-onnx) |
| whisper-large-v3-turbo-zh-int8-onnx-kv-belle-20241016 | 非流式 | 中文 | 是 | 是 | 是 | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v3-turbo-zh-int8-onnx-kv-belle-20241016) |

### Distil-Whisper 模型

| 模型名称 | 类型 | 支持语种 | 标点 | 时间戳 | KV | 下载地址 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| distil-whisper-small-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-small-en-onnx) |
| distil-whisper-medium-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-medium-en-onnx) |
| distil-whisper-large-v2-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-large-v2-en-onnx) |
| distil-whisper-large-v3-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-large-v3-en-onnx) |
| distil-whipser-large-v3.5-en-onnx | 非流式 | 英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whipser-large-v3.5-en-onnx) |
| distil-whisper-large-v2-multi-hans-onnx | 非流式 | 中文（兼容99种多语言） | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-large-v2-multi-hans-onnx) |
| distil-whisper-small-cantonese-onnx-alvanlii-20240404 | 非流式 | 粤语、中文、英语 | 是 | 是 | 否 | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-small-cantonese-onnx-alvanlii-20240404) |



---

## v1.0/zh/models/vad/index.md

# 语音端点检测（VAD）模型

VAD（Voice Activity Detection）用于找到音频中的有效语音起止点。它既能作为 ASR 的前置步骤，剔除静音与无意义噪声，也能单独通过 `manyspeech vad` 调用，输出语音片段。

## 可用模型

| 模型 | 特点 | 适用场景 | 站内文档 |
| :--- | :--- | :--- | :--- |
| FSMN-VAD | 平衡准确率与速度，ManySpeech 默认选择 | 会议、课程、安静录音 | [FSMN-VAD 系列](./fsmn-vad) |
| Silero-VAD | 对嘈杂环境更鲁棒 | 电话、户外、远场与多人杂谈 | [Silero-VAD 系列](./silero-vad) |

在 ASR 中切换 VAD 使用全局参数 `--vad`，例如 `manyspeech --vad silero-vad-v6-onnx asr -t online -i mic`。更完整的参数与选型说明见[模型选型指南](/cli/models/selection-guide/)。


---

## v1.0/zh/models/vad/fsmn-vad.md

# FSMN-VAD 系列

> **说明**
> - 模型背景：由阿里巴巴达摩院研发的工业级语音活性检测模型，基于 FSMN-Monophone 架构设计，为16k中文通用VAD模型，原生适配 FunASR 框架与 Paraformer-large 长音频场景。
> - 功能特性：依托FSMN结构充分利用上下文信息，推理速度快、时延可控；采用Monophone细分建模单元，提升特征区分能力，降低识别错误。支持音频文件、URL、二进制流、音频数组、wav.scp列表等多种输入，可自定义尾部静音时长、语音噪声阈值等参数；全平台兼容 Linux-x86_64、macOS、Windows，可与ASR、标点模块自由组合使用。
> - 开源仓库：https://github.com/modelscope/FunASR

### 模型列表
| 模型名称 | 说明 | 下载地址 |
| ---- | ---- | ---- |
| alifsmnvad-onnx | 通用标准版，综合表现均衡，默认推荐 | [modelscope](https://modelscope.cn/models/manyeyes/alifsmnvad-onnx) |


---

## v1.0/zh/models/vad/silero-vad.md

# Silero-VAD 系列

> **说明**
> - 模型背景：由开源社区 snakers4 推出的深度学习语音活性检测模型，主流开源VAD方案，适配16kHz音频输入。
> - 功能特性：对语音执行预加重、分帧、加窗等预处理后，通过神经网络学习语音特征，精准区分语音与非语音片段；可根据噪声环境自适应调整检测阈值，在嘈杂场景下表现优异，迭代版本持续优化抗噪能力。
> - 开源仓库：https://github.com/snakers4/silero-vad

### 模型列表
| 模型名称 | 说明 | 下载地址 |
| ---- | ---- | ---- |
| silero-vad-onnx | 基础版本，适用于常规通用场景 | [modelscope](https://modelscope.cn/models/manyeyes/silero-vad-onnx) |
| silero-vad-v5-onnx | V5 迭代版，优化噪声环境适配能力 | [modelscope](https://modelscope.cn/models/manyeyes/silero-vad-v5-onnx) |
| silero-vad-v6-onnx | V6 最新版本，嘈杂环境检测效果更佳 | [modelscope](https://modelscope.cn/models/manyeyes/silero-vad-v6-onnx) |


---

## v1.0/zh/models/punc/index.md

# 标点符号处理模型

标点模型用于识别结果或任意文本的后处理，把缺少标记的连续文本恢复成更易读的句子。ManySpeech 在 ASR 流程中默认启用标点模型，也可以通过 `manyspeech punc` 单独调用。

## 可用模型

| 模型 | 特点 | 站内文档 |
| :--- | :--- | :--- |
| CT-Transformer | 中英文通用、INT8 量化，ManySpeech 默认选择 | [CT-Transformer 系列](./ct-transformer-punc) |
| FireRedPunc | FireRedASR2S 的独立标点模块，基于 BERT，支持中英文双语标点恢复 | [FireRedPunc 系列](./firered-punc) |

常见用法：`manyspeech punc --text "今天天气不错一起去郊游吧"`。如需观察 ASR 模型的原生输出，可在 ASR 命令前传入 `--punc ""` 关闭后处理；更多配置见[模型选型指南](/cli/models/selection-guide/)。


---

## v1.0/zh/models/punc/firered-punc.md

# FireRedPunc 系列

> **说明**
> - 模型背景：FireRedPunc 是 **FireRedASR2S** 一体化语音系统中的独立标点预测模块，基于 BERT 架构开发，专为语音识别后处理场景设计，支持中英文双语标点恢复。
> - 功能特性：该模型综合性能达到业界SOTA水准，**平均F1分数 78.90%**，在多领域中文、英文数据集上均表现出色，适配各类离线、实时语音转写业务。
> - 开源仓库：https://github.com/FireRedTeam/FireRedASR2S

### 模型列表
| 模型名称 | 说明 | 下载地址 |
| ---- | ---- | ---- |
| FireRedPunc-zh-en-onnx | 中英文通用标点预测模型，综合精度优异，SOTA级别表现 | [modelscope](https://modelscope.cn/models/manyeyes/FireRedPunc-zh-en-onnx) |


---

## v1.0/zh/models/punc/ct-transformer-punc.md

# CT-Transformer 系列

> **说明**
> - 模型背景：由阿里巴巴达摩院开源的标点模型，基于 **Controllable Time-delay Transformer（CT-Transformer）** 架构打造，主要用于语音识别结果后处理，完成文本标点预测与恢复。
> - 功能特性：模型由 **Embedding、Encoder、Predictor** 三部分构成：Embedding 融合词向量与位置向量；Encoder 支持 Transformer、Conformer 等多种网络结构；Predictor 负责逐 Token 预测标点类型。针对传统 Transformer 推理时延高、标点结果反复刷新的问题，CT-Transformer 在保证精度不变的前提下实现**可控推理时延**，适配实时业务场景。基于通用领域业务数据集测试：精确率 53.8%、召回率 60.0%、F1 值 56.5%；训练样本总量约 3300 万条。
> - 开源仓库：https://github.com/modelscope/FunASR

**名词释义**
- `int8`：INT8 量化版本，压缩模型体积、加快推理速度，存在小幅精度损耗
- `mge`：针对 MatMul、Gather、Embed 核心层专项量化优化，进一步缩减模型体积，提升加载与推理速度，精度可能略有下降

### 模型列表
| 模型名称 | 词汇量 | 说明 | 下载地址 |
| ---- | ---- | ---- | ---- |
| alicttransformerpunc-zh-en-onnx | 272727 | 标准原版，中英文通用标点模型 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-zh-en-onnx) |
| alicttransformerpunc-zh-en-int8-onnx | 272727 | 标准版 INT8 量化，体积更小、推理提速 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-zh-en-int8-onnx) |
| alicttransformerpunc-zh-en-mge-int8-onnx | 272727 | 标准版 + 核心层MGE优化 + INT8量化，加载、推理速度进一步提升，精度略有下降 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-zh-en-mge-int8-onnx) |
| alicttransformerpunc-large-zh-en-onnx | 471067 | 大参数量原版，标点识别精度更高 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-large-zh-en-onnx) |
| alicttransformerpunc-large-zh-en-int8-onnx | 471067 | 大参数量版 INT8 量化，兼顾精度与推理速度 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-large-zh-en-int8-onnx) |
| alicttransformerpunc-large-zh-en-mge-int8-onnx | 471067 | 大参数量版 + 核心层MGE优化 + INT8量化，综合运行效率最优，精度略有下降 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-large-zh-en-mge-int8-onnx) |


---

## v1.0/zh/models/tts/index.md

# 语音生成（TTS）

> **当前状态：规划中。** 目前 ManySpeech-CLI 的稳定子命令与模型表集中在语音识别（ASR）、语音端点检测（VAD）和标点恢复（PUNC）。TTS 目录先作为后续文本转语音模型的导航位保留；在模型权重、ONNX 导出与 CLI 参数正式发布前，这里不会列出可下载的“占位模型”。

在等待 TTS 模型期间，你可以先浏览：

- [语音识别模型总览](../asr/index.md)：为语音生成绩效评测准备参考转写；
- [模型选型指南](/cli/models/selection-guide/)：了解 ManySpeech 如何组织模型、语言与部署档位；
- [全部博客](/blog/)：阅读已有模型的论文解读与使用边界。


---

## v1.0/zh/models/tts/kokoro.md

# kokoro

待补充。

---

## v1.0/zh/models/tts/vits.md

# vits

待补充。

---

## v1.0/zh/models/tts/indextts.md

# indextts

待补充。

---

## v1.0/zh/models/audio-sep/index.md

# 音频分离与增强

> **当前状态：CLI 中规划中。** ManySpeech 的 .NET 生态已有面向音频分离、降噪与增强的组件方向，但当前 ManySpeech-CLI 模型表与子命令以 ASR、VAD、PUNC 为主，尚未把音频分离列为可直接调用的稳定功能。本目录保留后续导航位，不列出未发布的 ONNX 占位模型。

语音增强与分离通常是 ASR 的前置环节：先降低噪声或分离目标说话人，再送入识别模型。你可以先阅读 [VAD 模型](../vad/index.md)（判断哪里有人说话）以及 [模型选型指南](/cli/models/selection-guide/)中关于 AudioSep 的规划说明；正式模型与命令发布后，本页会同步更新。


---

## v1.0/zh/models/audio-sep/mossformer.md

# mossformer

待补充。

---

## v1.0/zh/models/audio-sep/splitter-voiceprint-sep.md

# splitter-voiceprint-sep

待补充。

---

