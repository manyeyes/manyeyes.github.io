## v1.0/zh/blog/post-001.md

---
title: "X-ASR-zh-en：轻量高精度中英双语离线流式语音识别模型"
date: "2026-06-02"
tags: ["ASR", "语音识别", "中英双语", "开源模型", "轻量化部署"]
excerpt: "X-ASR-zh-en 是由上海交通大学联合复旦、华科等高校研发的超轻量中英双语语音识别模型。仅 0.16B 参数量，支持流式/离线双模式统一推理，原生适配中英混杂识别、自动标点与大小写规整。纯 CPU 部署，基于 Apache 2.0 开源，免费商用。"
sidebar: true
---

# X-ASR-zh-en：轻量高精度中英双语离线流式语音识别模型

## 一、项目背景与研发团队

### 1.1 行业研发背景

在本地离线语音交互、隐私化实时转写、中英双语混合识别的主流需求下，现有开源ASR模型普遍存在适配短板：大参数量模型部署成本高、无法轻量化落地，轻量模型则存在双语识别精度不足、流式与离线推理无法兼容、泛化能力薄弱等问题。针对这些核心痛点，多校科研团队联合研发**X-ASR-zh-en 中英双语离线流式统一ASR模型**，主打超轻量体积、高精度、低延迟、双模式统一适配，可兼顾学术研究与工业轻量化落地需求，为开发者提供低成本、零门槛的双语语音识别解决方案。

### 1.2 研发团队与开源声明

**研发单位**：由上海交通大学、上海创智学院牵头，联合复旦大学、华中科技大学多校科研力量协同迭代打造，是产学研融合的轻量化语音识别开源成果。

**开源协议**：模型基于 **Apache 2.0 开源协议** 正式发布，完全开放权重、源码与部署资源，支持**个人学习、学术研究、免费商业落地**，无额外授权门槛。

## 二、模型整体概述

X-ASR-zh-en 是一款基于 Icefall、K2 框架与 Zipformer Transducer 核心架构打造的轻量化中英双语统一语音识别模型。模型依托**100万小时**开源及采集双语语音数据训练，仅**0.16B 超小参数量**，核心突破为**单模型统一流式实时识别、离线高精度识别双模式推理**，无需切换权重与代码逻辑。

模型原生适配多粒度低延迟推理，提供 160ms / 480ms / 960ms / 1920ms 四种标准切片模式，完美适配不同延迟需求场景，同时原生支持中英混杂识别、自动标点补充与英文大小写规整。依托ONNX量化优化实现纯CPU低延迟推理，无需GPU算力、无需云端数据上传，兼顾极致轻量化部署与高精度识别能力，综合性能远超同级开源轻量ASR模型。

## 三、核心架构与核心能力

### 3.1 底层架构优势

模型采用业界先进的 Zipformer Transducer 高效时序建模架构，相较于传统CNN、RNN架构，具备更强的长时序上下文建模能力，可有效优化长句语音、复杂环境下的识别误差问题。搭配Icefall、K2框架完成精细化训练调度，大幅提升模型收敛稳定性与中英双语泛化能力，是模型能够以极小参数量实现高精度双模式推理的核心架构支撑。

### 3.2 核心功能亮点

- **双模式统一推理**：单模型一套权重，原生兼容实时流式解码、离线整段解码两种模式，全面适配各类语音识别业务场景

- **多粒度低延迟适配**：内置160ms、480ms、960ms、1920ms四档推理切片，灵活适配超低延迟直播、标准会议转写、长音频批量识别等差异化场景

- **原生中英双语能力**：统一双语建模训练，精准支持中英混杂语音识别，自动输出规范标点符号与英文大小写格式

- **零算力依赖部署**：0.16B超轻量参数，支持纯CPU推理，搭配ONNX量化优化，终端、服务器均可快速轻量化部署

- **标准化开源部署**：原生适配 [Sherpa-ONNX](https://github.com/k2-fsa/sherpa-onnx) 官方部署生态，配套完整ONNX推理文件、服务端脚本与测试工具，开箱即用、拓展性极强

## 四、核心性能数据（行业基准测试）

本次评测统一采用贪心搜索解码，以 WER（词错误率）、CER（字错误率）为核心评价指标，数值越低识别精度越高，所有测试结果均为客观可复现的标准基准数据。

### 4.1 通用基准数据集整体性能

|识别模式|切片尺寸|LibriSpeech-Clean|LibriSpeech-Other|GigaSpeech|WenetSpeech-Net|WenetSpeech-Meeting|
|---|---|---|---|---|---|---|
|流式识别|160ms|3.91|10.17|10.97|9.45|12.04|
|流式识别|480ms|3.14|7.57|9.77|7.38|9.31|
|流式识别|960ms|3.12|7.22|9.62|6.96|8.84|
|流式识别|1920ms|2.84|6.47|9.46|6.42|8.03|
|离线识别|-|**2.69**|**5.76**|**9.23**|**5.96**|**7.20**|

*注：加粗数值为当前测试最优精度，离线模式为全局最优结果*

### 4.2 主流开源模型横向对比

在统一基准测试条件下，X-ASR-zh-en 以仅 0.16B 的超小参数量，实现了远超同级轻量模型的识别精度，大幅缩小与大参数量模型的性能差距，在算力成本、部署门槛、识别精度三者间实现极致平衡，落地优势显著。综合误差值为五大通用数据集平均结果，数值越低性能越优。

|排名|模型名称|参数量|综合平均误差|核心特点|
|---|---|---|---|---|
|1|Qwen3-ASR|1.7B|4.882|大参数高精度，算力需求高、部署成本高|
|2|Qwen3-ASR|0.6B|5.702|精度与算力相对均衡|
|3|**X-ASR-zh-en（离线）**|**0.16B**|**6.036**|超轻量、双语统一、零GPU依赖、适配全场景|
|4|SenseVoice-small|0.234B|6.762|通用场景适配，体积更大、精度更低|
|5|VibeVoice-ASR|9B|9.792|超大参数、落地门槛极高|

### 4.3 垂直领域细分性能（中英双语）

模型基于GigaSpeechBench完成12大垂直细分场景专项评测，覆盖多领域专业语音识别场景，在专业词汇密集的细分场景中表现稳定，具备优秀的垂直场景适配能力，可满足细分场景的高精度识别需求。

#### 中文场景垂直领域误差率（CER）

|模式|切片|ARG|AIT|ART|BIO|ECM|ENG|ENT|FIN|HUM|LAW|MED|MIL|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|离线|-|**6.56**|**4.54**|**2.77**|**5.04**|**2.99**|**2.32**|**6.02**|**1.94**|**7.64**|**4.20**|**2.90**|**1.68**|

#### 英文场景垂直领域误差率（WER）

|模式|切片|ARG|AIT|ART|BIO|ECM|ENG|ENT|FIN|HUM|LAW|MED|MIL|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|离线|-|**4.09**|**8.28**|**6.73**|**5.48**|4.12|**4.30**|**12.30**|**4.94**|**6.17**|**10.41**|**5.35**|**5.61**|

## 五、推理部署

X-ASR-zh-en 官方推荐部署 runtime 为 [**Sherpa-ONNX**](https://github.com/k2-fsa/sherpa-onnx)，模型原生适配该开源部署生态，配套完整的ONNX推理文件、服务端脚本与测试工具，可满足专业开发者项目集成、批量推理、WebSocket流式服务等工程化开发场景。为适配不同用户使用需求，本文同时提供官方标准部署方案与轻量化快速体验方案，兼顾工程落地与快速测试需求。

### 5.1 官方标准部署：Sherpa-ONNX 工程部署

项目仓库内置完整的 Sherpa-ONNX 部署资源，包含多尺寸切片模型的ONNX编码、解码、连接权重文件及配套推理脚本，支持CPU轻量化流式服务部署，可快速搭建实时语音识别服务，适配项目二次开发与线上业务落地。

#### 环境部署步骤

下载完整项目资源后，进入部署目录，初始化虚拟环境并安装依赖：

```bash
cd deployment
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

#### 启动流式推理服务

以160ms低延迟模型为例，启动CPU流式识别服务，可自定义端口、线程与解码参数：

```bash
python infer_and_client/sherpa_streaming_server.py \
  --host 0.0.0.0 \
  --port 8766 \
  --tokens models/chunk-160ms-model/tokens.txt \
  --encoder models/chunk-160ms-model/encoder-160ms.onnx \
  --decoder models/chunk-160ms-model/decoder-160ms.onnx \
  --joiner models/chunk-160ms-model/joiner-160ms.onnx \
  --provider cpu \
  --sample-rate 16000 \
  --feature-dim 80 \
  --num-threads 1 \
  --decoding-method greedy_search \
  --model-type zipformer2 \
  --enable-endpoint-detection 0 \
  --text-format none
```

#### 音频文件测试推理

服务启动后，可通过客户端脚本加载本地WAV音频，模拟实时流式推理完成测试：

```bash
python infer_and_client/sherpa_streaming_client.py \
  --server-uri ws://127.0.0.1:8766 \
  --wav /path/to/test.wav \
  --chunk-ms 100 \
  --simulate-realtime 1
```

### 5.2 极简推理：ManySpeech-CLI 命令行（快速体验）

**[ManySpeech](https://github.com/manyeyes/ManySpeech)** 是开源语音AI模型推理项目，可作为通用 ONNX 语音模型推理 SDK，支持开发者二次开发与自定义功能拓展，适配各类轻量化语音识别模型落地。**ManySpeech-CLI** 是基于 ManySpeech 内核开发的轻量化命令行工具，剥离复杂开发配置，主打零门槛开箱即用，适合普通用户快速体验模型效果、开发者日常功能验证。

该工具完美兼容 X-ASR-zh-en 全系模型，支持麦克风实时收音、流式实时解码、中英混杂识别、自动标点与大小写规整，无需手动加载权重、无需复杂工程部署，是快速验证模型性能的最优轻量化方案。

#### 终端实时麦克风推理使用方法

完成 [ManySpeech-CLI 安装](https://manyeyes.github.io/manyspeech/cli/getting-started/installation.html) 后，终端输入以下命令，即可启动低延迟实时中英双语语音识别：

```bash
manyspeech asr -t online -md k2transducer-zipformer-x-asr-zh-en-480ms-onnx-online-20260601 -m chunk -i mic
```

#### 核心命令参数详解

- **-t online**：指定实时流式推理模式，适配麦克风实时语音输入，保障低延迟输出；

- **-md k2transducer-zipformer-x-asr-zh-en-480ms-onnx-online-20260601**：加载480ms均衡版模型，兼顾识别精度与推理延迟，适配绝大多数日常、办公场景；

- **-m chunk**：开启切片流式推理机制，匹配模型原生解码架构，保障识别流畅稳定；

- **-i mic**：指定麦克风为音频输入源，实现实时收音、即时转写效果。

命令运行后，终端持续监听麦克风输入，自动完成中英混杂语音识别、标点补充与英文大小写规整。普通用户可快速体验模型能力，开发者可基于 ManySpeech 开源内核二次开发，将模型推理能力快速集成至自研项目中。

## 六、在线Demo体验

项目官方提供基于 Sherpa-ONNX 部署的在线体验 Demo，无需本地部署、无需配置环境，可直接网页端实时体验 X-ASR-zh-en 双语流式识别效果，直观感受模型低延迟、高精度的识别能力。

**在线体验地址**：[https://stream-asr.sjtuxlance.com/](https://stream-asr.sjtuxlance.com/)

同时项目内置演示视频资源，可直观查看模型实时识别效果，方便用户快速了解模型整体性能与交互体验。

## 七、开源获取渠道

模型全量开源开放，多平台同步发布完整资源，包含项目源码、多尺寸ONNX模型权重、部署脚本、测试案例、双语文档等全部文件，适配不同网络环境用户下载使用：

- **[GitHub](https://github.com/Gilgamesh-J/X-ASR)**：提供完整项目源码、迭代日志、问题跟踪、开发文档与训练参考资源，适合深度开发与项目跟进

- **[Hugging Face Hub](https://huggingface.co/GilgameshWind/X-ASR-zh-en)**：模型权重一键下载，适配HF生态部署，提供模型卡片与版本管理

- **[ModelScope](https://www.modelscope.ai/Gilgamesh-J/X-ASR-zh-en)**：国内高速镜像站点，解决境外资源访问限制，适配国内开发者网络环境

- **[Hugging Face Space](https://huggingface.co/spaces/chenxie95/X-ASR)**：在线交互式体验空间，支持轻量化在线测试

## 八、致谢与版权

本模型基于 [Icefall](https://github.com/k2-fsa/icefall)、K2 与 [Sherpa-ONNX](https://github.com/k2-fsa/sherpa-onnx) 开源生态训练与部署，特此感谢相关开源社区的技术支持。模型基于 Apache 2.0 协议开源，开放免费商用、学术研究权限，欢迎社区迭代优化与二次开源。

---

## v1.0/zh/blog/post-002.md

---
title: "Fun-ASR-Nano-2512：千万小时真实语音训练的800M参数语音识别大模型"
date: "2026-06-04"
tags: ["ASR", "语音识别", "多语言", "开源模型", "通义实验室", "端到端模型"]
excerpt: "Fun-ASR-Nano-2512 是由通义实验室推出的端到端语音识别轻量大模型。仅 800M 参数量，基于数千万小时真实语音训练，支持中、英、日及7种方言、26种口音，原生适配远场高噪识别、音乐背景歌词识别与低延迟实时转录。纯 GPU/CPU 灵活部署，开源可商用，性能媲美更大规模模型。"
sidebar: true
---

# Fun-ASR-Nano-2512：千万小时真实语音训练的800M参数语音识别大模型

## 一、项目背景与研发团队

Fun-ASR-Nano-2512 系列是由 **通义实验室（Tongyi Lab）** 于 **2025 年 12 月 15 日** 正式发布的端到端语音识别轻量大模型。该系列是 Fun-ASR 家族中专为低算力部署打造的轻量化版本，在不牺牲识别精度的前提下，以 800M 参数量实现对语音场景的全面覆盖。

通义实验室的 Fun 团队此前已在 ASR 领域积累了深厚的技术基础——先后开源了工业级 ASR 模型 **Paraformer**、轻量语音识别模型 **SenseVoiceSmall** 等多款产品，此次发布的 Fun-ASR-Nano 则代表了该团队在“轻量化 + 多语言 + 工业级鲁棒性”这一技术方向上的最新探索。

核心研究论文《Fun-ASR Technical Report》已上传至 arXiv（2509.12508），于 2025 年 9 月首次提交，此后历经四次修订（v4 版本于同年 12 月 19 日发布），详细阐述了数据缩放、模型规模扩展、LLM 深度集成与强化学习等多重技术路径。论文作者多达 38 位，涵盖语音识别、大语言模型、强化学习等多个研究领域。

## 二、模型整体概述与语言能力

该系列包含两个核心版本，参数量均为 **8 亿（800M）**：

| 模型名称 | 参数量 | 支持语言范围 | 核心特色 |
| :--- | :--- | :--- | :--- |
| **Fun-ASR-Nano-2512** | 800M | 中文（7 大方言 + 26 种口音）、英语、日语 | 深度优化中文方言、口音、音乐背景歌词识别、说唱语音识别 |
| **Fun-ASR-MLT-Nano-2512** | 800M | 31 种语言 | 多语言自由切换与混合识别 |

全系列支持低延迟实时转录、标点符号恢复、时间戳输出。**官方提供 PyTorch 原版模型**，社区基于官方模型额外导出了 ONNX 格式的优化变体（详见“社区部署方案”章节），适配云端 GPU 与边缘 CPU 部署。

### 2.1 Fun-ASR-Nano-2512 专精版：中文方言、口音、英语与日语的多维优化
#### 2.1.1 七大方言语系

Fun-ASR-Nano-2512 所支持的七大方言在地域分布和语音特征上各有显著差异：

| 方言类别 | 地域分布 | 典型音系特征 |
| :--- | :--- | :--- |
| **吴语** | 上海、浙江、江苏南部、安徽东南等 | 保留全浊声母和入声韵尾，声调复杂 |
| **粤语** | 广东、广西部分地区及海外华人社区 | 保留 -p、-t、-k 入声韵尾，声调多达 9 个 |
| **闽语** | 福建、台湾、海南以及潮汕、雷州半岛 | 保留轻唇归重唇等古音特征，文白异读丰富 |
| **客家话** | 广东、福建、江西、台湾的客家聚居区 | 保留完整的入声韵尾和丰富的古汉语词汇 |
| **赣语** | 江西中北部、湖南东部及湖北部分地区 | 古全浊声母逢塞音、塞擦音大部分读送气清音 |
| **湘语** | 湖南湘江流域及周边 | 保留古全浊声母系统，尖团音分化各异 |
| **晋语** | 山西大部分地区及陕西北部、内蒙古中西部 | 保留入声，存在复杂的连续变调现象 |

模型对这七大方言的识别**平均准确率超过 85%**，其中粤语、客家话等语种的识别准确率达 90% 以上。这得益于模型在训练中采用了**方言感知声学建模**技术——构建了包含平翘舌音分布、前后鼻音差异、入声韵尾保留程度等 **32 个维度的语音特征空间**。

#### 2.1.2 二十六种地方口音

除七大方言外，模型还针对 **26 种带有地方口音的普通话**进行了专项训练。这些口音主要分布于中原官话区（河南）、西南官话区（四川、重庆、云南、贵州、湖北）、西北官话区（陕西）、华南地区（广东、广西、福建、海南）以及华东华北地区（山东、江苏、浙江、河北等）。经过针对性训练，模型在口音场景下的**字错误率相对下降 56.2%**，有 **15 种口音的识别准确率超过 80%**。

#### 2.1.3 英语与日语识别

模型对英语和日语的支持不仅是“会听”，更强调“听得准”：
- **英语**：在标准学术基准 LibriSpeech-clean 测试中，词错误率低至 **1.76%**，并能处理印度英语、新加坡英语等非标准口音。
- **日语**：支持标准日语及多种地域口音，针对日语特有的音拍、助词连读等现象进行了优化。

模型采用 **中-英-日三语联合对齐训练** 的统一架构，建立了跨语言的共享声学表征空间，对中英混杂、日英混杂等真实混合场景具有天然适配优势。

### 2.2 Fun-ASR-MLT-Nano-2512 多语言多维优化
#### 2.2.1 三十一种多语言支持

Fun-ASR-MLT-Nano-2512 支持 31 种语言的语音识别，重点优化了东亚与东南亚语种，支持语种自由切换和混合识别。模型内置自动语言检测机制，能够自动识别音频中的语言类型，无需手动指定。完整语言列表如下（按语言代码排序）：

| 语言名称 | 语言代码 | 应用场景 |
| :--- | :---: | :--- |
| 中文普通话 | zh | 日常对话、会议记录、视频字幕 |
| 英语 | en | 国际交流、英文课程、商务会议 |
| 粤语 | yue | 广东地区方言、粤语歌曲识别 |
| 日语 | ja | 日语学习、动漫字幕、日企会议 |
| 韩语 | ko | 韩剧字幕、韩语学习、商务交流 |
| 西班牙语 | es | 西语国家交流、学习资料转录 |
| 法语 | fr | 法语课程、国际会议、商务沟通 |
| 德语 | de | 德语学习、技术文档、商务场景 |
| 意大利语 | it | 意语学习、文化艺术内容识别 |
| 俄语 | ru | 俄语交流、技术文档、新闻转录 |
| 葡萄牙语 | pt | 葡语国家交流、商务场景 |
| 阿拉伯语 | ar | 中东地区交流、新闻转录 |
| 荷兰语 | nl | 荷兰语学习、商务场景 |
| 土耳其语 | tr | 土耳其语交流、商务场景 |
| 波兰语 | pl | 波兰语学习、商务场景 |
| 瑞典语 | sv | 瑞典语学习、商务场景 |
| 印尼语 | id | 印尼语交流、东南亚业务 |
| 菲律宾语 | fil | 菲律宾语交流、东南亚业务 |
| 马来语 | ms | 马来语交流、东南亚业务 |
| 越南语 | vi | 越南语交流、东南亚业务 |
| 泰语 | th | 泰语交流、东南亚业务 |
| 印地语 | hi | 印地语交流、南亚业务 |
| 乌尔都语 | ur | 乌尔都语交流、南亚业务 |
| 波斯语 | fa | 波斯语交流、中东业务 |
| 孟加拉语 | bn | 孟加拉语交流、南亚业务 |
| 希腊语 | el | 希腊语学习、商务场景 |
| 捷克语 | cs | 捷克语学习、商务场景 |
| 芬兰语 | fi | 芬兰语学习、商务场景 |
| 匈牙利语 | hu | 匈牙利语学习、商务场景 |
| 罗马尼亚语 | ro | 罗马尼亚语学习、商务场景 |
| 丹麦语 | da | 丹麦语学习、商务场景 |

> **语言代码说明**：采用 ISO 639-1 标准的两字母代码，中文普通话为“zh”，粤语为“yue”（模型特定标识），不区分大小写。

**自动语言检测性能**：模型内置的多语言分类器在单一语言音频上的识别准确率超过 **95%**，主流语言（中英文）可达 **98%** 以上，混合语言主导语言识别准确率约 **90%**。

## 三、核心架构与核心能力

### 3.1 四组件端到端架构

Fun-ASR-Nano 采用端到端语音识别架构，包含四个核心组件：

1. **音频编码器**（200M 参数）：负责从原始音频中提取声学特征，建模语音序列的时序依赖关系；
2. **CTC 解码器**：作为并行解码分支，输出初步的语音转写结果，在实时性和准确率之间取得平衡；
3. **Adaptor 模块**：将语音特征空间与文本特征空间进行对齐，弥合语音-语言两个模态之间的表征差距；
4. **LLM 解码器**（600M 参数）：基于 **Qwen3-0.6B** 语言模型实现，在 CTC 输出基础上结合上下文语义信息完成精细化文本生成。

这种“编码器轻量 + 解码器精悍”的设计，使得模型整体参数量被精准控制在 **0.8B**。

### 3.2 LLM 与 CTC 双分支设计

Fun-ASR-Nano 包含两种推理分支选项，分别对应不同的使用场景：

- **LLM 增强分支**：以 LLM 解码器为主输出，具备更强的上下文理解能力和幻觉抑制能力；
- **CTC 轻量分支**：以 CTC 解码器为主输出，推理速度更快，适合对延迟敏感、算力受限的部署环境。

### 3.3 架构创新

- **文本知识注入**：预训练音频编码器时，使用预训练文本大模型 Qwen3 的层来初始化编码器，将文本世界的语言学知识“注入”语音表征学习。
- **RAG 热词机制**：推理时动态引入领域关键词，最高可导入 **1000 个以上** 自定义热词，大幅提升特定领域的关键词识别效果。

### 3.4 核心能力矩阵

| 能力维度 | 具体说明 |
| :--- | :--- |
| **远场高噪识别** | 会议室、车载、工业现场准确率提升至 **93%** |
| **中文方言与地方口音** | 支持 7 大方言 + 26 种口音，详见 2.1 与 2.2 |
| **多语言自由切换** | 支持 31 种语言识别，自动检测语种，详见 2.4 |
| **音乐背景歌词识别** | 强化音乐背景干扰下的语音识别性能，支持歌词精准识别 |
| **标点恢复与 ITN** | 自动添加标点符号，实现口语数字/日期转书面格式 |
| **时间戳输出** | 支持词级/句级时间戳，便于字幕生成 |
| **热词增强** | 支持多达 **1000+** 自定义热词，提升专业术语识别准确率 |

## 四、训练数据与策略

### 4.1 数据规模

预训练阶段使用了 **数千万小时** 的音频数据，涵盖无标注真实音频与标注音频-文本对。监督微调阶段则整合了 **数百万小时** 的多源数据，包括人工转录、伪标注、环境噪声增强、TTS 合成、模拟流式以及热词定制等专项数据。

### 4.2 数据来源与领域覆盖

预训练阶段的真实音频覆盖 **AI、电商、教育、出行** 等垂直行业。有标注的音频-文本对主要针对 **中文与英文** 构建。微调阶段进一步扩展了覆盖范围，并针对 **噪声鲁棒性、语码切换、热词定制** 等工业场景合成了定制化数据。此外，基于上亿小时音频数据训练，全面覆盖 **互联网、科技、家装、保险、畜牧、汽车** 等十多个行业的专业术语。

### 4.3 数据预处理与标注策略

- **标注数据构建**：使用 Paraformer-V2、Whisper、SenseVoice 三套独立的 ASR 系统对原始音频进行并行伪标注，通过共识机制筛选出高置信度的结果。
- **数据过滤**：采用 VAD 滤除静音段和低质量语音片段。
- **上下文增强**：使用 Qwen3 从训练文本中自动提取关键词，构建上下文提示训练样本。
- **数据增强**：额外构造 **11 万小时干净语音 + 1 万小时噪声混合** 的增强噪声数据集；利用 CosyVoice3 TTS 合成带口音语音，并在干净语音中叠加机场、车站等 6 类环境噪声。

### 4.4 方言与口音数据专项

方言覆盖 **吴语、粤语、闽语、客家话、赣语、湘语、晋语** 七大方言；口音涵盖 **河南、陕西、湖北、四川、重庆、云南、贵州、广东、广西** 等 26 个地区。每一类方言和口音数据均经过专门采集与标注。

### 4.5 训练策略

**三阶段渐进式训练：**

1. **大规模预训练**：数千万小时数据，建立声学理解和语音-文本对齐能力。
2. **多阶段有监督微调（SFT）** ：数百万小时多源数据，针对工业场景精细化调优。
3. **强化学习微调（RLHF）** ：使用 **FunRL** 框架，针对约 10 万条困难样本进行优化，设计关键词召回率、幻觉惩罚、语言一致性等奖励函数，显著降低模型幻觉率。

**专项训练：**
- **抗噪训练**：在复杂噪音环境测试集上带来约 **13%** 的平均相对性能提升。
- **流式能力训练**：构建模拟流式解码过程的训练数据，减少训练-推理失配。

## 五、核心性能数据

### 5.1 开源基准测试

| 测试集 | 词错误率（WER %） | 说明 |
| :--- | :---: | :--- |
| AIShell-1 | 1.80 | 中文普通话学术基准 |
| Fleurs-zh | 2.56 | 多语言 Fleurs 基准的中文子集 |
| Librispeech-clean | 1.76 | 英文学术基准（清洁测试分集） |
| 中文方言测试集 | 28.18 | 通义自建方言评测集（粤语/吴语/闽南语等） |
| 远场测试集 | 5.79 | 模拟远场拾音条件下的室内语音识别 |

### 5.2 工业场景实测数据集

| 工业测试场景 | 覆盖内容 |
| :--- | :--- |
| 近场标准场景 | 高信噪比近距离录音 |
| 远场高噪场景 | 会议室远距离、车载噪音、工业现场 |
| 复杂背景 | 街道环境音、音乐背景干扰 |
| 英文识别 | 中英混杂、全英文演讲 |
| 方言识别 | 七大方言语种综合评估 |
| 地区口音 | 26 种地方口音独立评测 |
| 歌词识别 | 音乐背景下的歌词转写 |
| 说唱识别 | 快节奏、非标准韵律的语音转写 |

**行业数据集平均 WER：16.72%**（基于 2025 年 6 月 30 日之后采集的 YouTube/Bilibili 视频及真实场景录音，避免训练-测试集重叠污染）。

### 5.3 横向模型对比

**中文方言测试集：**

| 模型 | 参数量 | WER (%) |
| :--- | :---: | :---: |
| Fun-ASR-Nano-2512 | 0.8B | **28.18** |
| GLM-ASR-Nano | ~0.8B | 54.21 |
| Whisper-large-v3 | ~1.5B | 66.14 |

**远场高噪测试集：**

| 模型 | 参数量 | WER (%) |
| :--- | :---: | :---: |
| Fun-ASR-Nano-2512 | 0.8B | **5.79** |
| Paraformer-v2 | ~0.3B | 9.55 |
| Kimi-Audio | ~7B | 10.95 |

**工业数据集平均：**

| 模型 | 参数量 | 平均 WER (%) |
| :--- | :---: | :---: |
| Fun-ASR-Nano-2512 | 0.8B | **9.38** |
| Seed-ASR | ~12B | 8.71 |

### 5.4 方言与口音专项评测

- 方言场景下字错误率（CER）相对下降 **56.2%**（对比未经过方言专项优化的基线模型）。
- 5 种方言识别准确率突破 **90%**，15 种方言和口音准确率超过 **80%**。

## 六、推理部署

### 1. 官方推理（PyTorch 原版）

使用通义实验室官方发布的 PyTorch 模型，需配合 `funasr` 库和 `remote_code`。

```python
from funasr import AutoModel

model = AutoModel(
    model="FunAudioLLM/Fun-ASR-Nano-2512",  # 或 Fun-ASR-MLT-Nano-2512
    trust_remote_code=True,
    remote_code="./model.py",  # 从 GitHub 仓库获取
    device="cuda:0"            # 或 "cpu"
)

res = model.generate(
    input=["path/to/audio.mp3"],
    language="中文",            # MLT 版可设为 "auto"
    itn=True,
    hotwords=["自定义热词"],
    output_timestamp=True
)
print(res[0]["text"])
```

> **注意**：`remote_code` 需指向从 [Fun-ASR GitHub 仓库](https://github.com/FunAudioLLM/Fun-ASR) 下载的 `model.py`。官方模型支持完整的标点恢复、时间戳、ITN 和热词功能。

### 2. 社区部署方案：ManySpeech-CLI

ManySpeech-CLI 是一个社区工具，封装了**社区导出的 ONNX 模型**的下载、音频处理和输出格式化，无需编写代码即可快速体验。

#### 2.1 社区导出的 ONNX 模型说明

社区基于官方 PyTorch 模型，使用 ONNX 格式导出了优化变体，并发布在 [ModelScope manyeyes 空间](https://www.modelscope.cn/models/manyeyes)。这些 ONNX 模型**非官方提供**，但经过社区验证，支持 int8 量化，体积压缩约 70%，显存可降至 2.5GB。所有 ONNX 模型均非流式推理，但可通过 VAD 分块实现准实时体验。

**中英日专精版 ONNX 模型：**

| 模型名称 | 模型精度 | 解码器 |
| :--- | :---: | :--- |
| Fun-ASR-Nano-2512-LLM-onnx | fp32 | LLM |
| Fun-ASR-Nano-2512-LLM-int8-onnx | int8 | LLM |
| Fun-ASR-Nano-2512-LLM-split-adaptor-onnx | fp32 | LLM |
| Fun-ASR-Nano-2512-LLM-split-adaptor-int8-onnx | int8 | LLM |
| Fun-ASR-Nano-2512-CTC-onnx | fp32 | CTC |
| Fun-ASR-Nano-2512-CTC-int8-onnx | int8 | CTC |

**多语言通用版 ONNX 模型：**

| 模型名称 | 模型精度 | 解码器 |
| :--- | :---: | :--- |
| Fun-ASR-MLT-Nano-2512-onnx | fp32 | LLM |
| Fun-ASR-MLT-Nano-2512-int8-onnx | int8 | LLM |

#### 2.2 ManySpeech-CLI 安装与使用

**安装**：参考 [安装指南](https://manyeyes.github.io/manyspeech/cli/getting-started/installation.html)

**识别本地音频文件：**
```cmd
# 生成字幕 SRT 文件
manyspeech asr -t offline -m chunk --format srt --threads 2 -i file -files "lecture.wav" --model Fun-ASR-Nano-2512-LLM-int8-onnx

# 指定语言和热词
manyspeech asr -t offline -m chunk -i file -files "meeting.wav" --model Fun-ASR-Nano-2512-LLM-int8-onnx --language 中文 --hotwords "深度学习,通义实验室"

# 识别西班牙语（多语言版自动检测）
manyspeech asr -t offline -m chunk --format json -i file -files "audio.wav" --model Fun-ASR-MLT-Nano-2512-int8-onnx
```

**麦克风实时识别：**
```cmd
# 准实时模式（分块处理）
manyspeech asr -t offline -m chunk -i mic --model Fun-ASR-Nano-2512-CTC-int8-onnx
```

> **参数说明**：`-i file` 必须配合 `-files "音频路径"`；`-i mic` 无需文件参数。首次运行自动下载 ONNX 模型并缓存。如果使用绿色版，直接以 `asr` 子命令开始即可，无需 `manyspeech` 主命令前缀。

## 七、开源获取渠道

| 资源类型 | 链接 |
| :--- | :--- |
| 官方 PyTorch 模型（ModelScope） | https://www.modelscope.cn/models/FunAudioLLM/Fun-ASR-Nano-2512 |
| 官方 PyTorch 模型（Hugging Face） | https://huggingface.co/FunAudioLLM/Fun-ASR-Nano-2512 |
| 社区 ONNX 模型仓库（ManyEyes 空间） | https://www.modelscope.cn/models/manyeyes |
| ModelScope 在线体验 | https://modelscope.cn/studios/FunAudioLLM/Fun-ASR-Nano |
| Hugging Face Space 体验 | https://huggingface.co/spaces/FunAudioLLM/Fun-ASR-Nano |
| 项目主页 | https://funaudiollm.github.io/funasr |
| 论文链接 | https://arxiv.org/abs/2509.12508 |
| FunRL 强化学习代码 | https://github.com/FunAudioLLM/Fun-ASR |

## 八、致谢与版权

感谢通义实验室研究团队的开源贡献。Fun-ASR 系列基于 **Apache 2.0 许可证** 开源，可免费用于学术及商业用途。欢迎在论文中引用：

```bibtex
@article{an2025fun,
  title={Fun-ASR Technical Report},
  author={An, Keyu and Chen, Yanni and Deng, Chong and Gao, Changfeng and Gao, Zhifu and Gong, Bo and Li, Xiangang and Li, Yabin and Lv, Xiang and Ji, Yunjie and others},
  journal={arXiv preprint arXiv:2509.12508},
  year={2025}
}
```

> **说明**：官方推理使用原始 PyTorch 模型，需依赖 `funasr` 库和 `remote_code`；社区部署方案（ManySpeech-CLI）基于社区导出的 ONNX 模型，提供更轻量便捷的体验。两者均可实现高精度语音识别。

---

## v1.0/zh/blog/post-003.md

---
title: "FireRedASR2-AED：轻量高精度中英双语语音识别模型"
date: "2026-06-05"
tags: ["ASR", "语音识别", "中英双语", "开源模型", "FireRedTeam", "端到端模型", "方言识别"]
excerpt: "FireRedASR2-AED 是由小红书FireRedTeam推出的第二代工业级语音识别模型。仅1B+参数量，基于Conformer-Transformer架构，支持普通话、20余种方言/口音、英语及中英混输，原生支持字级时间戳与歌声识别。在AISHELL-1上CER仅0.57%，方言平均CER 11.67%，提供PyTorch官方模型及社区ONNX量化版本，支持CPU/GPU灵活部署，开源可商用。"
sidebar: true
---

# FireRedASR2-AED：轻量高精度中英双语语音识别模型

## 一、模型概述

FireRedASR2-AED是小红书FireRedTeam推出的第二代工业级语音识别模型，属于一体化系统FireRedASR2S的核心ASR模块。作为FireRedASR2系列的两个变体之一，AED版本采用**Attention-based Encoder-Decoder（AED）** 架构，参数量约1B+，是FireRedASR2-LLM（8B+参数）大模型的轻量级替代方案。

FireRedASR2在FireRedASR第一代基础上全面提升了识别精度，设计目标是满足不同场景对卓越性能和最优效率的双重需求。

## 二、核心架构设计

根据第一代FireRedASR-AED的技术文档（arXiv:2501.14350），FireRedASR2-AED的核心架构如下：

### 2.1 编码器-解码器结构

模型采用**Conformer编码器 + Transformer解码器**的经典组合：
- **Conformer编码器**：通过多头自注意力机制与卷积模块的有机结合，兼顾语音信号的全局依赖关系和局部声学特征的精细化建模
- **Transformer解码器**：通过交叉注意力机制实现高效的序列转换，支持自回归解码

### 2.2 子采样策略

编码器前端通过**两层卷积（步长2、卷积核大小3）** 对输入语音进行子采样，将时间分辨率从10ms降低至40ms，在保留关键声学信息的同时有效降低计算复杂度。

### 2.3 分词策略

采用**混合分词策略**：中文使用字符级分词，英文使用Byte Pair Encoding（BPE）分词，**总词表量7,832**，天然支持中英文混合输入的识别场景。

### 2.4 输入长度限制（官方说明）

- FireRedASR2-AED：支持最长**60秒**的音频输入。超过60秒可能引发幻觉问题，超过200秒将触发位置编码错误。
- FireRedASR2-LLM：支持最长**40秒**音频输入（更长输入未测试）。

## 三、训练数据与策略

根据第一代FireRedASR-AED的技术文档（arXiv:2501.14350），其训练数据如下：

- **普通话语料**：约**70,000小时**专业转录的高质量语音数据，以人工标注为主
- **英语数据**：约**11,000小时**补充训练数据，保障双语识别能力

训练采用渐进正则化策略，逐步引入Dropout和SpecAugment，确保收敛稳定性。

## 四、核心性能与对比优势

### 4.1 官方评估总览

FireRedASR2在**24个公开测试集**上进行了全面评估，涵盖普通话（4个）、方言/口音（19个）和歌唱（1个）。官方评测结果如下：

| 模型 | 全场景平均CER(%) | 普通话平均CER(%) | 方言平均CER(%) |
|------|----------------|----------------|----------------|
| **FireRedASR2-LLM** | **9.67** | **2.89** | **11.55** |
| **FireRedASR2-AED** | **9.80** | **3.05** | **11.67** |
| Doubao-ASR | 12.98 | 3.69 | 15.39 |
| Qwen3-ASR-1.7B | 10.12 | 3.76 | 11.85 |
| Fun-ASR | 10.92 | 4.16 | 12.76 |
| Fun-ASR-Nano-2512 | - | 4.55 | 15.07 |

### 4.2 普通话测试集（4个）详细结果

| ID | 测试集 | FireRedASR2-LLM | FireRedASR2-AED | Doubao-ASR | Qwen3-ASR | Fun-ASR |
|----|--------|----------------|----------------|------------|-----------|---------|
| 1 | aishell1 | 0.64 | **0.57** | 1.52 | 1.48 | 1.64 |
| 2 | aishell2 | 2.15 | 2.51 | 2.77 | 2.71 | 2.38 |
| 3 | ws-net | 4.44 | 4.57 | 5.73 | 4.97 | 6.85 |
| 4 | ws-meeting | 4.32 | 4.53 | 4.74 | 5.88 | 5.78 |

### 4.3 方言/口音测试集（19个）详细结果

> 注：ws = WenetSpeech，md = MagicData，conv = 对话，daily = 日常

| ID | 测试集（方言/口音） | FRASR2-LLM | FRASR2-AED | Doubao-ASR | Qwen3-ASR | Fun-ASR |
|----|-------------------|------------|------------|------------|-----------|---------|
| 5 | kespeech（8种方言综合） | 3.08 | 3.60 | 5.38 | 5.10 | 5.36 |
| 6 | ws-yue-short（粤语短） | 5.14 | 5.15 | 10.51 | 5.82 | 7.34 |
| 7 | ws-yue-long（粤语长） | 8.71 | 8.54 | 11.39 | 8.85 | 10.14 |
| 8 | ws-chuan-easy（四川话简单） | 10.90 | 10.60 | 11.33 | 11.99 | 12.46 |
| 9 | ws-chuan-hard（四川话困难） | 20.71 | 21.35 | 20.77 | 21.63 | 22.49 |
| 10 | md-heavy | 7.42 | 7.43 | 7.69 | 8.02 | 9.13 |
| 11 | md-yue-conv（粤语对话） | 12.23 | 11.66 | 26.25 | 9.76 | 33.71 |
| 12 | md-yue-daily（粤语日常） | 3.61 | 3.35 | 12.82 | 3.66 | 2.69 |
| 13 | md-yue-vehicle（粤语车载） | 4.50 | 4.83 | 8.66 | 4.28 | 6.00 |
| 14 | md-chuan-conv（四川话对话） | 13.18 | 13.07 | 11.77 | 14.35 | 14.01 |
| 15 | md-chuan-daily（四川话日常） | 4.90 | 5.17 | 3.90 | 4.93 | 3.98 |
| 16 | md-shanghai-conv（上海话对话） | 28.70 | 27.02 | 45.15 | 29.77 | 25.49 |
| 17 | md-shanghai-daily（上海话日常） | 24.94 | 24.18 | 44.06 | 23.93 | 12.55 |
| 18 | md-wu（吴语） | 7.15 | 7.14 | 7.70 | 7.57 | 10.63 |
| 19 | md-zhengzhou-conv（郑州话对话） | 10.20 | 10.65 | 9.83 | 9.55 | 10.85 |
| 20 | md-zhengzhou-daily（郑州话日常） | 5.80 | 6.26 | 5.77 | 5.88 | 6.29 |
| 21 | md-wuhan（武汉话） | 9.60 | 10.81 | 9.94 | 10.22 | 4.34 |
| 22 | md-tianjin（天津话） | 15.45 | 15.30 | 15.79 | 16.16 | 19.27 |
| 23 | md-changsha（长沙话） | 23.18 | 25.64 | 23.76 | 23.70 | 25.66 |

### 4.4 歌唱测试集（1个）

| ID | 测试集 | FRASR2-LLM | FRASR2-AED | Doubao-ASR | Qwen3-ASR | Fun-ASR |
|----|--------|------------|------------|------------|-----------|---------|
| 24 | opencpop（中文歌声） | **1.12** | **1.17** | 4.36 | 2.57 | 3.05 |

### 4.5 支持的方言/口音列表（官方完整清单）

FireRedASR2-AED支持**20+种中国方言/口音**，官方列出的具体包括：

> 粤语（香港与广东）、四川话、上海话、吴语、闽南语、安徽话、福建话、甘肃话、贵州话、河北话、河南话、湖北话、湖南话、江西话、辽宁话、宁夏话、陕西话、山西话、山东话、天津话、云南话等。

## 五、ONNX模型系列与推理部署(社区部署方案)

### 5.1 社区贡献的ONNX模型（manyeyes）

为满足C#生态及跨平台部署需求，社区开发者 **manyeyes** 将FireRedASR2-AED导出为ONNX格式。这些ONNX模型并非由FireRedTeam官方导出，而是由manyeyes社区贡献的第三方版本，已在ModelScope平台公开发布。所有模型均支持字级时间戳输出，且经过INT8量化优化，显著降低部署门槛。

**完整ONNX模型列表**（来源：https://modelscope.cn/profile/manyeyes?tab=model）：

| 模型名称 | 精度 | 大小 | 时间戳 | 特点 |
|---------|------|------|--------|------|
| fireredasr2-aed-large-zh-en-onnx-offline-20260212 | FP32 | 4.73GB | 支持 | 基础ONNX版本 |
| fireredasr2-aed-large-zh-en-int8-onnx-offline-20260212 | INT8 | 1.76GB | 支持 | INT8量化，体积减小约62% |
| fireredasr2-aed-large-zh-en-onnx-selfcrosskv-offline-20260212 | FP32 | 4.73GB | 支持 | KV缓存优化 |
| fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskv-offline-20260212 | INT8 | 1.76GB | 支持 | INT8量化 + KV缓存优化 |
| fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskvstack-offline-20260212 | INT8 | 1.76GB | 支持 | INT8量化 + KV缓存优化 + 参数合并 |


### 5.2 manyspeech-cli 一键命令行工具

manyspeech-cli是一款由manyeyes社区开发的免安装本地命令行语音识别工具，支持本地音频文件识别、麦克风实时流式识别、SRT字幕生成和JSON等多格式结果输出。manyspeech-cli已集成上述ONNX模型，用户可通过以下命令一键完成离线识别与字幕生成：

```bash
manyspeech asr -t offline --model fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskv-offline-20260212 -m chunk --format srt --threads 2 -i file -f "/path/to/0.wav"
```

实际运行效果（31秒音频，输出SRT字幕）：
```
0
00:00:00,490 -> 00:00:03,820
每当新年的钟声敲响的时候。

1
00:00:03,820 -> 00:00:06,850
我总会闭起眼睛，静静的许愿。

2
00:00:06,850 -> 00:00:10,980
有时也会给自己定下新年的奋斗目标。

3
00:00:10,990 -> 00:00:14,280
还有时听到新年的钟声时。

4
00:00:14,280 -> 00:00:17,130
我的心里会有一种遗憾的感觉。

5
00:00:17,200 -> 00:00:20,370
感慨时光过得如此匆匆。

6
00:00:20,370 -> 00:00:24,420
而自己往年的愿望还没达成。尽管如此。

7
00:00:24,570 -> 00:00:28,230
经过岁月的洗礼，我已长大成熟。

8
00:00:28,230 -> 00:00:31,120
学会了勇敢地面对现实的一切。
```

## 六、快速上手指南（官方部署方案）

> 以下内容基于FireRedASR2S官方代码库（GitHub: FireRedTeam/FireRedASR2S），使用官方PyTorch模型。

### 6.1 环境准备

```bash
# 创建Python环境（要求Python 3.10）
conda create --name fireredasr2s python=3.10
conda activate fireredasr2s

# 克隆官方仓库
git clone https://github.com/FireRedTeam/FireRedASR2S.git
cd FireRedASR2S

# 安装依赖
pip install -r requirements.txt

# 设置环境变量
export PATH=$PWD/fireredasr2s/:$PATH
export PYTHONPATH=$PWD/:$PYTHONPATH
```

### 6.2 模型下载（官方PyTorch模型）

**国内用户（推荐ModelScope）**：
```bash
modelscope download --model xukaituo/FireRedASR2-AED --local_dir ./pretrained_models/FireRedASR2-AED
```

**国际用户（Hugging Face）**：
```bash
huggingface-cli download FireRedTeam/FireRedASR2-AED --local-dir ./pretrained_models/FireRedASR2-AED
```

### 6.3 音频格式要求

官方模型仅支持**16kHz、16-bit、单声道、PCM WAV**格式。如需转换，请使用FFmpeg：

```bash
ffmpeg -i input.mp3 -ar 16000 -ac 1 -acodec pcm_s16le -f wav output.wav
```

### 6.4 基础使用：ASR模块（Python API）

仅调用ASR模块进行语音识别，支持字级时间戳输出。

```python
from fireredasr2s.fireredasr2 import FireRedAsr2, FireRedAsr2Config

# 配置ASR参数
asr_config = FireRedAsr2Config(
    use_gpu=True,           # 是否使用GPU
    use_half=False,         # 是否使用半精度
    beam_size=3,            # 束搜索宽度
    nbest=1,                # 返回的最佳候选数
    decode_max_len=0,       # 最大解码长度（0=自动）
    softmax_smoothing=1.25, # Softmax平滑系数
    aed_length_penalty=0.6, # 长度惩罚系数
    eos_penalty=1.0,        # 结束符惩罚
    return_timestamp=True   # 返回字级时间戳
)

# 加载模型
model = FireRedAsr2.from_pretrained("aed", "./pretrained_models/FireRedASR2-AED", asr_config)

# 执行识别
results = model.transcribe(["utt1", "utt2"], ["test1.wav", "test2.wav"])
for res in results:
    print(f"文本: {res['text']}")
    print(f"置信度: {res['confidence']}")
    print(f"字级时间戳: {res['timestamp']}")  # 格式: [('你', 0.42, 0.66), ...]
```

### 6.5 高级使用：一体化系统（含VAD+LID+Punc）

自动完成语音活动检测、语种识别、语音识别和标点预测的全流程。

```python
from fireredasr2s import FireRedAsr2System, FireRedAsr2SystemConfig

# 使用默认配置初始化（自动加载VAD、LID、ASR、Punc模块）
asr_system_config = FireRedAsr2SystemConfig() 
asr_system = FireRedAsr2System(asr_system_config)

# 处理单个音频文件
result = asr_system.process("test.wav")

print(f"完整文本: {result['text']}")          # 带标点的文本
print(f"句子级信息: {result['sentences']}")   # 每句起止时间、语种、置信度
print(f"VAD片段: {result['vad_segments_ms']}") # 语音片段起止时间（毫秒）
print(f"字级时间戳: {result['words']}")       # 每个字的起止时间
```

### 6.6 命令行工具（官方CLI）

FireRedASR2S提供了命令行工具 `fireredasr2s-cli`，支持批量处理。

```bash
# 处理单个或多个音频文件，输出JSONL格式结果
fireredasr2s-cli --wav_paths "hello_zh.wav" "hello_en.wav" --outdir output

# 查看结果
cat output/result.jsonl
```

输出示例：
```json
{"uttid": "hello_zh", "text": "你好世界。", "sentences": [{"start_ms": 440, "end_ms": 1820, "text": "你好世界。", "asr_confidence": 0.868, "lang": "zh mandarin", "lang_confidence": 0.999}], "vad_segments_ms": [[440, 1820]], "dur_s": 2.32, "words": [{"start_ms": 540, "end_ms": 700, "text": "你"}, {"start_ms": 700, "end_ms": 1100, "text": "好"}, {"start_ms": 1100, "end_ms": 1300, "text": "世"}, {"start_ms": 1300, "end_ms": 1765, "text": "界"}], "wav_path": "assets/hello_zh.wav"}
```

### 6.7 TensorRT-LLM加速

FireRedASR2-AED已支持TensorRT-LLM推理加速。在AISHELL-1测试集上，单张H20 GPU实现**12.7倍**于PyTorch基线的速度提升。

## 七、开源与获取渠道

- **开源协议**：Apache-2.0
- **代码仓库**：https://github.com/FireRedTeam/FireRedASR2S
- **技术论文**：https://arxiv.org/abs/2603.10420
- **在线Demo**：https://huggingface.co/spaces/FireRedTeam/FireRedASR
- **官方模型（PyTorch）** ：ModelScope搜索 `xukaituo/FireRedASR2-AED` | Hugging Face: `FireRedTeam/FireRedASR2-AED`
- **社区ONNX模型（manyeyes）** ：ModelScope平台搜索 `manyeyes` | 项目主页：https://modelscope.cn/profile/manyeyes?tab=model
- **manyspeech-cli工具**：https://modelscope.cn/models/manyeyes/manyspeech-cli

## 八、适用场景

| 场景 | 推荐理由 |
|------|----------|
| 实时语音字幕 | 支持字级时间戳 + 流式VAD |
| 语音搜索/指令 | 中英混输 + 20+方言 |
| 会议录音转写 | 歌声/音乐过滤（mVAD） |
| 边缘端部署 | 1B+轻量参数 + INT8量化 |
| 歌唱歌词识别 | opencpop测试集CER仅1.17% |
| 离线字幕生成 | manyspeech-cli一键SRT输出 |


---

## v1.0/zh/blog/post-004.md

# cohere-transcribe：2B参数高性能多语种语音识别模型

## 一、项目背景与研发团队
cohere-transcribe（`cohere-transcribe-03-2026`）是 **Cohere 与 Cohere Labs** 于 **2026年3月26日** 发布的专用端到端语音识别（ASR）模型，采用 **Apache 2.0 开源协议**，允许商用、修改与二次分发。该模型为纯语音转文字任务从零训练，发布后登顶HuggingFace Open ASR榜单，在会议、播客、长录音等真实口语场景取得领先的识别精度，同时具备优异的推理吞吐性能，面向生产级离线语音转录场景设计。

Cohere Labs团队长期深耕大语言模型与语音技术，本次发布的cohere-transcribe是Cohere首款开源语音模型，定位为**专用ASR模型**，并非基于已有大模型微调，训练目标聚焦降低词错误率（WER），同时兼顾工程部署效率。

## 二、模型整体概述与语言能力
模型总参数量为**20亿（2B）**，原生支持**14种语言**，覆盖欧洲、亚太、中东三大区域语种：
- 欧洲：英语、法语、德语、意大利语、西班牙语、葡萄牙语、希腊语、荷兰语、波兰语
- 亚太：中文（普通话）、日语、韩语、越南语
- 中东：阿拉伯语

> 完整支持语言及区域编码对照：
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

**官方明确的能力边界（重要）**
- 标点：模型输出文本自带标点，可通过推理参数控制标点开关；
- 时间戳与说话人分离：**原生模型不输出词/句时间戳、不支持说话人分 diarization**，如需该能力，需要上层应用额外开发；
- 语种检测：**无内置自动语种识别**，推理前必须手动指定目标语种，混合语码切换音频识别效果不稳定；
- 音频限制：单文件上传上限25MB；内置长音频分块机制，可处理小时级长音频转录；
- 部署版本：官方提供PyTorch权重；社区第三方导出INT8量化ONNX版本，适配CPU边缘设备与GPU离线推理（非官方）。

**适用场景**：播客转录、会议纪要、长录音归档、多语种课程字幕、访谈录音转写。

## 三、核心架构与核心能力
### 3.1 Conformer 编码器 + 轻量Transformer解码器架构
cohere-transcribe采用**编码器-解码器（Encoder-Decoder）**端到端ASR架构：
1. **Conformer编码器**：承担模型绝大部分参数，从原始波形提取鲁棒声学特征，融合CNN与Transformer优势，适配不同语速、口音与环境声学变化；
2. **轻量Transformer解码器**：自回归生成文本token，精简设计降低解码算力开销；
3. 训练目标：标准监督交叉熵损失，**从零训练**，直接实现语音波形到文本的映射。

音频预处理逻辑：原始音频自动重采样至16kHz；多通道立体声自动均值合并为单声道，转换为log-Mel频谱作为模型输入。内置长音频分块逻辑，音频超过单段最大长度时自动切分片段，推理结束后拼接完整文本，原生支持小时级长音频转录。

### 3.2 核心能力矩阵
| 能力维度 | 具体说明 |
| :------------ | :------------------------------- |
| **多语种识别** | 14国语言，覆盖欧、亚、中东主流语种 |
| **标点恢复** | 默认输出标点，支持参数关闭标点输出 |
| **长音频转录** | 自动分块+文本重组，支持小时级录音 |
| **推理效率** | 同参数量模型中，实时因子最高可达同类模型3倍 |
| **限制项** | 无自动语种检测、无原生时间戳、无说话人分离；静音/背景噪声容易产生幻觉文本，工程部署强烈推荐前置VAD语音活动检测 |

## 四、训练数据与训练策略
### 4.1 训练数据规模
模型从零开始训练，训练集包含**50万小时高质量精选音频-文本配对数据**，经过严格清洗筛选，优先保证数据质量；叠加噪声、语速扰动、口音增强等合成数据，提升真实环境鲁棒性。

> 注意：官方没有披露更多细分数据构成、伪标注与TTS合成数据细节，不额外添加未在模型卡说明的数据描述。

### 4.2 训练策略
采用**单阶段监督训练方案**，标准交叉熵损失做token预测，专注优化转录准确率；模型设计兼顾推理性能，在保持高识别精度前提下降低自回归解码的计算开销，实现高吞吐离线转录。

## 五、核心性能数据
### 5.1 HuggingFace Open ASR 榜单基准（2026.03.26）
模型在英文综合评测集取得**平均WER 5.42%**，登顶HuggingFace Open ASR榜单，超越Whisper Large v3、ElevenLabs Scribe v2、Qwen3-ASR-1.7B等主流专用ASR模型。

| 模型 | 平均WER | AMI会议集 | Earnings22财报长音频 | Gigaspeech播客 |
| :---------------- | :---: | :---: | :---: | :---: |
| Cohere Transcribe | 5.42 | 8.15 | 10.84 | 9.33 |
| Whisper Large v3 | 7.44 | 15.95 | 11.29 | 10.02 |

> AMI：多人会议录音；Earnings22：长时长财报电话会议，代表长音频场景；Gigaspeech：播客类真实口语音频。
> 说明：5.42%为**英文综合榜单WER**；其他语种（中文、日语、阿拉伯语等）官方仅说明具备优秀表现，未统一发布完整公开横向评测表，不编造其它语种WER数值。

### 5.2 横向模型对比小结
✅ 优势
1. 同参数规模下**推理吞吐高**，会议、长音频、播客真实口语场景英文精度领先；
2. 覆盖14种商业常用语种，Apache2.0协议无商用限制；
3. 原生内置长音频自动分块，适合长录音离线归档。

⚠️ 短板
1. 缺少语种自动检测，必须手动指定语言；
2. 模型本身**不输出词/句时间戳、不支持说话人分离**，字幕/发言人归属能力需要上层组件实现；
3. 静音、背景噪声容易产生文本幻觉，依赖VAD预处理；
4. 混合语言识别效果不佳，单语种输入效果最优。

## 六、推理部署
### 6.1 官方原生部署（PyTorch）
原生依托HuggingFace `transformers`库，支持单机GPU离线推理，支持vLLM高性能服务化部署；官方原生支持MLX、Rust、WebGPU生态，可运行于Apple Silicon、浏览器WebGPU环境。
> 提示：HuggingFace权重为 gated 模型，需要登录并同意协议后方可下载。

```python
from transformers import AutoProcessor, CohereAsrForConditionalGeneration
from transformers.audio_utils import load_audio

processor = AutoProcessor.from_pretrained("CohereLabs/cohere-transcribe-03-2026")
model = CohereAsrForConditionalGeneration.from_pretrained(
    "CohereLabs/cohere-transcribe-03-2026", 
    device_map="auto"
)

audio = load_audio("audio.wav", sampling_rate=16000)
inputs = processor(audio, sampling_rate=16000, return_tensors="pt", language="en")
inputs.to(model.device, dtype=model.dtype)

outputs = model.generate(**inputs, max_new_tokens=256)
text = processor.decode(outputs, skip_special_tokens=True)
print(text)
```

### 6.2 社区部署方案：ONNX量化版本（ManySpeech-CLI）
社区基于官方权重导出INT8量化ONNX模型：`cohere-transcribe-03-2026-int8-onnx`，托管于ModelScope manyeyes模型空间。
- 量化优势：大幅降低显存占用，适配CPU设备；
- 推理模式：非流式推理，结合VAD分块实现准实时处理；
- CLI快速调用示例：
```cmd
manyspeech asr -t offline -m chunk --format txt --threads 4 -i file -files "meeting.wav" --model cohere-transcribe-03-2026-int8-onnx --language zh
```

> 模型文件清单：encoder.int8.onnx、decoder.int8.onnx、asr.yaml、conf.json、tokens.txt
> 重要声明：ONNX量化模型属于**社区第三方导出产物，非Cohere官方发布**。

## 七、开源获取渠道
| 资源类型 | 链接 |
| :-------------------------- | :------------------------------------------------------------------------------------------------------------------------------- |
| 官方原始模型仓库(HF镜像) | [https://huggingface.co/CohereLabs/cohere-transcribe-03-2026](https://hf-mirror.com/CohereLabs/cohere-transcribe-03-2026) |
| 社区ONNX量化模型（ModelScope） | [https://modelscope.cn/models/manyeyes/cohere-transcribe-03-2026-int8-onnx](https://modelscope.cn/models/manyeyes/cohere-transcribe-03-2026-int8-onnx) |
| Cohere官方技术博客 | [https://cohere.com/blog/transcribe](https://cohere.com/blog/transcribe) |
| HuggingFace在线演示 | [https://huggingface.co/spaces/CohereLabs/cohere-transcribe-03-2026](https://huggingface.co/spaces/CohereLabs/cohere-transcribe-03-2026) |

## 八、版权
cohere-transcribe 由 Cohere Labs 团队开源发布，采用 **Apache 2.0许可证**，学术研究、商业产品均可免费使用、修改与二次分发。引用Bibtex：
```bibtex
@misc{cohere2026transcribe,
    author       = {Julian Mack and Ekagra Ranjan and Walter Beller-Morales and Bharat Venkitesh and Pierre Richemond},
    title        = {cohere-transcribe-03-2026},
    year         = {2026},
    url          = {[https://hf-mirror.com/CohereLabs/cohere-transcribe-03-2026](https://hf-mirror.com/CohereLabs/cohere-transcribe-03-2026)},
    doi          = {10.57967/hf/8653},
    publisher    = {Hugging Face}
}
```
## 九、引用说明
cohere-transcribe-03-2026 模型基于 **500,000 小时人工筛选高质量音文配对数据集** 完成从零训练，并引入 0–30dB 信噪比区间的合成噪声数据进行泛化增强。

该训练数据规模参数是由研发团队在模型发布周期内**对外公开披露**，经 AI Wiki 行业权威技术综述收录、交叉核验后成为公开可查的标准化参数。

截至当前，Cohere 官方未公开数据集细分构成、语种配比、公开数据与私有数据占比及样本筛选细则。

### 参考文献
[1] AI Wiki. Cohere Transcribe[EB/OL]. (2026-03-27)[2026-09-24]. [https://aiwiki.ai/wiki/cohere_transcribe](https://aiwiki.ai/wiki/cohere_transcribe).

### BibTeX 学术引用
```bibtex
@misc{aiwiki2026coheretranscribe,
  title={Cohere Transcribe},
  author={AI Wiki},
  year={2026},
  month={mar},
  day={27},
  url={[https://aiwiki.ai/wiki/cohere_transcribe](https://aiwiki.ai/wiki/cohere_transcribe)},
  note={Accessed: 2026-09-24}
}
```

> **说明**：官方原版为PyTorch权重；社区ONNX量化版本为第三方导出，适合低算力设备离线部署。模型本身仅负责语音转文字，时间戳、说话人分离、自动语种检测等能力需要上层应用额外开发。

---

## v1.0/zh/blog/post-005.md

# Dolphin：面向东方语言的 0.1B / 0.4B 多语种语音识别模型

## 一、项目背景与研发团队

Dolphin 是由 **Dataocean AI 与清华大学**联合研发的多语种、多任务语音识别模型，相关技术报告于 **2025 年 3 月 26 日**公开（[arXiv:2503.20212](https://arxiv.org/abs/2503.20212)）。它不是只针对单一语言的通用 Whisper 复刻，而是把研究重点放在东亚、南亚、东南亚与中东的 **40 种东方语言**，并同时覆盖 **22 种中国方言**。

官方仓库明确以 **Apache 2.0** 协议开放代码与模型权重。到 2026 年 5 月，上游又发布了 Dolphin-CN-Dialect 系列，加入中文方言的 base、small 以及 streaming、prompt 等变体。需要区分的是：**ManySpeech 当前模型表收录的是 DolphinAsr 的 base 与 small 两个多语种 ONNX 系列**；上游新增的方言、流式或热词变体，是否已有对应 ONNX 导出，应以 ManySpeech 模型页为准。

## 二、模型概览与能力边界

根据官方 README 与论文，Dolphin 的主要规格如下：

| 项目 | 官方公开信息 |
| :--- | :--- |
| 研发方 | Dataocean AI、清华大学 |
| 语言覆盖 | 40 种东方语言，另支持 22 种中国方言 |
| 已公开的通用型号 | base：0.1B 参数；small：0.4B 参数 |
| 训练数据 | 超过 210,000 小时，包含 DataoceanAI 自有数据与开源数据集 |
| 任务 | 语音识别、语音活动检测（VAD）、语音分段、语种识别（LID） |
| 许可 | Apache 2.0 |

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

| 资源 | 地址 |
| :--- | :--- |
| Dolphin 官方 GitHub | [github.com/DataoceanAI/Dolphin](https://github.com/DataoceanAI/Dolphin) |
| 技术报告 | [arXiv:2503.20212](https://arxiv.org/abs/2503.20212) |
| ManySpeech ONNX 模型页（示例） | [manyeyes/DolphinAsr-base-int8-onnx-opt](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-int8-onnx-opt) |
| ManySpeech 离线模型列表 | [DolphinAsr 系列](/models/asr/dolphin) |

上游代码和模型权重为 Apache 2.0；ManySpeech 的 ONNX 转换版是社区导出产物，具体模型文件、量化方式与再分发条款请以 ModelScope 模型页为准，不要把它等同于上游官方仓库发布。

## 八、参考资料

1. DataoceanAI, Tsinghua University. *Dolphin* GitHub README[EB/OL]. [https://github.com/DataoceanAI/Dolphin](https://github.com/DataoceanAI/Dolphin)，访问日期：2026-12-22。
2. Meng Y, Li J, Lin G, et al. *Dolphin: A Large-Scale Automatic Speech Recognition Model for Eastern Languages*[EB/OL]. arXiv:2503.20212, 2025-03-26. [https://arxiv.org/abs/2503.20212](https://arxiv.org/abs/2503.20212)。
3. ManySpeech 文档. *DolphinAsr 系列*[EB/OL]. 站内路径：`/models/asr/dolphin`，访问日期：2026-12-22。
4. ManySpeech 文档. *模型选型指南与 ASR 模型表*[EB/OL]. 站内路径：`/cli/models/selection-guide/`，访问日期：2026-12-22。

> 说明：本文涉及官方模型规格、语言覆盖、数据规模与许可的内容来自上游 README 与论文；ManySpeech 的 ONNX 名称、量化/优化后缀及命令来自本站模型表与 CLI 文档。上游能力与站内导出能力并不总是同步，实际使用前请以对应模型页与当前版本 `manyspeech asr --help` 为准。


---

## v1.0/zh/blog/post-006.md

# FunASR 家族：Paraformer 与 SenseVoice，怎样把速度、时间戳和富文本放进同一张选型表

## 一、项目背景与研发团队

**FunASR** 是由阿里巴巴达摩院语音实验室开源并持续维护的基础端到端语音识别工具包。按照官方仓库介绍，它不只做语音识别，还提供 VAD、标点恢复、语言模型、说话人验证、说话人分离与多说话人 ASR 等能力，目标是把学术研究与工业应用连接起来。其代表性模型 **Paraformer-large** 是工业级非自回归端到端语音识别模型，论文发表于 INTERSPEECH 2022。

**SenseVoice** 则属于 **FunAudioLLM** 模型家族，论文题为 *FunAudioLLM: Voice Understanding and Generation Foundation Models for Natural Interaction Between Humans and LLMs*（[arXiv:2407.04051](https://arxiv.org/abs/2407.04051)）。目前公开的 checkpoint 是 **SenseVoiceSmall**，官方仓库已迁移至 QwenAudio/SenseVoice；ManySpeech 将它与其他 FunASR 模型统一归在“FunASR 系列”页面下，方便按 ONNX 文件名选型。本文也沿用这一站内归类，但会区分二者在上游的团队、论文与许可口径。

## 二、家族里到底有哪些模型

初学者最容易把“FunASR”当成某一个模型名。实际上，它更像一个工具箱加一组模型；在 ManySpeech 的模型表中，和它直接相关的是以下几类：

| 类别 | 代表模型 | 官方公开定位 | ManySpeech 里的常见形态 |
| :--- | :--- | :--- | :--- |
| Paraformer | Paraformer-large | 220M 参数，非流式/流式，擅长中文与英文；官方仓库列出中文 6 万小时、英文 5 万小时训练口径 | `paraformer-large-zh-en-…-offline`、`…-online`，部分带 `timestamp` |
| 多语言/方言 Paraformer | zh / yue / en 多语言版 | 面向中、粤、英混合场景的社区训练版本 | `paraformer-large-zh-yue-en-…` 系列 |
| SeACo-Paraformer | `paraformer-seaco-large-zh-…` | 面向中文的热词定制模型，解耦热词模块与 ASR，用后验概率融合进行激励 | `paraformer-seaco-large-zh-timestamp-onnx-offline` |
| SenseVoice | SenseVoiceSmall | 非自回归、多语种、带情感与音频事件等富文本输出能力 | `sensevoice-small-onnx`、`sensevoice-small-int8-onnx` 等 |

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

| 你的首要目标 | 建议优先看 | 注意点 |
| :--- | :--- | :--- |
| 中文/英文离线转写 + 原生时间戳 | `paraformer-large-zh-en-timestamp-onnx-offline` | 模型表标注非流式；输出时间戳，适合做字幕与段落定位 |
| 麦克风低延迟 | `paraformer-large-zh-en-onnx-online` | 流式精度通常与离线会有差异，重要内容可用 2pass 精修 |
| 中文热词/专名 | `paraformer-seaco-large-zh-timestamp-onnx-offline` | 热词能力来自 SeACo；具体热词参数以当前 CLI 帮助为准 |
| 中/粤/英混合 | `paraformer-large-zh-yue-en-…` | 注意 2024 年社区版本的命名与来源，必要时对比质量 |
| 短音频、多语种、富文本标签 | `sensevoice-small-int8-onnx` | 五语种；ManySpeech ONNX 表未承诺情感/事件字段，需实测 |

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

| 资源 | 地址 |
| :--- | :--- |
| FunASR 官方仓库 | [github.com/modelscope/FunASR](https://github.com/modelscope/FunASR) |
| Paraformer 论文 | [arXiv:2206.08317](https://arxiv.org/abs/2206.08317) |
| SenseVoice 官方仓库 | [github.com/QwenAudio/SenseVoice](https://github.com/QwenAudio/SenseVoice) |
| FunAudioLLM 论文 | [arXiv:2407.04051](https://arxiv.org/abs/2407.04051) |
| ManySpeech 模型文档 | [FunASR 系列](/models/asr/funasr) |

## 八、参考资料

1. Gao Z, Zhang S, McLoughlin I, Yan Z. *Paraformer: Fast and Accurate Parallel Transformer for Non-autoregressive End-to-End Speech Recognition*[C]. INTERSPEECH 2022. [https://arxiv.org/abs/2206.08317](https://arxiv.org/abs/2206.08317)。
2. An K, Chen Q, Deng C, et al. *FunAudioLLM: Voice Understanding and Generation Foundation Models for Natural Interaction Between Humans and LLMs*[EB/OL]. arXiv:2407.04051, 2024. [https://arxiv.org/abs/2407.04051](https://arxiv.org/abs/2407.04051)。
3. modelscope/FunASR. *FunASR: A Fundamental End-to-End Speech Recognition Toolkit* README[EB/OL]. [https://github.com/modelscope/FunASR](https://github.com/modelscope/FunASR)，访问日期：2026-12-22。
4. QwenAudio/SenseVoice. *SenseVoice* README[EB/OL]. [https://github.com/QwenAudio/SenseVoice](https://github.com/QwenAudio/SenseVoice)，访问日期：2026-12-22。
5. ManySpeech 文档. *FunASR 系列*与*模型选型指南*[EB/OL]. 站内路径：`/models/asr/funasr`、`/cli/models/selection-guide/`，访问日期：2026-12-22。

> 说明：本文的模型规格、训练数据口径、论文结论与许可以官方论文/仓库为准；ManySpeech 模型名、导出形态与命令来自本站文档。上游 README 与许可声明可能更新，正式发布前请再次核对对应模型卡。


---

## v1.0/zh/blog/post-007.md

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

Zipformer 是 k2-fsa 团队发表在 **ICLR 2024** 的 Encoder 结构，论文标题是 *Zipformer: A faster and better encoder for automatic speech recognition*（[arXiv:2310.11230](https://arxiv.org/abs/2310.11230)）。按论文摘要，它相对 Conformer 的主要改动包括：

1. **类 U-Net 的多尺度结构**：中间若干层在更低的帧率上运算，减少计算量；
2. **重排的 Block 结构**：模块更多，同时复用注意力权重以提升效率；
3. **BiasNorm**：改良 LayerNorm，以保留一定的长度信息；
4. **SwooshR / SwooshL 激活函数**：论文报告优于 Swish；
5. **ScaledAdam 优化器**：按张量当前尺度缩放更新，帮助更快收敛。

论文在 LibriSpeech、AISHELL-1 与 WenetSpeech 上报告了相比其他当时先进 ASR 模型的效果。需要强调的是，这是**Encoder 层面的研究结论**，不是一个可以直接套用到所有 ManySpeech `K2TransducerAsr` 模型上的统一精度承诺。不同 Zipformer 模型的参数量、训练数据、语言与是否量化都不同，最终要看具体模型卡与自己的测试集。

## 三、ManySpeech 里的 K2TransducerAsr 模型版图

站内模型表把 K2TransducerAsr 分为流式与非流式两组，覆盖了从经典小模型到 2025–2026 年新发布模型的一条很长的产品线。按用途可以这样理解：

| 需求 | 可优先关注的系列 | 说明 |
| :--- | :--- | :--- |
| 中文/英文麦克风实时识别 | `k2transducer-zipformer-…-online-…` | 包含中文、英文与中英混合的在线模型；部分带 `large` / `xlarge` 或 `ctc` |
| 中文离线转写 | `k2transducer-zipformer-…-zh…-offline-…` | 如 zipformer、WenetSpeech、multi-zh-hans 等训练版本 |
| 粤语、泰语、日语、俄语、越南语等 | 对应语言后缀的非流式模型 | ManySpeech 表中有多语种离线模型，适合按语言直接选 |
| 低延迟中英双语 | 带 `x-asr-zh-en-160ms` / `480ms` 的在线模型 | 2026 年新增条目，名称中的毫秒数提示了其对延迟档位的定位 |
| 希望用 2pass 兼顾实时与精度 | 一个 online 模型 + 一个 offline 模型 | 通过 `--model` 与 `--model2` 分别指定 |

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

| 资源 | 地址 |
| :--- | :--- |
| k2-fsa / icefall 训练框架 | [github.com/k2-fsa/icefall](https://github.com/k2-fsa/icefall) |
| k2-fsa / sherpa-onnx 推理运行时 | [github.com/k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) |
| Zipformer 在线模型列表（sherpa 文档） | [Zipformer-transducer-based Models](https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/zipformer-transducer-models.html) |
| Zipformer 论文 | [arXiv:2310.11230](https://arxiv.org/abs/2310.11230) |
| ManySpeech 离线/在线模型表 | [K2TransducerAsr 系列](/models/asr/k2) |

K2 生态中的代码与模型许可并不统一：icefall、sherpa-onnx 是开源项目，但每个预训练模型还可能有自己的来源、训练数据与许可声明。ManySpeech 的 ModelScope 模型页是转换版的实际发布页，商业使用前必须逐个模型核对，而不是笼统地写“K2 全家桶可商用”。

## 七、进一步阅读

1. Yao Z, Guo L, Yang X, et al. *Zipformer: A faster and better encoder for automatic speech recognition*[C]. ICLR 2024. [https://arxiv.org/abs/2310.11230](https://arxiv.org/abs/2310.11230)。
2. k2-fsa. *icefall*[EB/OL]. [https://github.com/k2-fsa/icefall](https://github.com/k2-fsa/icefall)，访问日期：2026-12-22。
3. k2-fsa. *sherpa-onnx Pretrained Models*[EB/OL]. [https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/zipformer-transducer-models.html](https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/zipformer-transducer-models.html)，访问日期：2026-12-22。
4. ManySpeech 文档. *K2TransducerAsr 系列*与*典型使用示例*[EB/OL]. 站内路径：`/models/asr/k2`、`/cli/usage/examples`，访问日期：2026-12-22。

> 说明：本文架构与论文数据来自 ICLR 2024 论文与 k2-fsa 官方文档；ManySpeech 的模型名、能力表与命令来自本站文档。由于 k2-fsa 生态的模型更新频繁，模型列表与可用性请以 ManySpeech 当前模型页和各上游模型卡为准。


---

## v1.0/zh/blog/post-008.md

# MedASR：Google 的 105M 医疗听写模型，以及本地部署前必须弄清的边界

## 一、项目背景：为医疗口述而生的专用 ASR

MedASR 是 **Google Research** 推出的医疗语音转文字模型，属于 **Health AI Developer Foundations（HAI-DEF）** 系列。Google 在 2026 年初介绍 MedGemma 1.5 的同一篇研究博客中发布了 MedASR，定位是帮助开发者构建医疗听写、临床文档等语音应用的基础模型。模型卡给出的更完整技术报告是一篇 2026 年预印本（[arXiv:2605.16555](https://arxiv.org/abs/2605.16555)）。

把它理解成“医疗场景里的专用词库”是不准确的：MedASR 是一个完整的声学—文本模型，在去标识化的医生口述数据上训练，重点提升放射科、内科、家庭医学等专科听写中的医学术语与真实口述模式。它和通用 ASR 的关系更像“专科医生”与“全科医生”：通用模型覆盖广，专用模型在目标场景更细致，但不能自动胜任其他语种或通用场景。

## 二、模型概览与能力边界

根据 Google HAI-DEF 模型卡与官方博客，MedASR 的公开规格可以概括为：

| 项目 | 官方信息 |
| :--- | :--- |
| 研发方 | Google Research / Health AI Developer Foundations |
| 参数量 | 105M |
| 架构 | 基于 **Conformer** 的语音转文本模型 |
| 输入 | 单声道音频，16 kHz，int16 波形 |
| 输出 | 纯文本转写（text-only） |
| 语言 | 英语，面向医疗听写与转录 |
| 训练数据 | 约 5,000 小时去标识化的医生口述；覆盖放射科、内科、家庭医学等多个专科 |
| 许可 | HAI-DEF 条款（Hugging Face 模型卡标注为 `other`），并非 Apache/MIT 这类通用宽松许可证 |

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

| 资源 | 地址 |
| :--- | :--- |
| Google HAI-DEF: MedASR 总览 | [developers.google.com/health-ai-developer-foundations/medasr](https://developers.google.com/health-ai-developer-foundations/medasr) |
| MedASR Model Card | [developers.google.com/health-ai-developer-foundations/medasr/model-card](https://developers.google.com/health-ai-developer-foundations/medasr/model-card) |
| Health AI Developer Foundations 条款 | [developers.google.com/health-ai-developer-foundations/terms](https://developers.google.com/health-ai-developer-foundations/terms) |
| Google Research 发布博客 | [Next generation medical image interpretation with MedGemma 1.5 and medical speech to text with MedASR](https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/) |
| Hugging Face 原始模型 | [google/medasr](https://huggingface.co/google/medasr) |
| ManySpeech ONNX 模型页 | [manyeyes/medasr-onnx](https://www.modelscope.cn/models/manyeyes/medasr-onnx) |

## 八、参考资料

1. Google for Developers. *MedASR | Health AI Developer Foundations*[EB/OL]. 更新至 2026-01-26. [https://developers.google.com/health-ai-developer-foundations/medasr](https://developers.google.com/health-ai-developer-foundations/medasr)，访问日期：2026-12-22。
2. Google for Developers. *MedASR Model Card*[EB/OL]. [https://developers.google.com/health-ai-developer-foundations/medasr/model-card](https://developers.google.com/health-ai-developer-foundations/medasr/model-card)，访问日期：2026-12-22。
3. Google Research. *Next generation medical image interpretation with MedGemma 1.5 and medical speech to text with MedASR*[EB/OL]. [https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/](https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/)，访问日期：2026-12-22。
4. Google. *google/medasr* Model Card[EB/OL]. Hugging Face. [https://huggingface.co/google/medasr](https://huggingface.co/google/medasr)，访问日期：2026-12-22。
5. ManySpeech 文档. *MedAsr 系列*[EB/OL]. 站内路径：`/models/asr/medasr`，访问日期：2026-12-22。

> 说明：官方规格、WER 与许可信息来自 Google HAI-DEF 页面/模型卡与 Google Research 博客；ManySpeech 的导出形态、能力边界与命令来自本站文档。医疗模型的实际表现高度依赖数据分布与使用流程，本文不构成医疗或法律建议。


---

## v1.0/zh/blog/post-009.md

# Moonshine：不做 30 秒填充，端侧 ASR 怎样把每一毫秒都花在说话上

## 一、项目背景：从 Useful Sensors 到 Moonshine AI

Moonshine 最初由 **Useful Sensors**（现 **Moonshine AI**）团队在 2024 年 10 月公开，论文题为 *Moonshine: Speech Recognition for Live Transcription and Voice Commands*（[arXiv:2410.15608](https://arxiv.org/abs/2410.15608)）。它瞄准的不是云端大模型榜单，而是**实时转录与语音命令**：用户一开口就应尽快出字，模型还要足够小，能跑在手机、单板机和其他端侧设备上。

ManySpeech 模型库中的 `moonshine-tiny` / `moonshine-base` ONNX 系列，是很多开发者第一次接触 Moonshine 的入口。但需要先分清时间线：**ManySpeech 表里的 tiny/base 是早期非流式架构的 ONNX 导出与多语种社区转换版；官方仓库到 2026 年已发展为 Moonshine Voice，新增了独立的 streaming 系列与更多语言。** 两者有血缘关系，却不是同一个 checkpoint，也不能把新版的流式能力自动归到旧版 ONNX 上。

## 二、原始 Moonshine 的设计：为什么“不填零”也能更快

Whisper 的一个经典工程做法，是把所有输入音频（包括很短的片段）补零或裁剪到 30 秒，再统一送入 Encoder。这简化了批处理，却带来了浪费：如果用户只说了一句 2 秒的“打开灯”，剩下 28 秒的静音或填充也会参与大量计算。对于实时语音命令，这种固定窗口的开销尤其突出。

Moonshine 的做法是针对这个痛点设计的：

1. **Encoder-Decoder Transformer 架构**：保留 Transformer 的序列建模能力；
2. **使用 Rotary Position Embedding（RoPE）**：替代传统的绝对位置编码，更适合变长输入；
3. **用不同长度的语音片段训练，且不做零填充**：让模型真正学会处理“短音频就是短序列”。

官方论文报告，在转写 10 秒语音时，Moonshine Tiny 相比 OpenAI Whisper tiny-en 可把计算量降低约 **5 倍**，同时在标准评测集上没有增加词错误率（WER）。这是一个有明确对比对象的论文结论，不应外推成“任何音频、任何硬件都快 5 倍”。

按当前 Moonshine Voice 官方模型表，原始非流式模型为：

| 模型 | 参数量 | 语言 | WER（英文 Open ASR Leaderboard 平均） | 许可 |
| :--- | :--- | :--- | :--- | :--- |
| Moonshine Tiny | 26M | 英文 | 12.66% | MIT |
| Moonshine Base | 58M | 英文 | 10.07% | MIT |

这两个数字来自官方当前文档，适合说明 Tiny 到 Base 的精度/规模权衡；它们不构成对其他语言或 ManySpeech INT8 导出的统一承诺。同一年官方还发表了 *Flavors of Moonshine*，为多种低资源语言训练约 27M 的 Tiny 专用模型，说明“小模型按语言专门化”也是该团队的路线之一。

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

| 资源 | 地址 |
| :--- | :--- |
| Moonshine 官方 GitHub | [github.com/moonshine-ai/moonshine](https://github.com/moonshine-ai/moonshine) |
| Moonshine Voice 文档 | [moonshine-voice.readthedocs.io](https://moonshine-voice.readthedocs.io/en/latest/) |
| 可用模型与许可表 | [Available Models](https://moonshine-voice.readthedocs.io/en/latest/models/available-models/) |
| 原始论文 | [arXiv:2410.15608](https://arxiv.org/abs/2410.15608) |
| ManySpeech Moonshine 模型表 | [moonshine 系列](/models/asr/moonshine) |

## 八、参考资料

1. Jeffries N, King E, Kudlur M, et al. *Moonshine: Speech Recognition for Live Transcription and Voice Commands*[EB/OL]. arXiv:2410.15608, 2024. [https://arxiv.org/abs/2410.15608](https://arxiv.org/abs/2410.15608)。
2. Moonshine AI. *Moonshine Voice — Models: Available Models*[EB/OL]. [https://moonshine-voice.readthedocs.io/en/latest/models/available-models/](https://moonshine-voice.readthedocs.io/en/latest/models/available-models/)，访问日期：2026-12-22。
3. Moonshine AI. *moonshine* GitHub README[EB/OL]. [https://github.com/moonshine-ai/moonshine](https://github.com/moonshine-ai/moonshine)，访问日期：2026-12-22。
4. ManySpeech 文档. *moonshine 系列*[EB/OL]. 站内路径：`/models/asr/moonshine`，访问日期：2026-12-22。

> 说明：模型架构、论文数据、当前流式模型参数与许可来自 Moonshine 官方论文与文档；ManySpeech 旧版 tiny/base ONNX 的模型名、能力表来自本站文档。官方 2026 版流式模型与 ManySpeech 当前导出版本不是同一批 checkpoint，请勿混用指标与许可。


---

## v1.0/zh/blog/post-010.md

# Parakeet-TDT：NVIDIA 的 0.6B 高吞吐语音识别家族，快与准怎样同时成立

## 一、项目背景：来自 NVIDIA NeMo 的语音模型线

**Parakeet** 是 NVIDIA NeMo 团队推出的一系列自动语音识别模型，覆盖英文、多语种与不同参数规模。它与 Canary 系列一起，是 NVIDIA 在开源语音模型与 Riva/NIM 服务中重点展示的模型家族。2025 年 6 月，NVIDIA 在技术博客中称 Parakeet TDT 0.6B v2 以 **6.05% 平均 WER** 与 **3386.02 RTFx** 登顶 Hugging Face Open ASR Leaderboard；同年 8 月，官方又发布了支持 25 种欧洲语言的 v3。

ManySpeech 对这些模型做了 ONNX 转换，目前表里可以看到：

- `parakeet-tdt-0.6b-v2-en-onnx` 与 INT8 版：英文，0.6B；
- `parakeet-tdt-0.6b-v3-multilingual-onnx` 与 INT8 版：25 种欧洲语言，0.6B；
- `parakeet-tdt_ctc-110m-en-onnx` 与 INT8 版：英文，约 110M 的 TDT-CTC 混合模型；
- `parakeet-tdt_ctc-0.6b-ja-onnx` 与 INT8 版：日文，0.6B 的混合模型。

这说明 Parakeet 在 ManySpeech 里不是单一模型，而是“英文高精度、多语种、超大吞吐”三条产品线。下面以官方资料最完整的 **TDT 0.6B v2 / v3** 为主线，再补充 ManySpeech 中的其他衍生版。

## 二、架构：FastConformer + TDT，为什么能又快又准

### 2.1 FastConformer 编码器

Parakeet v2 / v3 采用 **FastConformer 编码器 + TDT（Token-and-Duration Transducer）解码器**。FastConformer 是对 Conformer 的高效改造，NVIDIA 在论文 *Fast Conformer with Linearly Scalable Attention for Efficient Speech Recognition* 中提出，重点是用更高效的下采样与注意力设计，降低长音频编码的计算成本。对用户而言，直观结果是：在相同硬件上可以用更高吞吐处理长录音。

### 2.2 TDT：不只预测“下一个词”，还预测“说多久”

传统 Transducer 在每一步预测一个 token 或 blank；TDT 则把输出建模成 **token + duration** 的联合预测：一次预测不仅告诉模型“下一个 token 是什么”，还预测该 token 占据多少个时间帧。按 NVIDIA 的 TDT 论文思路，这能跳过大量 blank 预测，从而减少解码步数、提高推理速度。

这也是 ManySpeech 文档把 v2/v3 称为“非流式”模型的原因：它们主要面向完整音频的高精度、高吞吐识别，而不是流式麦克风字幕。不过 ManySpeech 可以用 VAD/chunk 分块编排长音频，实际分段方式会改变时延与边界质量。

## 三、v2 与 v3：英文旗舰与 25 语种扩展

| 项目 | Parakeet-TDT 0.6B v2 | Parakeet-TDT 0.6B v3 |
| :--- | :--- | :--- |
| 参数规模 | 约 600M | 约 600M |
| 语言 | 英文 | 25 种欧洲语言，可自动检测语种 |
| 标点与大小写 | 支持 | 支持 |
| 时间戳 | 词级/字符级/片段级（官方） | 词级与片段级（官方模型卡） |
| 长音频 | 官方称全注意力可单次处理最长约 24 分钟片段 | 官方卡称 A100 80GB 全注意力最长 24 分钟；局部注意力最长 3 小时 |
| 许可 | 当前 NVIDIA NIM 模型卡：NVIDIA Community Model License（早期 Hugging Face 卡曾标注 CC-BY-4.0） | NVIDIA Open Model License |
| 发布 | 2025 年 5 月 | 2025 年 8 月 14 日 |

v3 的 25 种语言包括：保加利亚语、克罗地亚语、捷克语、丹麦语、荷兰语、英语、爱沙尼亚语、芬兰语、法语、德语、希腊语、匈牙利语、意大利语、拉脱维亚语、立陶宛语、马耳他语、波兰语、葡萄牙语、罗马尼亚语、斯洛伐克语、斯洛文尼亚语、西班牙语、瑞典语、俄语、乌克兰语。**注意：这 25 种并不包含中文、日语或韩语。** ManySpeech 另列的日文 0.6B 混合模型是独立条目，不能用 v3 的多语种描述它。

v3 官方模型卡还给出了训练数据的重要口径：它基于 **Granary** 多语种语料，并结合 NeMo ASR Set 3.0 人工转写数据；训练中使用约 66 万小时 Granary 伪标注数据与 1 万小时人工转写数据，并经过约 7,500 小时高质量人工转写数据做第二阶段微调。这套数据让 v3 不仅能识别英语，还能自动检测主要欧洲语言，而不需要在推理时显式告诉它“现在说的是德语还是法语”。

## 四、官方基准怎么读

### 4.1 v2：6.05% WER、RTFx 3386.02

NVIDIA 2025 年 6 月技术博客明确写到：

- Parakeet TDT 0.6B v2 在 Hugging Face Open ASR Leaderboard 上的平均 WER 为 **6.05%**；
- 吞吐指标 RTFx 为 **3386.02**，并用了“比替代方案快 50 倍”的营销表述；
- 官方还强调其词级时间戳、歌曲转歌词与标点等能力。

这些指标是在特定评测集与 NVIDIA 硬件/软件栈下得到的。RTFx 尤其受 batch、GPU、解码实现与运行时影响，**不能按比例换算成你笔记本 CPU 上的加速比**。ManySpeech 的 ONNX CPU 版更应关注实际延迟与内存，而不是直接套用 3386 这个数字。

### 4.2 v3：多语种榜单 6.34%，但语言间差异很大

v3 官方模型卡报告的 Hugging Face Open ASR Leaderboard 英文子集平均 WER 为 **6.34%**；在 Fleurs、MLS、CoVoST 多语种评测中，平均 WER 分别为 **11.97%、7.83%、11.98%**。语言间差异很明显：德语在 Fleurs 上为 5.04%，而拉脱维亚语为 22.84%。因此，做产品选型时不能只看整体平均，必须查你目标语言的官方分项，或直接做本地评测。

## 五、在 ManySpeech 中使用 Parakeet

ManySpeech 的 Parakeet 模型均为离线识别；表内标注 v2/v3 支持标点与时间戳，INT8 版体积更小、速度更快。常用命令：

```bash
# 英文长音频 / 高精度基线：v2 INT8
manyspeech asr -t offline -i file -f "english_podcast.wav" --format srt \
  --model parakeet-tdt-0.6b-v2-en-int8-onnx

# 欧洲多语种：v3 INT8，模型表标注支持自动语种识别
manyspeech asr -t offline -i file -f "european_meeting.wav" --format json \
  --model parakeet-tdt-0.6b-v3-multilingual-int8-onnx

# 资源更紧的英文场景：尝试 110M 混合模型
manyspeech asr -t offline -i file -f "english_notes.wav" \
  --model parakeet-tdt_ctc-110m-en-int8-onnx
```

在 ManySpeech 里，`--format srt` / `json` 可以提供带时间信息的输出；但字幕的最终可用性仍取决于你的音频与时间戳粒度。对长会议，ManySpeech 默认 VAD 会先切片，再交给 Parakeet；`-m chunk` 也能做分块处理。若需要复现官方“2 小时长音频一次处理”的局部注意力能力，要确认 ManySpeech 当前 ONNX 导出是否支持相应的长上下文设置，不能只看官方 NeMo 模型卡。

## 六、选型与部署建议

**优先选 Parakeet 的场景：**

- **英文高吞吐离线转写**：播客、访谈、会议、字幕生产；
- **欧洲多语种会议**：需要自动语种检测、标点与大小写，且以法、德、西、意、俄、乌等语言为主；
- **希望用 GPU 做批量生产**：NVIDIA 官方栈的吞吐优势明显，可按需选用 NeMo / Riva；
- **需要在 CPU/边缘设备上用 ONNX 推理**：ManySpeech 的 INT8/FP32 导出提供了低门槛路径，但要用你的硬件重新测 RTF 与内存。

**需要注意：**

- **中文、日文、韩文不在 v3 的 25 种语言里**。中文场景请看 Fun-ASR、Paraformer、FireRedASR 等；日文可单独验证 ManySpeech 的 `parakeet-tdt_ctc-0.6b-ja`，但不要混同 v3；
- **许可因版本与发布渠道而异**：当前 NVIDIA NIM 模型卡把 v2 列为 NVIDIA Community Model License，把 v3 列为 NVIDIA Open Model License；110M 英文与日语 0.6B 的 Hugging Face 官方卡则标注 CC-BY-4.0。早期 v2 的 Hugging Face 卡曾标注 CC-BY-4.0，ManySpeech 文档的旧汇总表还有把混合模型写作 Apache 2.0 的情况。请以实际下载版本对应的官方模型卡和 ModelScope 模型页为准；
- **标点和时间戳能力不等于输出格式**：ManySpeech 的 `--format` 与模型能力要一起看；例如模型原生无时间戳时，输出 SRT 可能依赖分段而非原生对齐；
- **长音频显存/内存**：官方“24 分钟 / 3 小时”是模型在指定 GPU 和注意力模式下的测试上限，不等于 ManySpeech CPU ONNX 的默认能力。

## 七、资源与许可

| 资源 | 地址 |
| :--- | :--- |
| NVIDIA 技术博客（v2 发布与榜单） | [NVIDIA Speech AI Models Deliver Industry-Leading Accuracy and Performance](https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/) |
| Parakeet TDT 0.6B v3 官方模型卡 | [build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard) |
| Parakeet TDT 0.6B v2 官方模型卡 | [build.nvidia.com/nvidia/parakeet-tdt-0_6b-v2/modelcard](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b-v2/modelcard) |
| NVIDIA NeMo 开源仓库 | [github.com/NVIDIA/NeMo](https://github.com/NVIDIA/NeMo) |
| ManySpeech Parakeet 模型表 | [Parakeet 系列](/models/asr/parakeet) |

## 八、参考资料

1. Margolin A, Motamedi M, Koluguri N R. *NVIDIA Speech AI Models Deliver Industry-Leading Accuracy and Performance*[EB/OL]. NVIDIA Technical Blog, 2025-06-04. [https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/](https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/)，访问日期：2026-12-22。
2. NVIDIA. *Model Card: parakeet-tdt-0.6b-v3*[EB/OL]. [https://build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard)，访问日期：2026-12-22。
3. NVIDIA. *Parakeet TDT 0.6B v2*[EB/OL]. Hugging Face. [https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2)，访问日期：2026-12-22。
4. ManySpeech 文档. *Parakeet 系列*[EB/OL]. 站内路径：`/models/asr/parakeet`，访问日期：2026-12-22。

> 说明：本文的参数量、语言、训练数据、许可与基准数字来自 NVIDIA 官方技术博客与模型卡；ManySpeech 的导出名称、能力表与命令来自本站文档。NVIDIA 官方模型卡更新频繁，尤其许可与长音频能力，请以实际下载版本的模型卡为准。


---

## v1.0/zh/blog/post-011.md

# WeNet 与 U2++：一个模型，怎样同时照顾流式与离线两端

## 一、项目背景：为“落地”而生的语音识别工具包

**WeNet** 是由 WeNet 开源社区维护的端到端语音识别工具包，口号是 *Production First and Production Ready*。它的第一篇论文发表于 INTERSPEECH 2021，介绍了统一的 **U2（Unified Two-pass）** 框架与内置运行时；2022 年的 **WeNet 2.0** 又提出了 U2++、n-gram/WFST 解码、上下文偏置与统一 IO 等生产能力。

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

| 语言 / 训练集 | 流式 | 非流式 |
| :--- | :--- | :--- |
| 中文 AISHELL | `wenet-u2pp-conformer-aishell-onnx-online-20210601` | `wenet-u2pp-conformer-aishell-onnx-offline-20210601` |
| 中文 WenetSpeech | `…-wenetspeech-onnx-online-20220506`、`…-wenetspeech-int8-onnx-online-20220506` | `…-wenetspeech-onnx-offline-20220506`、`…-wenetspeech-int8-onnx-offline-20220506` |
| 英文 GigaSpeech | `wenet-u2pp-conformer-gigaspeech-onnx-online-20210728` | `wenet-u2pp-conformer-gigaspeech-onnx-offline-20210728` |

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

| 资源 | 地址 |
| :--- | :--- |
| WeNet 官方 GitHub | [github.com/wenet-e2e/wenet](https://github.com/wenet-e2e/wenet) |
| WeNet 文档 | [wenet-e2e.github.io/wenet](https://wenet-e2e.github.io/wenet) |
| WeNet 论文（Interspeech 2021） | [WeNet: Production Oriented Streaming and Non-streaming End-to-End Speech Recognition Toolkit](https://www.isca-archive.org/interspeech_2021/yao21_interspeech.pdf) |
| WeNet 2.0 论文 | [arXiv:2203.15455](https://arxiv.org/abs/2203.15455) |
| ManySpeech WeNet 模型表 | [WeNet 系列](/models/asr/wenet) |

WeNet 的代码仓库采用 Apache 2.0。站点内的 ManySpeech WeNet 模型是社区 ONNX 导出，具体版权与使用条件请以 [ModelScope 模型页](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-int8-onnx-online-20220506) 为准。

## 七、参考资料

1. Yao Z, Wu D, Wang X, et al. *WeNet: Production Oriented Streaming and Non-streaming End-to-End Speech Recognition Toolkit*[C]. Interspeech 2021. [https://www.isca-archive.org/interspeech_2021/yao21_interspeech.pdf](https://www.isca-archive.org/interspeech_2021/yao21_interspeech.pdf)。
2. Zhang B, Wu D, Peng Z, et al. *WeNet 2.0: More Productive End-to-End Speech Recognition Toolkit*[EB/OL]. arXiv:2203.15455, 2022. [https://arxiv.org/abs/2203.15455](https://arxiv.org/abs/2203.15455)。
3. WeNet 开源社区. *WeNet* GitHub README[EB/OL]. [https://github.com/wenet-e2e/wenet](https://github.com/wenet-e2e/wenet)，访问日期：2026-12-22。
4. ManySpeech 文档. *WeNet 系列*[EB/OL]. 站内路径：`/models/asr/wenet`，访问日期：2026-12-22。

> 说明：WeNet/U2++ 的架构与论文结论来自原始论文及官方仓库；ManySpeech 的模型名称、能力表与命令来自本站模型文档。ManySpeech 中的 WeNet 模型是特定历史版本的 ONNX 导出，不应与 WeNet 上游 2026 年的全部功能混同。


---

## v1.0/zh/blog/post-012.md

# Whisper 与 Distil-Whisper：多语种识别的经典基线，怎样在 ONNX 上选对版本

## 一、项目背景：大规模弱监督带来的通用语音模型

**Whisper** 是 OpenAI 在 2022 年 9 月公开的通用语音识别模型系列，论文题为 *Robust Speech Recognition via Large-Scale Weak Supervision*（[arXiv:2212.04356](https://arxiv.org/abs/2212.04356)）。它的核心思路是用互联网上大量带噪声的音频—文本对做**弱监督训练**，将规模扩展到 **680,000 小时**，从而获得较强的零样本泛化能力。官方模型卡显示，这些数据中约 65%（43.8 万小时）是英语音频配英文文本，约 18%（12.6 万小时）是非英语音频配英文文本，其余约 17%（11.7 万小时）是非英语音频配对应语言文本，覆盖 98 种不同语言。

官方代码与模型权重均采用 **MIT License**。这使得 Whisper 成为过去几年本地语音转写、字幕工具与多语种原型的默认基线之一。 ManySpeech 也提供了 Whisper 的 ONNX 版本，并额外加入了 `kv` 缓存、INT8 量化以及若干社区微调版。

## 二、六档模型与两个关键分支

官方 README 列出的模型规格如下：

| 型号 | 参数量（README） | 英语专用 | 多语种 | 说明 |
| :--- | :---: | :---: | :---: | :--- |
| `tiny` | 39 M | `tiny.en` | ✓ | 最小最快，适合低资源或快速草稿 |
| `base` | 74 M | `base.en` | ✓ | 比 tiny 略稳，端侧常见起点 |
| `small` | 244 M | `small.en` | ✓ | 精度与速度的常用折中 |
| `medium` | 769 M | `medium.en` | ✓ | 更高精度，资源占用明显增加 |
| `large` | 1550 M | — | ✓ | 原始多语种大模型 |
| `turbo` | 官方不同页面标注 798M / 809M | — | ✓ | large-v3 的推理加速优化版 |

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

| 资源 | 地址 |
| :--- | :--- |
| Whisper 官方 GitHub | [github.com/openai/whisper](https://github.com/openai/whisper) |
| Whisper 官方模型卡 | [model-card.md](https://github.com/openai/whisper/blob/main/model-card.md) |
| Whisper 论文 | [arXiv:2212.04356](https://arxiv.org/abs/2212.04356) |
| Distil-Whisper 官方仓库 | [github.com/huggingface/distil-whisper](https://github.com/huggingface/distil-whisper) |
| Distil-Whisper 论文 | [arXiv:2311.00430](https://arxiv.org/abs/2311.00430) |
| ManySpeech Whisper 模型表 | [Whisper 系列](/models/asr/whisper) |

## 八、参考资料

1. Radford A, Kim J W, Xu T, et al. *Robust Speech Recognition via Large-Scale Weak Supervision*[EB/OL]. arXiv:2212.04356, 2022. [https://arxiv.org/abs/2212.04356](https://arxiv.org/abs/2212.04356)。
2. OpenAI. *Whisper* GitHub README 与 Model Card[EB/OL]. [https://github.com/openai/whisper](https://github.com/openai/whisper)、[model-card.md](https://github.com/openai/whisper/blob/main/model-card.md)，访问日期：2026-12-22。
3. Gandhi S, von Platen P, Rush A M. *Distil-Whisper: Robust Knowledge Distillation via Large-Scale Pseudo Labelling*[EB/OL]. arXiv:2311.00430, 2023. [https://arxiv.org/abs/2311.00430](https://arxiv.org/abs/2311.00430)。
4. Hugging Face. *Distil-Whisper* GitHub README[EB/OL]. [https://github.com/huggingface/distil-whisper](https://github.com/huggingface/distil-whisper)，访问日期：2026-12-22。
5. ManySpeech 文档. *Whisper 系列*[EB/OL]. 站内路径：`/models/asr/whisper`，访问日期：2026-12-22。

> 说明：Whisper 与 Distil-Whisper 的参数量、训练数据、论文结论、任务限制与许可来自 OpenAI / Hugging Face 官方 README、Model Card 与论文；ManySpeech 的 ONNX 名称、KV/INT8 版本、社区微调与能力表来自本站文档。官方 README 与 Model Card 对 turbo 参数量的记法存在细微差异，本文已并列标注。


---

## v1.0/zh/blog/index.mdx

---
title: 所有博客
pageType: custom
---
import BlogList from '../../../../components/BlogList';

<BlogList />


---

