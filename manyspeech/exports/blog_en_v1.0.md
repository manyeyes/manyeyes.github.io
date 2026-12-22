## v1.0/en/blog/post-001.md

---
title: "X-ASR-zh-en: Lightweight High-Accuracy Bilingual Offline Streaming Speech Recognition Model"
date: "2026-06-02"
tags: ["ASR", "Speech Recognition", "Bilingual", "Open Source Model", "Lightweight Deployment"]
excerpt: "X-ASR-zh-en is an ultra-lightweight Chinese-English bilingual speech recognition model developed by Shanghai Jiao Tong University, Fudan University, and Huazhong University of Science and Technology. With only 0.16B parameters, it supports unified streaming/offline dual-mode inference, natively handles code-switching, automatic punctuation, and English case normalization. Pure CPU deployment, open-sourced under Apache 2.0, free for commercial use."
sidebar: true
---

# X-ASR-zh-en: Lightweight High-Accuracy Bilingual Offline Streaming Speech Recognition Model

## 1. Project Background and R&D Team

### 1.1 Industry R&D Background

Under the mainstream demands of local offline voice interaction, privacy-preserving real-time transcription, and mixed Chinese-English bilingual recognition, existing open-source ASR models generally have shortcomings: large-parameter models have high deployment costs and cannot be lightweighted, while lightweight models suffer from insufficient bilingual recognition accuracy, incompatibility between streaming and offline inference, and weak generalization. To address these core pain points, a multi-university research team jointly developed the **X-ASR-zh-en Chinese-English bilingual offline streaming unified ASR model**, featuring ultra-lightweight size, high accuracy, low latency, and unified dual-mode adaptation. It balances academic research and industrial lightweight deployment needs, providing developers with a low-cost, zero-threshold bilingual speech recognition solution.

### 1.2 R&D Team and Open Source Statement

**R&D Institution**: Led by Shanghai Jiao Tong University and Shanghai Innovation Institute, in collaboration with Fudan University and Huazhong University of Science and Technology. It is an open-source lightweight speech recognition achievement of industry-university-research integration.

**Open Source License**: The model is officially released under the **Apache 2.0 open source license**, with fully open weights, source code, and deployment resources. It supports **personal learning, academic research, and free commercial use** without additional licensing barriers.

## 2. Model Overview

X-ASR-zh-en is a lightweight unified Chinese-English bilingual speech recognition model built on the Icefall, K2 framework and Zipformer Transducer core architecture. Trained on **1 million hours** of open-source and collected bilingual speech data, it has only **0.16B ultra-small parameters**. The core breakthrough is **unified streaming real-time recognition and offline high-precision recognition dual-mode inference** in a single model, without switching weights or code logic.

The model natively supports multi-granularity low-latency inference, providing four standard chunk modes: 160ms / 480ms / 960ms / 1920ms, perfectly adapting to different latency requirement scenarios. It also natively supports mixed Chinese-English recognition, automatic punctuation insertion, and English case normalization. With ONNX quantization optimization, it achieves low-latency inference on pure CPU without GPU power or cloud data upload, balancing extreme lightweight deployment and high recognition accuracy, comprehensively outperforming peer open-source lightweight ASR models.

## 3. Core Architecture and Capabilities

### 3.1 Underlying Architecture Advantages

The model adopts the industry-leading Zipformer Transducer efficient时序 modeling architecture, which, compared to traditional CNN/RNN architectures, has stronger long-sequence contextual modeling capabilities, effectively optimizing recognition errors in long-form speech and complex environments. Combined with fine-grained training scheduling using the Icefall and K2 frameworks, it greatly improves training convergence stability and bilingual generalization ability, serving as the core architectural support for achieving high-precision dual-mode inference with a very small parameter count.

### 3.2 Core Feature Highlights

- **Unified Dual-Mode Inference**: A single model with one set of weights natively supports both real-time streaming decoding and offline full-sequence decoding, adapting to various speech recognition business scenarios.

- **Multi-Granularity Low-Latency Adaptation**: Built-in four inference chunk sizes (160ms, 480ms, 960ms, 1920ms) flexibly adapt to different scenarios such as ultra-low-latency live streaming, standard meeting transcription, and long-form batch recognition.

- **Native Bilingual Capability**: Unified bilingual modeling training accurately supports mixed Chinese-English speech recognition, automatically outputting standardized punctuation and English case formatting.

- **Zero-Compute Deployment**: With 0.16B ultra-light parameters, it supports pure CPU inference. With ONNX quantization optimization, it enables rapid lightweight deployment on both edge devices and servers.

- **Standardized Open-Source Deployment**: Natively adapted to the [Sherpa-ONNX](https://github.com/k2-fsa/sherpa-onnx) official deployment ecosystem, providing complete ONNX inference files, server scripts, and testing tools for out-of-the-box use and strong extensibility.

## 4. Core Performance Metrics (Industry Benchmarks)

All evaluations use greedy search decoding, with WER (Word Error Rate) and CER (Character Error Rate) as the core metrics. Lower values indicate higher recognition accuracy. All results are reproducible standard benchmark data.

### 4.1 Overall Performance on General Benchmarks

| Mode          | Chunk Size | LibriSpeech-Clean | LibriSpeech-Other | GigaSpeech | WenetSpeech-Net | WenetSpeech-Meeting |
|---------------|------------|-------------------|-------------------|------------|-----------------|---------------------|
| Streaming     | 160ms      | 3.91              | 10.17             | 10.97      | 9.45            | 12.04               |
| Streaming     | 480ms      | 3.14              | 7.57              | 9.77       | 7.38            | 9.31                |
| Streaming     | 960ms      | 3.12              | 7.22              | 9.62       | 6.96            | 8.84                |
| Streaming     | 1920ms     | 2.84              | 6.47              | 9.46       | 6.42            | 8.03                |
| Offline       | -          | **2.69**          | **5.76**          | **9.23**   | **5.96**        | **7.20**            |

*Note: Bold values indicate the best accuracy in the current test; offline mode achieves the global optimal results.*

### 4.2 Horizontal Comparison with Mainstream Open-Source Models

Under unified benchmark conditions, X-ASR-zh-en, with only 0.16B ultra-small parameters, achieves recognition accuracy far exceeding comparable lightweight models and significantly narrows the performance gap with large-parameter models. It achieves an extreme balance among computing cost, deployment barrier, and recognition accuracy, offering significant advantages for deployment. The comprehensive average error is the average result across the five general datasets; lower values indicate better performance.

| Rank | Model Name         | Parameters | Comprehensive Avg. Error | Core Features                                      |
|------|--------------------|------------|--------------------------|----------------------------------------------------|
| 1    | Qwen3-ASR          | 1.7B       | 4.882                    | Large-parameter high accuracy, high compute demand |
| 2    | Qwen3-ASR          | 0.6B       | 5.702                    | Balanced accuracy and compute                     |
| 3    | **X-ASR-zh-en (offline)** | **0.16B**  | **6.036**                | Ultra-light, bilingual unified, zero-GPU, all-scene |
| 4    | SenseVoice-small   | 0.234B     | 6.762                    | General scene adaptation, larger size, lower accuracy |
| 5    | VibeVoice-ASR      | 9B         | 9.792                    | Huge parameters, extremely high deployment barrier |

### 4.3 Vertical Domain Detailed Performance (Bilingual)

The model was evaluated on 12 vertical domains based on GigaSpeechBench, covering a wide range of specialized speech recognition scenarios. It performs stably in dense professional vocabulary scenarios, demonstrating excellent vertical domain adaptability and meeting high-precision requirements in specialized fields.

#### Chinese Vertical Domain CER (%)

| Mode   | Chunk | ARG | AIT | ART | BIO | ECM | ENG | ENT | FIN | HUM | LAW | MED | MIL |
|--------|-------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| Offline| -     | 6.56| 4.54| 2.77| 5.04| 2.99| 2.32| 6.02| 1.94| 7.64| 4.20| 2.90| 1.68|

#### English Vertical Domain WER (%)

| Mode   | Chunk | ARG | AIT | ART | BIO | ECM | ENG | ENT | FIN | HUM | LAW | MED | MIL |
|--------|-------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| Offline| -     | 4.09| 8.28| 6.73| 5.48| 4.12| 4.30|12.30| 4.94| 6.17|10.41| 5.35| 5.61|

## 5. Inference Deployment

The officially recommended runtime for X-ASR-zh-en is [**Sherpa-ONNX**](https://github.com/k2-fsa/sherpa-onnx). The model natively fits into this open-source deployment ecosystem, providing complete ONNX inference files, server scripts, and testing tools to meet professional developers' needs for project integration, batch inference, WebSocket streaming services, and other engineering scenarios. To accommodate different user needs, this section provides both the official standard deployment solution and a lightweight quick-experience solution, balancing engineering deployment and fast testing.

### 5.1 Official Standard Deployment: Sherpa-ONNX Engineering Deployment

The project repository includes complete Sherpa-ONNX deployment resources, including ONNX encoder, decoder, joiner weight files for multiple chunk-size models, and supporting inference scripts, enabling CPU lightweight streaming service deployment for rapid construction of real-time speech recognition services, suitable for secondary development and production deployment.

#### Environment Setup Steps

After downloading the complete project resources, navigate to the deployment directory, initialize a virtual environment, and install dependencies:

```bash
cd deployment
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

#### Start Streaming Inference Server

Using the 160ms low-latency model as an example, start the CPU streaming recognition service with customizable port, threads, and decoding parameters:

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

#### Test Inference with Audio File

After the server is running, use the client script to load a local WAV file and simulate real-time streaming inference:

```bash
python infer_and_client/sherpa_streaming_client.py \
  --server-uri ws://127.0.0.1:8766 \
  --wav /path/to/test.wav \
  --chunk-ms 100 \
  --simulate-realtime 1
```

### 5.2 Minimalist Inference: ManySpeech-CLI Command Line (Quick Experience)

**[ManySpeech](https://github.com/manyeyes/ManySpeech)** is an open-source speech AI model inference project that serves as a general ONNX speech model inference SDK, supporting secondary development and custom functional extensions by developers, adapting to various lightweight speech recognition model deployments. **ManySpeech-CLI** is a lightweight command-line tool built on the ManySpeech core. It removes complex development configurations and focuses on zero-threshold out-of-the-box use, suitable for ordinary users to quickly experience model capabilities and for developers to perform daily functional verification.

This tool is fully compatible with the entire X-ASR-zh-en model family, supporting microphone real-time capture, streaming real-time decoding, mixed Chinese-English recognition, automatic punctuation, and case normalization, without manually loading weights or complex engineering deployment. It is the optimal lightweight solution for quickly verifying model performance.

#### Using Real-time Microphone Inference in Terminal

After completing the [ManySpeech-CLI installation](https://manyeyes.github.io/manyspeech/cli/getting-started/installation.html), run the following command in the terminal to start low-latency real-time bilingual speech recognition:

```bash
manyspeech asr -t online -md k2transducer-zipformer-x-asr-zh-en-480ms-onnx-online-20260601 -m chunk -i mic
```

#### Explanation of Core Command Parameters

- **-t online**: Specifies real-time streaming inference mode, suitable for microphone live audio input, ensuring low-latency output.
- **-md k2transducer-zipformer-x-asr-zh-en-480ms-onnx-online-20260601**: Loads the 480ms balanced model, balancing recognition accuracy and inference latency, suitable for most daily and office scenarios.
- **-m chunk**: Enables chunk-based streaming inference mechanism, matching the model's native decoding architecture for smooth and stable recognition.
- **-i mic**: Specifies the microphone as the audio input source for real-time capture and instant transcription.

After running the command, the terminal continuously listens to microphone input and automatically performs mixed Chinese-English speech recognition, punctuation insertion, and English case normalization. Ordinary users can quickly experience the model's capabilities, and developers can perform secondary development based on the ManySpeech open-source core to quickly integrate the model's inference capabilities into their own projects.

## 6. Online Demo Experience

The project provides an official online demo based on Sherpa-ONNX deployment. Without local deployment or environment configuration, you can directly experience X-ASR-zh-en's bilingual streaming recognition in a web browser, intuitively feeling the model's low-latency, high-accuracy recognition ability.

**Online Demo URL**: [https://stream-asr.sjtuxlance.com/](https://stream-asr.sjtuxlance.com/)

The project also includes demo video resources to visually see the model's real-time recognition performance, helping users quickly understand the overall capability and interactive experience.

## 7. Open Source Access Channels

All model resources are fully open-sourced and released on multiple platforms, including the complete project source code, multi-size ONNX model weights, deployment scripts, test cases, bilingual documentation, and other files, adapting to users with different network environments:

- **[GitHub](https://github.com/Gilgamesh-J/X-ASR)**: Complete project source code, change logs, issue tracking, development documentation, and training reference resources, suitable for in-depth development and project follow-up.
- **[Hugging Face Hub](https://huggingface.co/GilgameshWind/X-ASR-zh-en)**: One-click download of model weights, adapted to HF ecosystem deployment, providing model cards and version management.
- **[ModelScope](https://www.modelscope.ai/Gilgamesh-J/X-ASR-zh-en)**: Domestic high-speed mirror site, resolving cross-border resource access limitations, suitable for domestic developers.
- **[Hugging Face Space](https://huggingface.co/spaces/chenxie95/X-ASR)**: Online interactive space supporting lightweight online testing.

## 8. Acknowledgments and Copyright

This model is trained and deployed based on the [Icefall](https://github.com/k2-fsa/icefall), K2, and [Sherpa-ONNX](https://github.com/k2-fsa/sherpa-onnx) open-source ecosystem. We thank the relevant open-source communities for their technical support. The model is open-sourced under the Apache 2.0 license, granting free commercial use and academic research rights. Community iteration, optimization, and secondary open-source contributions are welcome.

---

## v1.0/en/blog/post-002.md

---
title: "Fun-ASR-Nano-2512: An 800M Parameter Speech Recognition Model Trained on Tens of Millions of Hours of Real-World Speech"
date: "2026-06-04"
tags: ["ASR", "Speech Recognition", "Multilingual", "Open Source Model", "Tongyi Lab", "End-to-End Model"]
excerpt: "Fun-ASR-Nano-2512 is a lightweight end-to-end speech recognition model developed by Tongyi Lab. With only 800M parameters, it is trained on tens of millions of hours of real speech, supports Chinese, English, Japanese, 7 dialects and 26 accents, and is natively adapted for far-field noisy recognition, music background lyrics recognition, and low-latency real-time transcription. It can be flexibly deployed on pure GPU/CPU, is open-source and commercially usable, and delivers performance comparable to larger models."
sidebar: true
---

# Fun-ASR-Nano-2512: An 800M Parameter Speech Recognition Model Trained on Tens of Millions of Hours of Real-World Speech

## 1. Project Background and Research Team

The Fun-ASR-Nano-2512 series is a lightweight end-to-end speech recognition model officially released by **Tongyi Lab** on **December 15, 2025**. This series is a lightweight version within the Fun-ASR family specifically designed for low-compute deployment. It achieves comprehensive coverage of speech scenarios with only 800M parameters without sacrificing recognition accuracy.

Tongyi Lab's Fun team has accumulated deep technical expertise in the ASR field, having previously open-sourced several products including the industrial-grade ASR model **Paraformer** and the lightweight speech recognition model **SenseVoiceSmall**. The release of Fun-ASR-Nano represents the team's latest exploration in the technical direction of "lightweight + multilingual + industrial-grade robustness."

The core research paper, titled "Fun-ASR Technical Report," has been uploaded to arXiv (2509.12508), first submitted in September 2025 and subsequently revised four times (v4 released in December of the same year). It elaborates on multiple technical approaches including data scaling, model size scaling, deep integration with LLMs, and reinforcement learning. The paper has as many as 38 authors, covering multiple research fields such as speech recognition, large language models, and reinforcement learning.

## 2. Model Overview and Language Capabilities

This series includes two core versions, both with **800 million (800M) parameters**:

| Model Name | Parameters | Supported Languages | Core Features |
| :--- | :--- | :--- | :--- |
| **Fun-ASR-Nano-2512** | 800M | Chinese (7 major dialects + 26 accents), English, Japanese | Deeply optimized for Chinese dialects, accents, music background lyrics recognition, rap speech recognition |
| **Fun-ASR-MLT-Nano-2512** | 800M | 31 languages | Seamless multilingual switching and mixed recognition |

The entire series supports low-latency real-time transcription, punctuation restoration, and timestamp output. **The official PyTorch models are provided**, and the community has additionally exported ONNX-format optimized variants based on the official models (see "Community Deployment Options" section), suitable for cloud GPU and edge CPU deployment.

### 2.1 Specialized Version Fun-ASR-Nano-2512: Multidimensional Optimization for Chinese Dialects, Accents, English, and Japanese

#### 2.1.1 Seven Major Dialect Families

The seven major dialects supported by Fun-ASR-Nano-2512 have significant differences in geographical distribution and phonetic characteristics:

| Dialect | Geographic Distribution | Typical Phonetic Features |
| :--- | :--- | :--- |
| **Wu** | Shanghai, Zhejiang, Southern Jiangsu, Southeast Anhui, etc. | Retains voiced initials and entering tone endings, complex tone system |
| **Yue (Cantonese)** | Guangdong, parts of Guangxi, and overseas Chinese communities | Retains -p, -t, -k entering tone endings, up to 9 tones |
| **Min** | Fujian, Taiwan, Hainan, and Chaoshan, Leizhou Peninsula | Retains ancient sound features like light lip returning to heavy lip, rich literary-colloquial reading distinctions |
| **Hakka** | Hakka聚居 areas in Guangdong, Fujian, Jiangxi, Taiwan | Retains complete entering tone endings and rich ancient Chinese vocabulary |
| **Gan** | North-central Jiangxi, Eastern Hunan, parts of Hubei | Most ancient voiced initials for stops and affricates are aspirated voiceless |
| **Xiang** | Xiang River basin in Hunan and surrounding areas | Retains ancient voiced initial system, varying palatalization distinctions |
| **Jin** | Most of Shanxi, Northern Shaanxi, Central Inner Mongolia | Retains entering tone, complex tone sandhi phenomena |

The model achieves an **average recognition accuracy exceeding 85%** across these seven dialects, with accuracy for Cantonese, Hakka, and other dialects reaching over 90%. This benefits from the adoption of **dialect-aware acoustic modeling** during training—constructing a 32-dimensional phonetic feature space that includes distributions of retroflex vs. non-retroflex, front vs. back nasal endings, degree of entering tone retention, and more.

#### 2.1.2 Twenty-Six Local Accents

In addition to the seven major dialects, the model has been specifically trained for **26 types of Mandarin with local accents**. These accents are primarily distributed in the Central Plains Mandarin region (Henan), Southwestern Mandarin region (Sichuan, Chongqing, Yunnan, Guizhou, Hubei), Northwestern Mandarin region (Shaanxi), Southern China (Guangdong, Guangxi, Fujian, Hainan), and East/North China (Shandong, Jiangsu, Zhejiang, Hebei, etc.). After targeted training, the model achieves a **relative character error rate reduction of 56.2%** in accented scenarios, with **15 accents achieving recognition accuracy over 80%**.

#### 2.1.3 English and Japanese Recognition

The model's support for English and Japanese is not just about "hearing" but emphasizes accurate recognition:
- **English**: Achieves a word error rate as low as **1.76%** on the standard academic benchmark LibriSpeech-clean, and can handle non-standard accents such as Indian English and Singaporean English.
- **Japanese**: Supports standard Japanese and various regional accents, optimized for phenomena specific to Japanese such as morae and particle liaison.

The model uses a unified **Chinese-English-Japanese joint alignment training** architecture, establishing a shared acoustic representation space across languages, providing inherent advantages for realistic mixed-scenario recognition such as Chinese-English or Japanese-English code-switching.

### 2.2 Multidimensional Optimization of Fun-ASR-MLT-Nano-2512

#### 2.2.1 Support for 31 Languages

Fun-ASR-MLT-Nano-2512 supports speech recognition for 31 languages, with a focus on East and Southeast Asian languages. It allows seamless language switching and mixed recognition. The model has a built-in automatic language detection mechanism that can automatically identify the language in an audio stream without manual specification. The complete language list is as follows (ordered by language code):

| Language Name | Language Code | Application Scenarios |
| :--- | :---: | :--- |
| Mandarin Chinese | zh | Daily conversation, meeting minutes, video subtitles |
| English | en | International communication, English courses, business meetings |
| Cantonese | yue | Guangdong dialect, Cantonese song recognition |
| Japanese | ja | Japanese learning, anime subtitles, Japanese corporate meetings |
| Korean | ko | Korean drama subtitles, Korean learning, business communication |
| Spanish | es | Spanish-speaking countries communication, learning material transcription |
| French | fr | French courses, international conferences, business communication |
| German | de | German learning, technical documentation, business scenarios |
| Italian | it | Italian learning, cultural content recognition |
| Russian | ru | Russian communication, technical documentation, news transcription |
| Portuguese | pt | Portuguese-speaking countries communication, business scenarios |
| Arabic | ar | Middle East communication, news transcription |
| Dutch | nl | Dutch learning, business scenarios |
| Turkish | tr | Turkish communication, business scenarios |
| Polish | pl | Polish learning, business scenarios |
| Swedish | sv | Swedish learning, business scenarios |
| Indonesian | id | Indonesian communication, Southeast Asian business |
| Filipino | fil | Filipino communication, Southeast Asian business |
| Malay | ms | Malay communication, Southeast Asian business |
| Vietnamese | vi | Vietnamese communication, Southeast Asian business |
| Thai | th | Thai communication, Southeast Asian business |
| Hindi | hi | Hindi communication, South Asian business |
| Urdu | ur | Urdu communication, South Asian business |
| Persian | fa | Persian communication, Middle Eastern business |
| Bengali | bn | Bengali communication, South Asian business |
| Greek | el | Greek learning, business scenarios |
| Czech | cs | Czech learning, business scenarios |
| Finnish | fi | Finnish learning, business scenarios |
| Hungarian | hu | Hungarian learning, business scenarios |
| Romanian | ro | Romanian learning, business scenarios |
| Danish | da | Danish learning, business scenarios |

> **Language Code Note**: Uses ISO 639-1 two-letter codes. Mandarin Chinese is "zh", Cantonese is "yue" (model-specific identifier), case-insensitive.

**Automatic Language Detection Performance**: The model's built-in multilingual classifier achieves over **95%** recognition accuracy on single-language audio, with over **98%** for mainstream languages (Chinese, English), and approximately **90%** for dominant language identification in mixed-language scenarios.

## 3. Core Architecture and Capabilities

### 3.1 Four-Component End-to-End Architecture

Fun-ASR-Nano adopts an end-to-end speech recognition architecture consisting of four core components:

1. **Audio Encoder** (200M parameters): Extracts acoustic features from raw audio and models the temporal dependencies of speech sequences.
2. **CTC Decoder**: Serves as a parallel decoding branch, outputting preliminary transcription results and balancing real-time performance and accuracy.
3. **Adaptor Module**: Aligns the speech feature space with the text feature space, bridging the representation gap between speech and language modalities.
4. **LLM Decoder** (600M parameters): Implemented based on the **Qwen3-0.6B** language model, generating refined text by leveraging contextual semantic information on top of the CTC output.

This "lightweight encoder + compact decoder" design keeps the total model parameters precisely at **0.8B**.

### 3.2 LLM and CTC Dual-Branch Design

Fun-ASR-Nano includes two inference branch options for different usage scenarios:

- **LLM-enhanced branch**: Uses the LLM decoder as the primary output, offering stronger contextual understanding and hallucination suppression capabilities.
- **CTC lightweight branch**: Uses the CTC decoder as the primary output, offering faster inference speed, suitable for latency-sensitive and compute-constrained deployment environments.

### 3.3 Architectural Innovations

- **Text Knowledge Injection**: Initializes the encoder using layers from the pretrained text LLM Qwen3 during audio encoder pretraining, "injecting" linguistic knowledge from the text world into speech representation learning.
- **RAG Hotword Mechanism**: Dynamically introduces domain-specific keywords during inference, supporting up to **1000+** custom hotwords, significantly improving keyword recognition accuracy in specialized domains.

### 3.4 Core Capability Matrix

| Capability Dimension | Description |
| :--- | :--- |
| **Far-field Noisy Recognition** | Accuracy improved to **93%** in conference rooms, vehicles, industrial sites |
| **Chinese Dialects & Local Accents** | Supports 7 major dialects + 26 accents, see sections 2.1 and 2.2 |
| **Seamless Multilingual Switching** | Supports 31 languages with automatic language detection, see section 2.4 |
| **Music Background Lyrics Recognition** | Enhanced recognition performance under music background interference, supports accurate lyrics transcription |
| **Punctuation Restoration & ITN** | Automatically adds punctuation, converts spoken numbers/dates to written format |
| **Timestamp Output** | Supports word-level/sentence-level timestamps for subtitle generation |
| **Hotword Enhancement** | Supports up to **1000+** custom hotwords, improves domain-specific term recognition |

## 4. Training Data and Strategies

### 4.1 Data Scale

The pretraining phase used **tens of millions of hours** of audio data, covering both unlabeled real audio and labeled audio-text pairs. The supervised fine-tuning phase integrated **millions of hours** of multi-source data, including manual transcriptions, pseudo-labeling, environmental noise augmentation, TTS synthesis, simulated streaming, and hotword customization.

### 4.2 Data Sources and Domain Coverage

Real audio in the pretraining phase covers vertical industries such as **AI, e-commerce, education, and transportation**. Labeled audio-text pairs are primarily constructed for **Chinese and English**. The fine-tuning phase further expanded coverage and synthesized customized data for industrial scenarios such as **noise robustness, code-switching, and hotword customization**. Additionally, training on hundreds of millions of hours of audio covers professional terminology from **over a dozen industries** including internet, technology, home improvement, insurance, animal husbandry, and automotive.

### 4.3 Data Preprocessing and Labeling Strategy

- **Labeled Data Construction**: Used three independent ASR systems (Paraformer-V2, Whisper, SenseVoice) for parallel pseudo-labeling of raw audio, with high-confidence results selected through a consensus mechanism.
- **Data Filtering**: Used VAD to filter out silent segments and low-quality speech fragments.
- **Context Augmentation**: Used Qwen3 to automatically extract keywords from training text, constructing context-prompt training samples.
- **Data Augmentation**: Additionally constructed **110k hours of clean speech + 10k hours of noisy mixtures** as an augmented noise dataset; used CosyVoice3 TTS to synthesize accented speech, and superimposed six types of environmental noise (airport, station, etc.) onto clean speech.

### 4.4 Dialect and Accent Data Specialization

Dialects cover **Wu, Yue (Cantonese), Min, Hakka, Gan, Xiang, Jin** — seven major dialects. Accents cover 26 regions including **Henan, Shaanxi, Hubei, Sichuan, Chongqing, Yunnan, Guizhou, Guangdong, Guangxi**. Each dialect and accent category underwent dedicated collection and annotation.

### 4.5 Training Strategy

**Three-Stage Progressive Training:**

1. **Large-scale Pretraining**: Tens of millions of hours of data to build acoustic understanding and speech-text alignment capabilities.
2. **Multi-stage Supervised Fine-Tuning (SFT)** : Millions of hours of multi-source data for industrial scenario fine-tuning.
3. **Reinforcement Learning Fine-Tuning (RLHF)** : Using the **FunRL** framework, optimized on approximately 100k challenging samples. Reward functions designed for keyword recall, hallucination penalty, language consistency, etc., significantly reducing model hallucination rates.

**Specialized Training:**
- **Noise Robustness Training**: Brings approximately **13%** average relative performance improvement on complex noise environment test sets.
- **Streaming Capability Training**: Constructs training data that simulates the streaming decoding process, reducing the training-inference mismatch.

## 5. Core Performance Metrics

### 5.1 Open-Source Benchmarks

| Test Set | WER (%) | Description |
| :--- | :---: | :--- |
| AIShell-1 | 1.80 | Mandarin Chinese academic benchmark |
| Fleurs-zh | 2.56 | Chinese subset of the multilingual Fleurs benchmark |
| Librispeech-clean | 1.76 | English academic benchmark (clean test subset) |
| Chinese Dialect Test Set | 28.18 | Tongyi-built dialect evaluation set (Cantonese/Wu/Southern Min, etc.) |
| Far-field Test Set | 5.79 | Indoor speech recognition under simulated far-field pickup conditions |

### 5.2 Industrial Real-World Test Sets

| Industrial Test Scenario | Coverage |
| :--- | :--- |
| Near-field Standard | High SNR close-range recordings |
| Far-field Noisy | Conference room distance, vehicle noise, industrial sites |
| Complex Background | Street ambient sounds, music background interference |
| English Recognition | Chinese-English mixing, full English presentations |
| Dialect Recognition | Comprehensive evaluation across seven major dialects |
| Regional Accents | Independent evaluation of 26 local accents |
| Lyrics Recognition | Lyrics transcription under music background |
| Rap Recognition | Fast-paced, non-standard prosody speech transcription |

**Average WER on Industry Datasets: 16.72%** (based on YouTube/Bilibili videos and real-scene recordings collected after June 30, 2025, to avoid train-test set overlap contamination).

### 5.3 Horizontal Model Comparisons

**Chinese Dialect Test Set:**

| Model | Parameters | WER (%) |
| :--- | :---: | :---: |
| Fun-ASR-Nano-2512 | 0.8B | **28.18** |
| GLM-ASR-Nano | ~0.8B | 54.21 |
| Whisper-large-v3 | ~1.5B | 66.14 |

**Far-field Noisy Test Set:**

| Model | Parameters | WER (%) |
| :--- | :---: | :---: |
| Fun-ASR-Nano-2512 | 0.8B | **5.79** |
| Paraformer-v2 | ~0.3B | 9.55 |
| Kimi-Audio | ~7B | 10.95 |

**Average on Industry Datasets:**

| Model | Parameters | Avg. WER (%) |
| :--- | :---: | :---: |
| Fun-ASR-Nano-2512 | 0.8B | **9.38** |
| Seed-ASR | ~12B | 8.71 |

### 5.4 Dialect and Accent Specialized Evaluation

- Character error rate (CER) in dialect scenarios relatively decreased by **56.2%** (compared to baseline model without dialect-specific optimization).
- Recognition accuracy exceeded **90%** for 5 dialects and **80%** for 15 dialects/accents.

## 6. Inference and Deployment

### 1. Official Inference (PyTorch Original)

Use the official PyTorch model released by Tongyi Lab with the `funasr` library and `remote_code`.

```python
from funasr import AutoModel

model = AutoModel(
    model="FunAudioLLM/Fun-ASR-Nano-2512",  # or Fun-ASR-MLT-Nano-2512
    trust_remote_code=True,
    remote_code="./model.py",  # obtain from GitHub repo
    device="cuda:0"            # or "cpu"
)

res = model.generate(
    input=["path/to/audio.mp3"],
    language="Chinese",        # Set to "auto" for MLT version
    itn=True,
    hotwords=["custom hotword"],
    output_timestamp=True
)
print(res[0]["text"])
```

> **Note**: `remote_code` must point to `model.py` downloaded from the [Fun-ASR GitHub repository](https://github.com/FunAudioLLM/Fun-ASR). The official model supports full punctuation restoration, timestamps, ITN, and hotword functionality.

### 2. Community Deployment Option: ManySpeech-CLI

ManySpeech-CLI is a community tool that wraps **community-exported ONNX models**, audio processing, and output formatting, allowing a code-free quick experience.

#### 2.1 Community-Exported ONNX Models

The community has exported ONNX-format optimized variants based on the official PyTorch models and published them on the [ModelScope manyeyes space](https://www.modelscope.cn/models/manyeyes). These ONNX models **are not officially provided** but have been community-validated. They support int8 quantization, reducing model size by approximately 70% and GPU memory to 2.5GB. All ONNX models are non-streaming but can achieve near-real-time experience via VAD chunking.

**Specialized (Chinese/English/Japanese) ONNX Models:**

| Model Name | Precision | Decoder |
| :--- | :---: | :--- |
| Fun-ASR-Nano-2512-LLM-onnx | fp32 | LLM |
| Fun-ASR-Nano-2512-LLM-int8-onnx | int8 | LLM |
| Fun-ASR-Nano-2512-LLM-split-adaptor-onnx | fp32 | LLM |
| Fun-ASR-Nano-2512-LLM-split-adaptor-int8-onnx | int8 | LLM |
| Fun-ASR-Nano-2512-CTC-onnx | fp32 | CTC |
| Fun-ASR-Nano-2512-CTC-int8-onnx | int8 | CTC |

**Multilingual General ONNX Models:**

| Model Name | Precision | Decoder |
| :--- | :---: | :--- |
| Fun-ASR-MLT-Nano-2512-onnx | fp32 | LLM |
| Fun-ASR-MLT-Nano-2512-int8-onnx | int8 | LLM |

#### 2.2 ManySpeech-CLI Installation and Usage

**Installation**: Refer to the [installation guide](https://manyeyes.github.io/manyspeech/cli/getting-started/installation.html)

**Recognize Local Audio File:**
```cmd
# Generate subtitle SRT file
manyspeech asr -t offline -m chunk --format srt --threads 2 -i file -files "lecture.wav" --model Fun-ASR-Nano-2512-LLM-int8-onnx

# Specify language and hotwords
manyspeech asr -t offline -m chunk -i file -files "meeting.wav" --model Fun-ASR-Nano-2512-LLM-int8-onnx --language Chinese --hotwords "deep learning,Tongyi Lab"

# Recognize Spanish (multilingual version auto-detects)
manyspeech asr -t offline -m chunk --format json -i file -files "audio.wav" --model Fun-ASR-MLT-Nano-2512-int8-onnx
```

**Real-time Microphone Recognition:**
```cmd
# Near-real-time mode (chunked processing)
manyspeech asr -t offline -m chunk -i mic --model Fun-ASR-Nano-2512-CTC-int8-onnx
```

> **Parameter Note**: `-i file` must be accompanied by `-files "audio_path"`; `-i mic` does not require a file parameter. ONNX models are automatically downloaded and cached on first run. If using the portable version, start directly with the `asr` subcommand without the `manyspeech` main command prefix.

## 7. Open-Source Access Channels

| Resource Type | Link |
| :--- | :--- |
| Official PyTorch Model (ModelScope) | https://www.modelscope.cn/models/FunAudioLLM/Fun-ASR-Nano-2512 |
| Official PyTorch Model (Hugging Face) | https://huggingface.co/FunAudioLLM/Fun-ASR-Nano-2512 |
| Community ONNX Model Repository (ManyEyes Space) | https://www.modelscope.cn/models/manyeyes |
| ModelScope Online Demo | https://modelscope.cn/studios/FunAudioLLM/Fun-ASR-Nano |
| Hugging Face Space Demo | https://huggingface.co/spaces/FunAudioLLM/Fun-ASR-Nano |
| Project Homepage | https://funaudiollm.github.io/funasr |
| Paper Link | https://arxiv.org/abs/2509.12508 |
| FunRL Reinforcement Learning Code | https://github.com/FunAudioLLM/Fun-ASR |

## 8. Acknowledgments and License

Thanks to the research team at Tongyi Lab for their open-source contribution. The Fun-ASR series is open-sourced under the **Apache 2.0 License**, free for academic and commercial use. Please cite the following in your papers:

```bibtex
@article{an2025fun,
  title={Fun-ASR Technical Report},
  author={An, Keyu and Chen, Yanni and Deng, Chong and Gao, Changfeng and Gao, Zhifu and Gong, Bo and Li, Xiangang and Li, Yabin and Lv, Xiang and Ji, Yunjie and others},
  journal={arXiv preprint arXiv:2509.12508},
  year={2025}
}
```

> **Note**: Official inference uses the original PyTorch models with the `funasr` library and `remote_code`. The community deployment option (ManySpeech-CLI) is based on community-exported ONNX models, offering a lighter and more convenient experience. Both achieve high-accuracy speech recognition.

---

## v1.0/en/blog/post-003.md

---
title: "FireRedASR2-AED: Lightweight High-Precision Chinese-English Bilingual Speech Recognition Model"
date: "2026-06-05"
tags: ["ASR", "Speech Recognition", "Chinese-English Bilingual", "Open Source Model", "FireRedTeam", "End-to-End Model", "Dialect Recognition"]
excerpt: "FireRedASR2-AED is a second-generation industrial-grade speech recognition model developed by the FireRedTeam at Xiaohongshu. With just over 1B parameters, it is built on the Conformer-Transformer architecture, supports Mandarin, over 20 dialects/accents, English, and Chinese-English mixed input. It natively supports character-level timestamps and singing voice recognition. Achieves a CER of only 0.57% on AISHELL-1 and an average dialect CER of 11.67%. Official PyTorch models and community ONNX quantized versions are available, enabling flexible deployment on CPU/GPU. Open-source and commercially usable."
sidebar: true
---

# FireRedASR2-AED: Lightweight High-Precision Chinese-English Bilingual Speech Recognition Model

## 1. Model Overview

FireRedASR2-AED is a second-generation industrial-grade speech recognition model developed by the FireRedTeam at Xiaohongshu. It serves as the core ASR module of the integrated system FireRedASR2S. As one of two variants in the FireRedASR2 series, the AED version adopts an **Attention-based Encoder-Decoder (AED)** architecture with approximately 1B+ parameters, offering a lightweight alternative to the larger FireRedASR2-LLM (8B+ parameters) model.

Built upon the first generation, FireRedASR2 significantly improves recognition accuracy and is designed to meet the dual requirements of superior performance and optimal efficiency across diverse scenarios.

## 2. Core Architecture Design

Based on the technical report of the first-generation FireRedASR-AED (arXiv:2501.14350), the core architecture of FireRedASR2-AED is as follows:

### 2.1 Encoder-Decoder Structure

The model employs the classic combination of a **Conformer encoder** and a **Transformer decoder**:
- **Conformer Encoder**: Integrates multi-head self-attention with convolution modules to capture both global dependencies of speech signals and fine-grained local acoustic features.
- **Transformer Decoder**: Achieves efficient sequence transformation via cross-attention mechanisms, supporting autoregressive decoding.

### 2.2 Subsampling Strategy

The encoder front-end performs subsampling on the input speech using **two convolutional layers (stride 2, kernel size 3)**, reducing the temporal resolution from 10ms to 40ms. This effectively lowers computational complexity while retaining critical acoustic information.

### 2.3 Tokenization Strategy

A **hybrid tokenization strategy** is adopted: character-level tokenization for Chinese and Byte Pair Encoding (BPE) for English, with a **total vocabulary size of 7,832**, naturally supporting recognition of mixed Chinese-English input.

### 2.4 Input Length Limits (Official Specification)

- **FireRedASR2-AED**: Supports audio input up to **60 seconds**. Exceeding 60 seconds may cause hallucinations; exceeding 200 seconds will trigger positional encoding errors.
- **FireRedASR2-LLM**: Supports up to **40 seconds** of audio input (longer inputs not tested).

## 3. Training Data and Strategy

According to the first-generation FireRedASR-AED technical report (arXiv:2501.14350), its training data is as follows:

- **Mandarin Corpus**: Approximately **70,000 hours** of professionally transcribed high-quality speech data, primarily human-annotated.
- **English Data**: Approximately **11,000 hours** of supplementary training data to ensure bilingual recognition capability.

Training employs a progressive regularization strategy, gradually introducing Dropout and SpecAugment to ensure convergence stability.

## 4. Core Performance and Comparative Advantages

### 4.1 Official Evaluation Summary

FireRedASR2 was comprehensively evaluated on **24 public test sets**, covering Mandarin (4), dialects/accents (19), and singing (1). The official evaluation results are as follows:

| Model | Overall Avg. CER (%) | Mandarin Avg. CER (%) | Dialect Avg. CER (%) |
|-------|----------------------|-----------------------|----------------------|
| **FireRedASR2-LLM** | **9.67** | **2.89** | **11.55** |
| **FireRedASR2-AED** | **9.80** | **3.05** | **11.67** |
| Doubao-ASR | 12.98 | 3.69 | 15.39 |
| Qwen3-ASR-1.7B | 10.12 | 3.76 | 11.85 |
| Fun-ASR | 10.92 | 4.16 | 12.76 |
| Fun-ASR-Nano-2512 | - | 4.55 | 15.07 |

### 4.2 Detailed Results on Mandarin Test Sets (4)

| ID | Test Set | FireRedASR2-LLM | FireRedASR2-AED | Doubao-ASR | Qwen3-ASR | Fun-ASR |
|----|----------|----------------|----------------|------------|-----------|---------|
| 1 | aishell1 | 0.64 | **0.57** | 1.52 | 1.48 | 1.64 |
| 2 | aishell2 | 2.15 | 2.51 | 2.77 | 2.71 | 2.38 |
| 3 | ws-net | 4.44 | 4.57 | 5.73 | 4.97 | 6.85 |
| 4 | ws-meeting | 4.32 | 4.53 | 4.74 | 5.88 | 5.78 |

### 4.3 Detailed Results on Dialect/Accent Test Sets (19)

> Note: ws = WenetSpeech, md = MagicData, conv = conversation, daily = daily

| ID | Test Set (Dialect/Accent) | FRASR2-LLM | FRASR2-AED | Doubao-ASR | Qwen3-ASR | Fun-ASR |
|----|---------------------------|------------|------------|------------|-----------|---------|
| 5 | kespeech (8 dialects combined) | 3.08 | 3.60 | 5.38 | 5.10 | 5.36 |
| 6 | ws-yue-short (Cantonese short) | 5.14 | 5.15 | 10.51 | 5.82 | 7.34 |
| 7 | ws-yue-long (Cantonese long) | 8.71 | 8.54 | 11.39 | 8.85 | 10.14 |
| 8 | ws-chuan-easy (Sichuanese easy) | 10.90 | 10.60 | 11.33 | 11.99 | 12.46 |
| 9 | ws-chuan-hard (Sichuanese hard) | 20.71 | 21.35 | 20.77 | 21.63 | 22.49 |
| 10 | md-heavy | 7.42 | 7.43 | 7.69 | 8.02 | 9.13 |
| 11 | md-yue-conv (Cantonese conversation) | 12.23 | 11.66 | 26.25 | 9.76 | 33.71 |
| 12 | md-yue-daily (Cantonese daily) | 3.61 | 3.35 | 12.82 | 3.66 | 2.69 |
| 13 | md-yue-vehicle (Cantonese in-vehicle) | 4.50 | 4.83 | 8.66 | 4.28 | 6.00 |
| 14 | md-chuan-conv (Sichuanese conversation) | 13.18 | 13.07 | 11.77 | 14.35 | 14.01 |
| 15 | md-chuan-daily (Sichuanese daily) | 4.90 | 5.17 | 3.90 | 4.93 | 3.98 |
| 16 | md-shanghai-conv (Shanghainese conversation) | 28.70 | 27.02 | 45.15 | 29.77 | 25.49 |
| 17 | md-shanghai-daily (Shanghainese daily) | 24.94 | 24.18 | 44.06 | 23.93 | 12.55 |
| 18 | md-wu (Wu dialect) | 7.15 | 7.14 | 7.70 | 7.57 | 10.63 |
| 19 | md-zhengzhou-conv (Zhengzhou dialect conversation) | 10.20 | 10.65 | 9.83 | 9.55 | 10.85 |
| 20 | md-zhengzhou-daily (Zhengzhou dialect daily) | 5.80 | 6.26 | 5.77 | 5.88 | 6.29 |
| 21 | md-wuhan (Wuhan dialect) | 9.60 | 10.81 | 9.94 | 10.22 | 4.34 |
| 22 | md-tianjin (Tianjin dialect) | 15.45 | 15.30 | 15.79 | 16.16 | 19.27 |
| 23 | md-changsha (Changsha dialect) | 23.18 | 25.64 | 23.76 | 23.70 | 25.66 |

### 4.4 Singing Test Set (1)

| ID | Test Set | FRASR2-LLM | FRASR2-AED | Doubao-ASR | Qwen3-ASR | Fun-ASR |
|----|----------|------------|------------|------------|-----------|---------|
| 24 | opencpop (Chinese singing voice) | **1.12** | **1.17** | 4.36 | 2.57 | 3.05 |

### 4.5 Supported Dialects/Accents List (Official Complete List)

FireRedASR2-AED supports **20+ Chinese dialects/accents**. The officially listed specific ones include:

> Cantonese (Hong Kong and Guangdong), Sichuanese, Shanghainese, Wu dialect, Southern Min, Anhui dialect, Fujian dialect, Gansu dialect, Guizhou dialect, Hebei dialect, Henan dialect, Hubei dialect, Hunan dialect, Jiangxi dialect, Liaoning dialect, Ningxia dialect, Shaanxi dialect, Shanxi dialect, Shandong dialect, Tianjin dialect, Yunnan dialect, etc.

## 5. ONNX Model Series and Inference Deployment (Community Deployment Option)

### 5.1 Community-Contributed ONNX Models (manyeyes)

To meet the needs of the C# ecosystem and cross-platform deployment, community developer **manyeyes** exported FireRedASR2-AED to ONNX format. These ONNX models were not officially exported by FireRedTeam but are third-party contributions from the manyeyes community, publicly released on the ModelScope platform. All models support character-level timestamp output and have been optimized with INT8 quantization, significantly lowering the deployment barrier.

**Complete ONNX Model List** (source: https://modelscope.cn/profile/manyeyes?tab=model):

| Model Name | Precision | Size | Timestamps | Features |
|------------|-----------|------|-------------|----------|
| fireredasr2-aed-large-zh-en-onnx-offline-20260212 | FP32 | 4.73GB | Supported | Base ONNX version |
| fireredasr2-aed-large-zh-en-int8-onnx-offline-20260212 | INT8 | 1.76GB | Supported | INT8 quantized, ~62% size reduction |
| fireredasr2-aed-large-zh-en-onnx-selfcrosskv-offline-20260212 | FP32 | 4.73GB | Supported | KV cache optimized |
| fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskv-offline-20260212 | INT8 | 1.76GB | Supported | INT8 quantization + KV cache optimization |
| fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskvstack-offline-20260212 | INT8 | 1.76GB | Supported | INT8 quantization + KV cache optimization + parameter fusion |

### 5.2 manyspeech-cli One-Click Command Line Tool

manyspeech-cli is a local, no-installation command-line speech recognition tool developed by the manyeyes community. It supports local audio file recognition, real-time microphone streaming, SRT subtitle generation, and multiple output formats such as JSON. manyspeech-cli has integrated the above ONNX models, allowing users to perform offline recognition and subtitle generation with a single command:

```bash
manyspeech asr -t offline --model fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskv-offline-20260212 -m chunk --format srt --threads 2 -i file -f "/path/to/0.wav"
```

Example output (31-second audio, SRT subtitles):
```
0
00:00:00,490 -> 00:00:03,820
Whenever the New Year's bell rings,

1
00:00:03,820 -> 00:00:06,850
I always close my eyes and make a silent wish.

2
00:00:06,850 -> 00:00:10,980
Sometimes I also set New Year's resolutions for myself.

3
00:00:10,990 -> 00:00:14,280
And when I hear the New Year's bell,

4
00:00:14,280 -> 00:00:17,130
I feel a sense of regret in my heart.

5
00:00:17,200 -> 00:00:20,370
I lament how quickly time passes,

6
00:00:20,370 -> 00:00:24,420
and that my wishes from previous years have yet to come true. Nevertheless,

7
00:00:24,570 -> 00:00:28,230
after the baptism of time, I have grown up and matured,

8
00:00:28,230 -> 00:00:31,120
learning to bravely face everything in reality.
```

## 6. Quick Start Guide (Official Deployment Option)

> The following content is based on the FireRedASR2S official code repository (GitHub: FireRedTeam/FireRedASR2S), using the official PyTorch models.

### 6.1 Environment Setup

```bash
# Create Python environment (requires Python 3.10)
conda create --name fireredasr2s python=3.10
conda activate fireredasr2s

# Clone official repository
git clone https://github.com/FireRedTeam/FireRedASR2S.git
cd FireRedASR2S

# Install dependencies
pip install -r requirements.txt

# Set environment variables
export PATH=$PWD/fireredasr2s/:$PATH
export PYTHONPATH=$PWD/:$PYTHONPATH
```

### 6.2 Model Download (Official PyTorch Models)

**Domestic users (ModelScope recommended)**:
```bash
modelscope download --model xukaituo/FireRedASR2-AED --local_dir ./pretrained_models/FireRedASR2-AED
```

**International users (Hugging Face)**:
```bash
huggingface-cli download FireRedTeam/FireRedASR2-AED --local-dir ./pretrained_models/FireRedASR2-AED
```

### 6.3 Audio Format Requirements

The official model only supports **16kHz, 16-bit, mono, PCM WAV** format. For conversion, use FFmpeg:

```bash
ffmpeg -i input.mp3 -ar 16000 -ac 1 -acodec pcm_s16le -f wav output.wav
```

### 6.4 Basic Usage: ASR Module (Python API)

Call only the ASR module for speech recognition, with character-level timestamp output.

```python
from fireredasr2s.fireredasr2 import FireRedAsr2, FireRedAsr2Config

# Configure ASR parameters
asr_config = FireRedAsr2Config(
    use_gpu=True,           # Whether to use GPU
    use_half=False,         # Whether to use half precision
    beam_size=3,            # Beam search width
    nbest=1,                # Number of best candidates to return
    decode_max_len=0,       # Maximum decoding length (0 = auto)
    softmax_smoothing=1.25, # Softmax smoothing coefficient
    aed_length_penalty=0.6, # Length penalty coefficient
    eos_penalty=1.0,        # End-of-sentence penalty
    return_timestamp=True   # Return character-level timestamps
)

# Load model
model = FireRedAsr2.from_pretrained("aed", "./pretrained_models/FireRedASR2-AED", asr_config)

# Perform recognition
results = model.transcribe(["utt1", "utt2"], ["test1.wav", "test2.wav"])
for res in results:
    print(f"Text: {res['text']}")
    print(f"Confidence: {res['confidence']}")
    print(f"Character-level timestamps: {res['timestamp']}")  # format: [('你', 0.42, 0.66), ...]
```

### 6.5 Advanced Usage: Integrated System (with VAD+LID+Punc)

Automatically performs voice activity detection, language identification, speech recognition, and punctuation prediction in one pipeline.

```python
from fireredasr2s import FireRedAsr2System, FireRedAsr2SystemConfig

# Initialize with default configuration (automatically loads VAD, LID, ASR, Punc modules)
asr_system_config = FireRedAsr2SystemConfig() 
asr_system = FireRedAsr2System(asr_system_config)

# Process a single audio file
result = asr_system.process("test.wav")

print(f"Full text: {result['text']}")          # Text with punctuation
print(f"Sentence-level info: {result['sentences']}")   # Start/end times, language, confidence per sentence
print(f"VAD segments: {result['vad_segments_ms']}") # Start/end times of speech segments (ms)
print(f"Character-level timestamps: {result['words']}")       # Start/end times per character
```

### 6.6 Command Line Tool (Official CLI)

FireRedASR2S provides a command-line tool `fireredasr2s-cli` for batch processing.

```bash
# Process one or more audio files, output JSONL format results
fireredasr2s-cli --wav_paths "hello_zh.wav" "hello_en.wav" --outdir output

# View results
cat output/result.jsonl
```

Example output:
```json
{"uttid": "hello_zh", "text": "Hello world.", "sentences": [{"start_ms": 440, "end_ms": 1820, "text": "Hello world.", "asr_confidence": 0.868, "lang": "zh mandarin", "lang_confidence": 0.999}], "vad_segments_ms": [[440, 1820]], "dur_s": 2.32, "words": [{"start_ms": 540, "end_ms": 700, "text": "你"}, {"start_ms": 700, "end_ms": 1100, "text": "好"}, {"start_ms": 1100, "end_ms": 1300, "text": "世"}, {"start_ms": 1300, "end_ms": 1765, "text": "界"}], "wav_path": "assets/hello_zh.wav"}
```

### 6.7 TensorRT-LLM Acceleration

FireRedASR2-AED supports TensorRT-LLM inference acceleration. On the AISHELL-1 test set, a single H20 GPU achieves a **12.7x** speedup over the PyTorch baseline.

## 7. Open Source Access Channels

- **Open Source License**: Apache-2.0
- **Code Repository**: https://github.com/FireRedTeam/FireRedASR2S
- **Technical Paper**: https://arxiv.org/abs/2603.10420
- **Online Demo**: https://huggingface.co/spaces/FireRedTeam/FireRedASR
- **Official Models (PyTorch)**: ModelScope search `xukaituo/FireRedASR2-AED` | Hugging Face: `FireRedTeam/FireRedASR2-AED`
- **Community ONNX Models (manyeyes)**: ModelScope platform search `manyeyes` | Project page: https://modelscope.cn/profile/manyeyes?tab=model
- **manyspeech-cli Tool**: https://modelscope.cn/models/manyeyes/manyspeech-cli

## 8. Applicable Scenarios

| Scenario | Recommended Reasons |
|----------|---------------------|
| Real-time live subtitles | Character-level timestamps + streaming VAD |
| Voice search/commands | Chinese-English mixed input + 20+ dialects |
| Meeting recording transcription | Music filtering (mVAD) |
| Edge deployment | 1B+ lightweight parameters + INT8 quantization |
| Singing/lyrics recognition | CER of only 1.17% on opencpop test set |
| Offline subtitle generation | One-click SRT output via manyspeech-cli |

---

## v1.0/en/blog/post-004.md

# cohere-transcribe: 2B-Parameter High-Performance Multilingual Speech Recognition Model
## 1. Project Background & Research Team
cohere-transcribe (`cohere-transcribe-03-2026`) is a dedicated end-to-end Automatic Speech Recognition (ASR) model released by **Cohere and Cohere Labs** on **March 26, 2026**. It is open-sourced under the **Apache 2.0 license**, permitting commercial use, modification and redistribution. The model is trained from scratch purely for speech-to-text tasks. After release, it topped the HuggingFace Open ASR leaderboard, achieving leading recognition accuracy on real-world spoken scenarios such as meetings, podcasts and long recordings, while delivering excellent inference throughput. It is designed for production-grade offline speech transcription.

The Cohere Labs team has long been dedicated to large language models and speech technologies. cohere-transcribe marks Cohere’s first open-source speech model. Positioned as a **specialized ASR model**, it is not fine-tuned from an existing large language model. Its training objective focuses on reducing Word Error Rate (WER) while taking engineering deployment efficiency into account.

## 2. Model Overview & Language Capabilities
The model has a total of **2 billion (2B)** parameters and natively supports **14 languages**, covering Europe, Asia-Pacific and the Middle East:
- Europe: English, French, German, Italian, Spanish, Portuguese, Greek, Dutch, Polish
- Asia-Pacific: Mandarin Chinese, Japanese, Korean, Vietnamese
- Middle East: Arabic

> Full list of supported languages and locale codes:
```
zh-CN: Mandarin Chinese
en-US: English (US), en-GB: English (UK)
fr-FR: French (France)
de-DE: German (Germany)
it-IT: Italian (Italy)
es-ES: Spanish (Spain)
pt-PT: Portuguese (Portugal)
el-GR: Greek (Greece)
nl-NL: Dutch (Netherlands)
pl-PL: Polish (Poland)
ja-JP: Japanese
ko-KR: Korean
vi-VN: Vietnamese
ar-GLA: Arabic, ar-MA: Arabic (Morocco), ar-SA: Arabic (Saudi Arabia), ar-EG: Arabic (Egypt), ar-KW: Arabic (Kuwait), ar-LY: Arabic (Libya), ar-JO: Arabic (Jordan), ar-AE: Arabic (UAE), ar-LVT: Arabic (Levant)
```

**Officially Stated Boundaries of Capabilities (Important)**
- Punctuation: The model outputs text with built-in punctuation; punctuation can be toggled on/off via inference parameters.
- Timestamps & Speaker Diarization: **The native model does not output word/segment timestamps and does not support speaker diarization**. Such features need to be implemented separately in upper-layer applications if required.
- Language Detection: **There is no built-in automatic language identification**. The target language must be manually specified before inference, and recognition stability degrades for code-switching mixed-language audio.
- Audio Limitation: Single file upload limit is 25 MB. It has built-in long audio chunking to support transcription of hour-long recordings.
- Deployment Variants: Official PyTorch weights are provided. A community third-party INT8 quantized ONNX version is available for edge CPU and offline GPU inference (unofficial).

**Use Cases**: Podcast transcription, meeting minutes, long audio archive, multilingual course subtitles, interview transcription.

## 3. Core Architecture & Capabilities
### 3.1 Conformer Encoder + Lightweight Transformer Decoder Architecture
cohere-transcribe adopts an **Encoder-Decoder end-to-end ASR architecture**:
1. **Conformer Encoder**: Accounts for most model parameters. It extracts robust acoustic features from raw waveforms, combining advantages of CNN and Transformer to adapt to varying speaking speeds, accents and acoustic environments.
2. **Lightweight Transformer Decoder**: Autoregressively generates text tokens. Its streamlined design reduces computational overhead during decoding.
3. Training Objective: Standard supervised cross-entropy loss. **Trained from scratch**, it directly maps speech waveforms to text.

Audio preprocessing workflow: Raw audio is automatically resampled to 16 kHz. Multi-channel stereo is averaged into mono channel and converted to log-Mel spectrogram as model input. Built-in long-audio chunking automatically splits audio exceeding segment limits and concatenates complete text after inference, natively supporting transcription of hour-long recordings.

### 3.2 Core Capability Matrix
| Capability | Description |
| :------------ | :------------------------------- |
| **Multilingual Recognition** | 14 languages covering mainstream languages in Europe, Asia and the Middle East |
| **Punctuation Restoration** | Punctuation output enabled by default; can be disabled via parameters |
| **Long Audio Transcription** | Automatic chunking + text reassembly, supports hour-long recordings |
| **Inference Efficiency** | Among models of equivalent parameter size, real-time factor can reach up to 3× that of comparable models |
| **Limitations** | No automatic language detection, no native timestamps, no speaker diarization; silence/background noise may trigger text hallucinations. VAD (Voice Activity Detection) preprocessing is strongly recommended for production deployment |

## 4. Training Data & Training Strategy
### 4.1 Training Data Scale
The model is trained from scratch on a training set containing **500,000 hours of high-quality curated audio-text paired data**, rigorously cleaned and filtered with priority placed on data quality. Synthetic data including noise mixing, speed perturbation and accent augmentation is added to improve robustness in real-world environments.

> Note: Official documentation does not disclose detailed breakdowns of data composition, pseudo-labeling or TTS synthetic data. No extra descriptions of data not mentioned in the model card are added.

### 4.2 Training Strategy
A **single-stage supervised training scheme** is adopted with standard cross-entropy loss for token prediction, focusing on optimizing transcription accuracy. The model design balances inference performance, lowering autoregressive decoding compute cost while preserving high recognition accuracy to achieve high-throughput offline transcription.

## 5. Core Performance Metrics
### 5.1 HuggingFace Open ASR Leaderboard Benchmark (2026.03.26)
The model achieves an overall **WER of 5.42%** on English benchmark sets and tops the HuggingFace Open ASR leaderboard, outperforming mainstream dedicated ASR models including Whisper Large v3, ElevenLabs Scribe v2 and Qwen3-ASR-1.7B.

| Model | Overall WER | AMI Meeting Set | Earnings22 Long Financial Call | Gigaspeech Podcast |
| :---------------- | :---: | :---: | :---: | :---: |
| Cohere Transcribe | 5.42 | 8.15 | 10.84 | 9.33 |
| Whisper Large v3 | 7.44 | 15.95 | 11.29 | 10.02 |

> AMI: Multi-party meeting recordings; Earnings22: Long-duration earnings conference calls representing long audio scenarios; Gigaspeech: Real spoken podcast audio.
> Note: The 5.42% WER value is for the **English leaderboard benchmark**. For other languages (Mandarin, Japanese, Arabic, etc.), the official release only states solid performance without publishing complete public cross-model benchmark tables. No fabricated WER values for other languages are included.

### 5.2 Summary of Cross-Model Comparison
✅ Strengths
1. High inference throughput at the same parameter scale, leading English accuracy on real spoken scenarios such as meetings, long recordings and podcasts.
2. Covers 14 commercially useful languages; Apache 2.0 license with no commercial restrictions.
3. Built-in automatic long audio chunking, suitable for offline archiving of long recordings.

⚠️ Weaknesses
1. Lacks automatic language detection; target language must be manually specified.
2. The model **does not output word/segment timestamps and does not support speaker diarization**. Subtitle and speaker attribution functions must be implemented via upper-layer components.
3. Silence and background noise may lead to text hallucinations; VAD preprocessing is required.
4. Mixed-language recognition performance is unstable; best results are achieved with single-language input.

## 6. Inference & Deployment
### 6.1 Official Native Deployment (PyTorch)
Natively built on HuggingFace `transformers` library, supporting offline GPU inference on single machines and high-performance serving with vLLM. Native support for MLX, Rust and WebGPU ecosystems allows execution on Apple Silicon and browser WebGPU environments.

> Reminder: HuggingFace weights are gated; login and license acceptance are required before downloading.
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

### 6.2 Community Deployment: ONNX Quantized Version (ManySpeech-CLI)
Community members exported an INT8 quantized ONNX model based on official weights: `cohere-transcribe-03-2026-int8-onnx`, hosted in the manyeyes ModelScope repository.
- Quantization benefit: Greatly reduced VRAM footprint, compatible with CPU devices.
- Inference mode: Non-streaming inference, combined with VAD chunking for near real-time processing.
- CLI quick invocation example:
```cmd
manyspeech asr -t offline -m chunk --format txt --threads 4 -i file -files "meeting.wav" --model cohere-transcribe-03-2026-int8-onnx --language zh
```
> Model file list: encoder.int8.onnx, decoder.int8.onnx, asr.yaml, conf.json, tokens.txt
> Important notice: The ONNX quantized model is a **third-party community export and not officially released by Cohere**.

## 7. Open Source Resources
| Resource | Link |
| :-------------------------- | :------------------------------------------------------------------------------------------------------------------------------- |
| Official Model Repository (HF Mirror) | [[https://huggingface.co/CohereLabs/cohere-transcribe-03-2026](https://huggingface.co/CohereLabs/cohere-transcribe-03-2026)](https://hf-mirror.com/CohereLabs/cohere-transcribe-03-2026) |
| Community ONNX Quantized Model (ModelScope) | [[https://modelscope.cn/models/manyeyes/cohere-transcribe-03-2026-int8-onnx](https://modelscope.cn/models/manyeyes/cohere-transcribe-03-2026-int8-onnx)](https://modelscope.cn/models/manyeyes/cohere-transcribe-03-2026-int8-onnx) |
| Cohere Official Tech Blog | [[https://cohere.com/blog/transcribe](https://cohere.com/blog/transcribe)](https://cohere.com/blog/transcribe) |
| HuggingFace Online Demo | [[https://huggingface.co/spaces/CohereLabs/cohere-transcribe-03-2026](https://huggingface.co/spaces/CohereLabs/cohere-transcribe-03-2026)](https://huggingface.co/spaces/CohereLabs/cohere-transcribe-03-2026) |

## 8. Copyright
cohere-transcribe is open-sourced by the Cohere Labs team under the **Apache 2.0 license**. It can be freely used, modified and redistributed for academic research and commercial products. BibTeX citation:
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

## 9. Citation Statement
The training scale of **500,000 hours of human-curated audio-text paired data** for the cohere-transcribe-03-2026 model was publicly announced by the Cohere research team upon official release. This parameter is **not documented in the original Cohere official blog post** but is formally recorded and verified in authoritative industry technical reviews.

The training dataset is augmented with synthetic noise ranging from 0–30 dB SNR to improve environmental robustness. Detailed dataset composition, language-hour distribution, and data source proportions are not officially disclosed by Cohere.

### Reference
1. AI Wiki. 2026. Cohere Transcribe. Retrieved September 24, 2026 from [https://aiwiki.ai/wiki/cohere_transcribe](https://aiwiki.ai/wiki/cohere_transcribe)

### BibTeX
```bibtex
@online{aiwiki2026cohere,
  title={Cohere Transcribe},
  author={{AI Wiki}},
  year={2026},
  url={[https://aiwiki.ai/wiki/cohere_transcribe](https://aiwiki.ai/wiki/cohere_transcribe)},
  urldate={2026-09-24}
}
```

> **Note**: The official release is PyTorch weights. The community ONNX quantized version is exported by third parties and suitable for offline deployment on low-compute devices. The model itself only performs speech-to-text conversion. Timestamps, speaker diarization and automatic language detection must be implemented separately in upper-layer applications.

---

## v1.0/en/blog/post-005.md

# Dolphin: 0.1B/0.4B Multilingual Speech Recognition Models for Eastern Languages

## 1. Project Background & Research Team

Dolphin is a multilingual, multi-task speech recognition model jointly developed by **Dataocean AI and Tsinghua University**. Its technical report was released on **March 26, 2025** ([arXiv:2503.20212](https://arxiv.org/abs/2503.20212)). Rather than being a generic Whisper clone aimed at a single language, it focuses its research on the **40 Eastern languages** of East Asia, South Asia, Southeast Asia and the Middle East, while also covering **22 Chinese dialects**.

The official repository explicitly releases the code and model weights under the **Apache 2.0** license. By May 2026, upstream had also released the Dolphin-CN-Dialect series, adding base and small models for Chinese dialects along with streaming, prompt and other variants. One distinction matters here: **the current ManySpeech model table includes the two multilingual ONNX series, base and small, from DolphinAsr**; whether the newly added upstream dialect, streaming or hotword variants already have corresponding ONNX exports should be checked against the ManySpeech model pages.

## 2. Model Overview & Capability Boundaries

According to the official README and paper, Dolphin has the following main specifications:

| Item | Official Public Information |
| :--- | :--- |
| Developer | Dataocean AI, Tsinghua University |
| Language coverage | 40 Eastern languages, plus 22 Chinese dialects |
| Public general-purpose models | base: 0.1B parameters; small: 0.4B parameters |
| Training data | Over 210,000 hours, combining DataoceanAI proprietary data and open-source datasets |
| Tasks | Speech recognition, voice activity detection (VAD), speech segmentation, language identification (LID) |
| License | Apache 2.0 |

In the upstream README's model table, medium (0.9B) and large (1.7B) are listed as planned and are not marked as released. Therefore, when we discuss Dolphin's "lightweight deployment" in ManySpeech, the models concerned are mainly **base and small**; the unreleased larger models should not be counted among the available options.

One key design of Dolphin is its **two-level language tag**: the first level specifies the language (e.g., `<zh>`, `<ja>`), and the second specifies the region (e.g., `<CN>`, `<JP>`). This allows the same model to distinguish regional differences and dialect variants more finely, and also explains why the paper emphasizes "Eastern languages" rather than simply calling it multilingual. The official documentation also states explicitly that Dolphin **does not support translation tasks** and that it removes Whisper's previous text and related tokens.

## 3. Architecture & Training Approach

According to the official paper and repository, Dolphin generally follows the Encoder-Decoder approach of Whisper / OWSM, with a number of adjustments oriented toward Eastern languages:

1. **Joint CTC-Attention architecture**: The encoder output feeds both CTC and Attention decoding, rather than relying on a single purely autoregressive decoding path.
2. **E-Branchformer encoder + standard Transformer decoder**: The official README explicitly names this combination rather than simply copying Whisper's encoder.
3. **Multi-task data format**: Beyond transcription, a single model can perform VAD, segmentation and language identification, so Dolphin is more than a concatenation of an "acoustic model + language model."
4. **Two-level language and region tokens**: Separating "what language is spoken" from "which regional accent is present" better suits Eastern languages where closely related languages and cross-regional accents coexist.
5. **No previous-text prediction and no translation**: Reducing branches irrelevant to Dolphin's goals in Whisper-style multi-task modeling, concentrating capacity on recognition in the target language directions.

For training data, the official sources give only the overall figure of "over 210,000 hours, combining proprietary and open-source data," without itemizing the language mix, proprietary-to-public data ratio or number of training epochs in the README. A more rigorous phrasing is therefore: **the 210,000 hours is the officially disclosed data-scale figure; it cannot be used to infer the actual supervised hours per language, nor can it directly support an accuracy ranking for any particular language.**

## 4. How to Read the Published Evaluations

The core conclusion in the paper's abstract is that Dolphin achieves better recognition performance than the open-source models available at the time on a variety of Eastern languages. But this is not a "champion" number that can be quoted without regard to test sets, languages or metric definitions: writing systems, tokenization and CER/WER definitions differ greatly across languages, and the same word error rate cannot be compared directly across languages.

A more reliable way to choose a model is to split some of your real audio into a small validation set and compare models using the same text normalization and evaluation scripts:

- Whether your target language or dialect is in the model's language/region tag table;
- Whether near-field, far-field, noise, accent and speaking-rate conditions are close to the official training setup;
- If you use int8 or `opt` exports, whether character error rate and throughput remain acceptable after quantization;
- Whether default punctuation post-processing is needed, and whether punctuation changes the readability of proper nouns or numbers.

## 5. Using Dolphin in ManySpeech

ManySpeech converts the official weights to ONNX and provides `base` / `small` in FP32, INT8 and `opt` versions in its model table; all have a recognition type of **non-streaming**. Specifically:

- `DolphinAsr-base-onnx`, `DolphinAsr-small-onnx`: standard ONNX exports;
- Names containing `int8`: INT8 quantization, suited to CPU and memory-constrained environments;
- Names containing `opt`: described in the site documentation as optimized versions that move the audio feature extraction module out of the model to reduce inference overhead.

The site's model table also notes two capability boundaries for Dolphin: **it does not natively output punctuation and it supports timestamps**. The ManySpeech CLI invokes a punctuation model for post-processing by default, so "the model does not output punctuation" does not mean the final result necessarily has no punctuation. If you want subtitles, you can output SRT directly during offline recognition:

```bash
# First run a low-cost check with base + int8 + opt
manyspeech asr -t offline -i file -f "east_asia_sample.wav" --model DolphinAsr-base-int8-onnx-opt

# For long audio with higher quality requirements and subtitles, switch to small and output SRT
manyspeech asr -t offline -m chunk --format srt -f "documentary.wav" --model DolphinAsr-small-onnx-opt
```

The first command uses `-f` to specify the file; `-t offline` means non-streaming recognition of the complete audio. The second uses `-m chunk` for chunked processing and `--format srt` to generate subtitles. The first time a given `--model` is used, ManySpeech downloads the corresponding model package on demand from ModelScope; after that, inference can run locally offline.

## 6. Typical Scenarios & Deployment Advice

Dolphin's positioning makes it suitable for the following tasks:

- **Cross-regional multilingual speech archiving**: a batch of recordings contains South Asian, Southeast Asian or Middle Eastern languages, and you want one local model to reduce switching between multiple toolchains;
- **Dialect and accent research**: you need to cover multiple Chinese dialects or regional variants and can accept applying language/region tags first;
- **Offline subtitles and content moderation preprocessing**: timestamps are needed, and you are willing to restore readability with ManySpeech's punctuation model;
- **CPU or edge-device prototypes**: validate resources and accuracy with base / int8 first, then decide whether to switch to small or FP32.

Note that Dolphin's current models in ManySpeech are not streaming. If your goal is characters appearing as you speak into a microphone, prefer the online series in the model table (such as Paraformer online, K2/Zipformer online, etc.), or use the offline model + chunked processing described in the site documentation, accepting the latency-accuracy trade-off. For very low-resource environments, start with `int8` and then run an A/B test on real data; do not assume that a small parameter count alone guarantees that recognition quality meets your business needs.

## 7. Open-Source Channels & Licensing

| Resource | Link |
| :--- | :--- |
| Dolphin official GitHub | [github.com/DataoceanAI/Dolphin](https://github.com/DataoceanAI/Dolphin) |
| Technical report | [arXiv:2503.20212](https://arxiv.org/abs/2503.20212) |
| ManySpeech ONNX model page (example) | [manyeyes/DolphinAsr-base-int8-onnx-opt](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-int8-onnx-opt) |
| ManySpeech offline model list | [DolphinAsr series](/models/asr/dolphin) |

The upstream code and model weights are Apache 2.0; ManySpeech's ONNX conversions are community-exported artifacts. For specific model files, quantization methods and redistribution terms, refer to the ModelScope model pages, and do not treat them as an official release from the upstream repository.

## 8. References

1. DataoceanAI, Tsinghua University. *Dolphin* GitHub README [EB/OL]. [https://github.com/DataoceanAI/Dolphin](https://github.com/DataoceanAI/Dolphin), accessed 2026-12-22.
2. Meng Y, Li J, Lin G, et al. *Dolphin: A Large-Scale Automatic Speech Recognition Model for Eastern Languages* [EB/OL]. arXiv:2503.20212, 2025-03-26. [https://arxiv.org/abs/2503.20212](https://arxiv.org/abs/2503.20212).
3. ManySpeech Docs. *DolphinAsr Series* [EB/OL]. Internal path: `/models/asr/dolphin`, accessed 2026-12-22.
4. ManySpeech Docs. *Model Selection Guide and ASR Model Table* [EB/OL]. Internal path: `/cli/models/selection-guide/`, accessed 2026-12-22.

> Note: The official model specifications, language coverage, data scale and licensing discussed in this article come from the upstream README and paper; ManySpeech's ONNX names, quantization/optimization suffixes and commands come from the site's model tables and CLI documentation. Upstream capabilities and the site's exports are not always in sync; before actual use, refer to the corresponding model page and the current version's `manyspeech asr --help`.


---

## v1.0/en/blog/post-006.md

# The FunASR Family: How Paraformer and SenseVoice Put Speed, Timestamps and Rich Text in One Selection Table

## 1. Project Background & Research Team

**FunASR** is a foundational end-to-end speech recognition toolkit open-sourced and continuously maintained by the Speech Lab at Alibaba DAMO Academy. According to the official repository, it goes beyond speech recognition, also providing VAD, punctuation restoration, language models, speaker verification, speaker diarization and multi-speaker ASR, with the goal of connecting academic research and industrial applications. Its representative model, **Paraformer-large**, is an industrial-grade non-autoregressive end-to-end speech recognition model whose paper was published at INTERSPEECH 2022.

**SenseVoice**, in turn, belongs to the **FunAudioLLM** model family; its paper is titled *FunAudioLLM: Voice Understanding and Generation Foundation Models for Natural Interaction Between Humans and LLMs* ([arXiv:2407.04051](https://arxiv.org/abs/2407.04051)). The currently public checkpoint is **SenseVoiceSmall**, and the official repository has moved to QwenAudio/SenseVoice. ManySpeech groups it with the other FunASR models on the "FunASR Series" page to make selection by ONNX filename easy. This article follows the same site grouping, but distinguishes the two upstream teams, papers and license terms.

## 2. Which Models Are Actually in the Family

Newcomers most easily mistake "FunASR" for the name of a single model. In fact, it is more like a toolbox plus a collection of models. In ManySpeech's model table, the directly related categories are:

| Category | Representative Model | Official Public Positioning | Common Forms in ManySpeech |
| :--- | :--- | :--- | :--- |
| Paraformer | Paraformer-large | 220M parameters, non-streaming/streaming, strong in Chinese and English; the official repository cites training on 60,000 hours of Chinese and 50,000 hours of English | `paraformer-large-zh-en-…-offline`, `…-online`, some with `timestamp` |
| Multilingual/dialect Paraformer | zh / yue / en multilingual version | Community-trained version for mixed Chinese, Cantonese and English scenarios | `paraformer-large-zh-yue-en-…` series |
| SeACo-Paraformer | `paraformer-seaco-large-zh-…` | Hotword-customizable model for Chinese; decouples the hotword module from ASR and boosts through posterior probability fusion | `paraformer-seaco-large-zh-timestamp-onnx-offline` |
| SenseVoice | SenseVoiceSmall | Non-autoregressive, multilingual, with rich-text output capabilities such as emotion and audio events | `sensevoice-small-onnx`, `sensevoice-small-int8-onnx`, etc. |

One very important distinction in scope: the SenseVoice research paper describes a broader study covering **more than 50 languages** and using over 400,000 hours of data, but the currently released **SenseVoiceSmall checkpoint supports ASR and language identification only for Chinese, Cantonese, English, Japanese and Korean**. The research scope in the paper should not be stated directly as "this open-source checkpoint supports more than 50 languages."

## 3. Architecture: One Path Outputs Faster in Parallel, the Other Reads Out More Information

### 3.1 Paraformer: Non-Autoregression Does Not Mean Sacrificing Accuracy

Autoregressive (AR) Transformers generate tokens one at a time, giving good accuracy but making inference latency hard to reduce. Single-step non-autoregressive (NAR) models can output in parallel, but face two difficulties: they do not know how many tokens to generate, and they lack context-dependency modeling among output tokens.

Paraformer's paper introduces two key designs:

1. **CIF-based predictor**: uses Continuous Integrate-and-Fire to predict the number of output tokens and generate the corresponding latent variables;
2. **Glancing Language Model (GLM) sampler**: generates semantic embeddings to strengthen the non-autoregressive decoder's modeling of contextual interdependence.

The paper also introduces a negative-sample strategy for minimum word error rate training and reports that, on AISHELL-1, AISHELL-2 and an industrial 20,000-hour task, it matches the performance of the then state-of-the-art AR Transformer while achieving **more than 10× speedup**. This is a paper conclusion obtained under specific experimental conditions; it should not be read as "10× faster than all autoregressive models on any machine or any model."

### 3.2 SenseVoiceSmall: Outputting Labels in Addition to Recognition

SenseVoiceSmall uses a non-autoregressive end-to-end framework. Capabilities listed in the official README include:

- Speech recognition in five languages: Chinese, Cantonese, English, Japanese and Korean;
- Language identification (LID);
- Speech emotion recognition (SER);
- Acoustic event classification/detection (AEC / AED), such as music, applause, laughter, crying and coughing.

The official efficiency comparison states that in the specified benchmark, SenseVoiceSmall's inference speed is more than 5× faster than Whisper-Small and 15× faster than Whisper-Large. Here, too, the numbers must be read together with the model configuration, hardware and test scripts; they are not fixed multipliers for every deployment environment.

A special reminder: **the current ManySpeech model table mainly promises ASR transcription, punctuation and timestamps; whether emotion/audio-event labels are output is not covered by the unified capability descriptions on these ONNX model pages.** If your business needs SER/AED, first verify the output structure on the target converted version, or evaluate with the official FunASR/SenseVoice runtime; do not infer from upstream papers alone that the ManySpeech CLI already exposes these rich-text fields.

## 4. Licensing: Code, Model Weights and Converted Versions Must Be Considered Separately

The FunASR repository code uses the **MIT License**, but its pre-trained models have separate model license agreements. SenseVoice's code is also MIT, while its model weights are released separately; the current official repository explicitly cautions that the license discussion for SenseVoiceSmall is still ongoing, so users should check the specific model card, version and `MODEL_LICENSE` text before use. ManySpeech's ONNX exports are yet another layer of artifacts, whose descriptions on their ModelScope model pages need to be checked as well.

For enterprise deployment, therefore, do not assume that all models can be used commercially without conditions just because "the project is MIT." A safer practice is to record the "code license, upstream weight license and ManySpeech converted-weight license" separately, and archive the exact model version number you actually downloaded.

## 5. Selecting and Calling Models in ManySpeech

ManySpeech provides ONNX models for Paraformer, SeACo-Paraformer and SenseVoice, all invoked through `manyspeech asr`. The key differences in the site's model table can be condensed into this table:

| Your Primary Goal | Look First At | Notes |
| :--- | :--- | :--- |
| Chinese/English offline transcription + native timestamps | `paraformer-large-zh-en-timestamp-onnx-offline` | Marked non-streaming in the model table; outputs timestamps, suitable for subtitles and paragraph positioning |
| Low-latency microphone input | `paraformer-large-zh-en-onnx-online` | Streaming accuracy usually differs from offline; 2pass refinement can be used for important content |
| Chinese hotwords/proper names | `paraformer-seaco-large-zh-timestamp-onnx-offline` | Hotword capability comes from SeACo; refer to the current CLI help for specific hotword parameters |
| Mixed Chinese/Cantonese/English | `paraformer-large-zh-yue-en-…` | Note the naming and provenance of the 2024 community version; compare quality where necessary |
| Short audio, multilingual, rich-text labels | `sensevoice-small-int8-onnx` | Five languages; the ManySpeech ONNX table does not promise emotion/event fields — test them yourself |

A few commands you can use directly:

```bash
# Chinese meeting recording: Paraformer offline + timestamps + SRT
manyspeech asr -t offline -i file -f "meeting_zh.wav" --format srt \
  --model paraformer-large-zh-en-timestamp-onnx-offline

# Real-time microphone output: Paraformer online
manyspeech asr -t online -i mic --model paraformer-large-zh-en-onnx-online

# Short multilingual audio: SenseVoiceSmall INT8 ONNX
manyspeech asr -t offline -i file -f "short_multilingual.wav" --model sensevoice-small-int8-onnx

# 2pass: online produces a fast draft, offline SeACo-Paraformer handles final refinement and timestamps
manyspeech asr -t 2pass -i mic \
  --model paraformer-large-zh-en-onnx-online \
  --model2 paraformer-seaco-large-zh-timestamp-onnx-offline
```

ManySpeech CLI enables punctuation restoration by default; to evaluate the model's native punctuation, pass `--punc ""` as a global option to disable it. For a model like SenseVoice that has built-in punctuation and inverse text normalization, it is advisable to test "native output" and "output after PUNC" separately, to avoid duplicate processing or mixing Chinese/English punctuation rules.

## 6. Typical Applications

- **Meeting and lecture recording transcription**: Paraformer's offline timestamped version with VAD chunking and SRT output suits long-audio archiving and review;
- **Real-time subtitles and voice input**: Paraformer online provides low-latency drafts, with 2pass or offline post-processing where needed;
- **Domain hotwords**: for Chinese scenarios concentrated with brand names, personal names and product names, try SeACo-Paraformer first;
- **Multilingual short audio or mixed-language material**: SenseVoiceSmall offers a single model for Chinese, Cantonese, English, Japanese and Korean, suitable as a baseline;
- **Emotion/event analysis research**: use the official SenseVoice runtime, or confirm that the converted version supports these outputs before putting it into production.

## 7. Open-Source Channels & License Information

| Resource | Link |
| :--- | :--- |
| FunASR official repository | [github.com/modelscope/FunASR](https://github.com/modelscope/FunASR) |
| Paraformer paper | [arXiv:2206.08317](https://arxiv.org/abs/2206.08317) |
| SenseVoice official repository | [github.com/QwenAudio/SenseVoice](https://github.com/QwenAudio/SenseVoice) |
| FunAudioLLM paper | [arXiv:2407.04051](https://arxiv.org/abs/2407.04051) |
| ManySpeech model documentation | [FunASR series](/models/asr/funasr) |

## 8. References

1. Gao Z, Zhang S, McLoughlin I, Yan Z. *Paraformer: Fast and Accurate Parallel Transformer for Non-autoregressive End-to-End Speech Recognition* [C]. INTERSPEECH 2022. [https://arxiv.org/abs/2206.08317](https://arxiv.org/abs/2206.08317).
2. An K, Chen Q, Deng C, et al. *FunAudioLLM: Voice Understanding and Generation Foundation Models for Natural Interaction Between Humans and LLMs* [EB/OL]. arXiv:2407.04051, 2024. [https://arxiv.org/abs/2407.04051](https://arxiv.org/abs/2407.04051).
3. modelscope/FunASR. *FunASR: A Fundamental End-to-End Speech Recognition Toolkit* README [EB/OL]. [https://github.com/modelscope/FunASR](https://github.com/modelscope/FunASR), accessed 2026-12-22.
4. QwenAudio/SenseVoice. *SenseVoice* README [EB/OL]. [https://github.com/QwenAudio/SenseVoice](https://github.com/QwenAudio/SenseVoice), accessed 2026-12-22.
5. ManySpeech Docs. *FunASR Series* and *Model Selection Guide* [EB/OL]. Internal paths: `/models/asr/funasr`, `/cli/models/selection-guide/`, accessed 2026-12-22.

> Note: The model specifications, training-data figures, paper conclusions and licenses in this article follow the official papers/repositories; ManySpeech model names, export forms and commands come from the site documentation. Upstream READMEs and license statements may be updated; re-check the corresponding model card before release.


---

## v1.0/en/blog/post-007.md

# K2TransducerAsr and Zipformer: Streaming Recognition Engines Built for Real-Time Speech

## 1. Project Background: "Training" and "Deployment" in the k2-fsa Ecosystem

Many readers seeing a filename like `k2transducer-zipformer-…-online-…` for the first time assume it is a standalone model or a company product. A more accurate understanding is that it comes from the **k2-fsa** open-source ecosystem, whose primary training framework is **icefall** and whose inference runtime for on-device and multilingual deployment is **sherpa-onnx**; ManySpeech converts the models trained and released by various researchers and communities in this ecosystem into ONNX and wraps them under the single inference category `K2TransducerAsr`.

K2TransducerAsr is therefore not "one model" but an entire model repository: it includes LSTM and Conformer models as well as a large number of **Zipformer** and Zipformer-CTC models; it covers English and Chinese as well as Cantonese, Thai, Japanese, Russian, Vietnamese and Korean, among other languages; and it offers both online streaming and offline non-streaming versions. ManySpeech's value is in organizing these results, previously scattered across sherpa-onnx / icefall, into a unified CLI and model naming scheme, so they can be switched directly with `--model`.

## 2. What Transducer and Zipformer Each Solve

### 2.1 Transducer: Building "Transcribe While Listening" into the Model Structure

A Transducer (RNN-T and its later variants) usually consists of three parts:

- **Encoder**: maps audio frames to acoustic representations;
- **Predictor / Decoder**: maintains a prediction state based on tokens already emitted;
- **Joiner**: combines the Encoder and Predictor outputs to jointly predict "what the next token is" or "output blank (keep listening)."

This structure naturally supports streaming: as long as the Encoder receives audio in chunks, the Joiner can keep producing new tokens over time steps without waiting for the whole utterance to end. This is why Transducers are particularly suited to live microphone subtitles, voice input and voice commands. The cost is a more complex decoding path and training objective than CTC; the Zipformer models with a `ctc` suffix in the ManySpeech documentation belong to another branch that uses a CTC decoding objective, which is usually simpler and more direct but should not be conflated with the Transducer version.

### 2.2 Zipformer: Making the Encoder Faster and More Memory-Efficient

Zipformer is an Encoder architecture published by the k2-fsa team at **ICLR 2024**; the paper is titled *Zipformer: A faster and better encoder for automatic speech recognition* ([arXiv:2310.11230](https://arxiv.org/abs/2310.11230)). According to the paper's abstract, its main changes relative to Conformer include:

1. **U-Net-like multi-scale structure**: several intermediate layers operate at lower frame rates, reducing computation;
2. **Rearranged block structure**: more modules that reuse attention weights for greater efficiency;
3. **BiasNorm**: an improved LayerNorm that retains some length information;
4. **SwooshR / SwooshL activation functions**: reported in the paper to outperform Swish;
5. **ScaledAdam optimizer**: scales updates to each tensor's current scale to help convergence faster.

The paper reports results on LibriSpeech, AISHELL-1 and WenetSpeech compared with other state-of-the-art ASR models of the time. It should be stressed that these are **Encoder-level research findings**, not a uniform accuracy guarantee that can be applied to every ManySpeech `K2TransducerAsr` model. Zipformer models differ in parameter count, training data, language and whether they are quantized; ultimately it comes down to the specific model card and your own test set.

## 3. The K2TransducerAsr Model Landscape in ManySpeech

The site's model table divides K2TransducerAsr into streaming and non-streaming groups, spanning a long product line from classic small models to models newly released in 2025–2026. By use case, they can be understood as follows:

| Need | Series to Look At First | Notes |
| :--- | :--- | :--- |
| Real-time Chinese/English microphone recognition | `k2transducer-zipformer-…-online-…` | Includes Chinese, English and Chinese-English mixed online models; some with `large` / `xlarge` or `ctc` |
| Chinese offline transcription | `k2transducer-zipformer-…-zh…-offline-…` | Training variants such as zipformer, WenetSpeech and multi-zh-hans |
| Cantonese, Thai, Japanese, Russian, Vietnamese, etc. | Non-streaming models with the corresponding language suffix | The ManySpeech table includes multiple multilingual offline models, easy to select by language |
| Low-latency bilingual Chinese-English | Online models with `x-asr-zh-en-160ms` / `480ms` | Entries added in 2026; the milliseconds in the name indicate their latency tier |
| Want 2pass to balance real-time and accuracy | One online model + one offline model | Specify separately via `--model` and `--model2` |

The site table also notes a point that is easy to overlook: ManySpeech's K2TransducerAsr **typically does not natively output punctuation or timestamps**. It is therefore best suited as the real-time recognition engine itself, rather than as a model that "generates precise character-level subtitles out of the box." The CLI's default punctuation model adds punctuation to results; generating SRT usually relies on time boundaries created by VAD or streaming chunks, and subtitle granularity and accuracy should be judged from the actual output.

## 4. Running It in ManySpeech

### 4.1 Online Microphone Recognition

```bash
manyspeech asr -t online -i mic \
  --model k2transducer-zipformer-ctc-large-zh-onnx-online-yuekai-20250630
```

`-t online` with microphone input is suited to producing text while speaking. Here `ctc-large-zh` is a Zipformer-CTC online model; if you prefer the unified Transducer decoding framework, you can also switch to a non-`ctc` `k2transducer-zipformer-large-zh-…-online-…` version in the table, focusing on comparing latency, resource use and accuracy for your target accent.

### 4.2 Offline File Transcription

```bash
manyspeech asr -t offline -i file -f "podcast_zh_en.wav" \
  --model k2transducer-zipformer-zh-en-onnx-offline-20231122
```

This is a Chinese-English bilingual offline model command. For long audio, add `-m chunk` to have ManySpeech process it in chunks; note, however, that ManySpeech's chunking is an inference-orchestration layer and is not equivalent to the model's native streaming capability. Offline models see more context at once and are usually better for archiving and transcription.

### 4.3 2pass: Online Draft + Offline Refinement

```bash
manyspeech asr -t 2pass -i mic \
  --model k2transducer-zipformer-ctc-large-zh-onnx-online-yuekai-20250630 \
  --model2 k2transducer-zipformer-zh-onnx-offline-wenetspeech-20230615
```

The point of 2pass is not "two models speaking at the same time"; rather, the online model produces a low-latency first-pass result, and the offline model re-scores/re-recognizes the same audio at higher quality after the utterance ends. In ManySpeech's parameter documentation, `--model2` is the secondary model for 2pass. For the exact fusion strategy and output-refresh behavior, it is advisable to observe the desktop client or 2pass mode in practice.

## 5. Selection Advice: When to Choose K2/Zipformer

**Good fits:**

- **Real-time microphone subtitles, voice input and voice commands** where latency matters;
- **Multilingual, multi-region models**, without integrating a different framework for each language;
- Running on CPU, edge devices or desktops with **ONNX / ONNX Runtime**, and accepting that accuracy must be validated model by model;
- Comparing latency-accuracy curves across **Transducer vs. CTC, small/large/xlarge, quantized vs. unquantized**.

**Not a direct fit:**

- High-accuracy native character-level timestamps and ready-made subtitles: look at models with native timestamp support such as Paraformer timestamp, Whisper and Parakeet, or first validate K2's subtitle quality under VAD/chunking;
- Built-in punctuation, rich text or hotwords: K2TransducerAsr does not make these strengths in the ManySpeech table; you need CLI post-processing or another model such as SeACo-Paraformer;
- Chinese offline long audio only and looking for a more mature off-the-shelf combination: Paraformer/FunASR and the Fun-ASR series may be easier; K2 suits teams willing to tune streaming parameters and model tiers themselves.

## 6. Open-Source Channels & Licensing

| Resource | Link |
| :--- | :--- |
| k2-fsa / icefall training framework | [github.com/k2-fsa/icefall](https://github.com/k2-fsa/icefall) |
| k2-fsa / sherpa-onnx inference runtime | [github.com/k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) |
| Zipformer online model list (sherpa docs) | [Zipformer-transducer-based Models](https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/zipformer-transducer-models.html) |
| Zipformer paper | [arXiv:2310.11230](https://arxiv.org/abs/2310.11230) |
| ManySpeech offline/online model tables | [K2TransducerAsr series](/models/asr/k2) |

Licenses for code and models in the K2 ecosystem are not uniform: icefall and sherpa-onnx are open-source projects, but each pre-trained model may have its own provenance, training data and license statement. ManySpeech's ModelScope model pages are the actual publication pages for the converted versions; commercial use requires checking each model individually rather than stating broadly that "the whole K2 suite is commercially usable."

## 7. Further Reading

1. Yao Z, Guo L, Yang X, et al. *Zipformer: A faster and better encoder for automatic speech recognition* [C]. ICLR 2024. [https://arxiv.org/abs/2310.11230](https://arxiv.org/abs/2310.11230).
2. k2-fsa. *icefall* [EB/OL]. [https://github.com/k2-fsa/icefall](https://github.com/k2-fsa/icefall), accessed 2026-12-22.
3. k2-fsa. *sherpa-onnx Pretrained Models* [EB/OL]. [https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/zipformer-transducer-models.html](https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/zipformer-transducer-models.html), accessed 2026-12-22.
4. ManySpeech Docs. *K2TransducerAsr Series* and *Typical Usage Examples* [EB/OL]. Internal paths: `/models/asr/k2`, `/cli/usage/examples`, accessed 2026-12-22.

> Note: The architecture and paper data in this article come from the ICLR 2024 paper and official k2-fsa documentation; ManySpeech model names, capability tables and commands come from the site documentation. Because models in the k2-fsa ecosystem are updated frequently, refer to the current ManySpeech model pages and each upstream model card for the latest model list and availability.


---

## v1.0/en/blog/post-008.md

# MedASR: Google's 105M Medical Dictation Model and the Boundaries You Must Understand Before Local Deployment

## 1. Project Background: A Purpose-Built ASR for Medical Dictation

MedASR is a medical speech-to-text model from **Google Research**, part of the **Health AI Developer Foundations (HAI-DEF)** series. Google released MedASR in the same research blog post in early 2026 that introduced MedGemma 1.5, positioning it as a foundation model to help developers build voice applications such as medical dictation and clinical documentation. The more complete technical report cited by the model card is a 2026 preprint ([arXiv:2605.16555](https://arxiv.org/abs/2605.16555)).

Thinking of it as "a specialized vocabulary for medical settings" is inaccurate: MedASR is a complete acoustic-to-text model trained on de-identified physician dictation data, with a focus on improving medical terminology and real dictation patterns in specialties such as radiology, internal medicine and family medicine. Its relationship to general-purpose ASR is more like "a specialist" and "a general practitioner": general models cover a broad range, while a specialized model is more detailed in its target setting but cannot automatically handle other languages or general scenarios.

## 2. Model Overview & Capability Boundaries

According to Google's HAI-DEF model card and official blog, MedASR's public specifications can be summarized as:

| Item | Official Information |
| :--- | :--- |
| Developer | Google Research / Health AI Developer Foundations |
| Parameters | 105M |
| Architecture | **Conformer**-based speech-to-text model |
| Input | Mono audio, 16 kHz, int16 waveform |
| Output | Plain-text transcription (text-only) |
| Language | English, for medical dictation and transcription |
| Training data | About 5,000 hours of de-identified physician dictation covering radiology, internal medicine, family medicine and other specialties |
| License | HAI-DEF terms (marked `other` on the Hugging Face model card), not a permissive general-purpose license such as Apache/MIT |

The figures above—"105M, Conformer, 16 kHz mono, 5,000 hours, English medical dictation"—are those given by the official model card and Google's blog. The model card also positions MedASR as a **starting-point model**, encouraging developers to adapt it further to their own clinical workflows, rather than claiming it can be directly production-ready for every hospital, every specialty and every accent.

Also note that `medasr-onnx` on ManySpeech/ModelScope is a community-converted version. Its input/output conventions, quantization method and downstream redistribution terms should be taken from the ManySpeech model page; the original official model is on Hugging Face with gated access, and using it typically requires logging in and agreeing to the terms.

## 3. Why It Matters: Solving a Narrower Problem with a Smaller Model

MedASR has only 105M parameters, which is very small among today's speech models with hundreds of millions or billions of parameters. It follows a "narrow the scope, go deep in the domain" path:

- **High terminology density**: physician dictation is full of anatomical structures, medications, examination names and abbreviations; a general ASR's general-language prior may not help;
- **Distinctive dictation structure**: radiology reports often use fixed sentence patterns and templated expressions that differ substantially from everyday conversation, podcasts and meetings;
- **Hard-to-obtain data**: high-quality medical speech-text pairs are expensive and privacy-sensitive, and public datasets are far fewer than general-purpose corpora;
- **Local deployment sensitivity**: medical audio has strong privacy requirements, and whether it can be processed offline in-hospital or on-device often matters more than "a few extra points of WER in the cloud";

Therefore, MedASR is not competing with Whisper or Parakeet on general leaderboards; it provides a reasonably parameter-efficient, further fine-tunable starting point for the vertical domain of medical dictation.

## 4. Official Public Evaluation: How to Read 5.2% WER

The Google Research blog reports two sets of figures worth remembering for MedASR's public evaluation:

- **Chest X-ray-related dictation**: MedASR's word error rate (WER) is **5.2%**, versus **12.5%** for Whisper large-v3; Google states this is about a **58%** reduction in errors;
- **Internal multi-specialty, multi-speaker medical dictation benchmark**: MedASR also scores **5.2%**, while Whisper large-v3 scores **28.2%**; Google states this is about an **82%** reduction in errors.

These two results send a clear signal: on the distribution of medical dictation, the gains from a specialized model far exceed simply scaling up a general model. But they do not mean:

1. "MedASR achieves 5.2% WER on any medical audio"—5.2% is a point estimate on a specific evaluation set;
2. "MedASR beats Whisper across the board"—general multilingual performance, non-medical content, translation and other tasks are not covered by this conclusion;
3. "The ManySpeech ONNX version is guaranteed to produce the same numbers"—export, quantization, decoding implementation and audio preprocessing all affect actual results.

## 5. Using MedASR in ManySpeech

ManySpeech's model library currently provides one non-streaming model, `medasr-onnx`, marked in the table as supporting English, with both punctuation and timestamps listed as "No." Its typical use is therefore: first convert medical audio into 16 kHz mono WAV, then run offline ASR to obtain the text.

```bash
# Use ManySpeech's medasr-onnx for offline transcription of an English medical dictation clip
manyspeech asr -t offline -i file -f "dictation_en.wav" --model medasr-onnx
```

If the input is a long recording, keep the default upstream VAD chunking or split the recording externally into segments with clear boundaries. If you need subtitles, do not assume MedASR natively outputs timestamps: the ManySpeech table lists no timestamp capability for this model, so timestamps must be generated separately using VAD segmentation or an additional alignment tool, and segmentation errors should be spot-checked.

ManySpeech attaches a punctuation model after ASR by default. Although the MedASR model table marks no native punctuation, this does not prevent the final text from receiving punctuation in the default pipeline; conversely, to evaluate the model's own punctuation habits, use `--punc ""` to disable post-processing and compare. Drug names, dosages, dates and abbreviations in medical text are very sensitive to punctuation; it is advisable to save both the "raw output" and the "punctuated output" and manually verify key values.

## 6. Suitable Scenarios & Pre-Launch Risk Checklist

**Scenarios worth trying:**

- Offline transcription prototypes for English dictation in radiology, internal medicine, family medicine and similar specialties;
- Handling sensitive medical audio and wanting to validate first in a local ONNX environment;
- Having in-house labeled data and planning to fine-tune MedASR further;
- When general ASR performs poorly on medical terminology and you want to introduce a specialized medical model for comparison or model ensembling.

**Must check before launch:**

1. **Compliance and licensing**: HAI-DEF has dedicated terms of use and is not equivalent to Apache 2.0; ask legal/compliance to confirm the permitted uses, regions and redistribution boundaries.
2. **Language and accent**: the model card targets English medical dictation; non-English or strongly accented scenarios cannot be extrapolated directly from English results.
3. **Accuracy of structured data**: ManySpeech documentation cautions that recognition of non-standard drug names, dates/times and other structured information may fluctuate. Content involving prescriptions, dosages and diagnoses must be reviewed by a human.
4. **Hallucination and silence**: any generative ASR may produce implausible text on silence or noise; keeping VAD, confidence checks and validation of key fields matters more than blindly pursuing speed.
5. **Data governance**: local inference can reduce the risk of data leaving the institution, but access control for recordings, de-identification, log retention and model-file permissions still need to be designed separately; the tool itself does not constitute compliance certification.

MedASR's role is not to replace physicians or medical-record reviewers, but to turn less-structured spoken dictation into an editable first draft. Building this into product workflows and interaction design is more valuable than simply marketing it as a "medical large model."

## 7. Resources & License

| Resource | Link |
| :--- | :--- |
| Google HAI-DEF: MedASR overview | [developers.google.com/health-ai-developer-foundations/medasr](https://developers.google.com/health-ai-developer-foundations/medasr) |
| MedASR Model Card | [developers.google.com/health-ai-developer-foundations/medasr/model-card](https://developers.google.com/health-ai-developer-foundations/medasr/model-card) |
| Health AI Developer Foundations Terms | [developers.google.com/health-ai-developer-foundations/terms](https://developers.google.com/health-ai-developer-foundations/terms) |
| Google Research announcement blog | [Next generation medical image interpretation with MedGemma 1.5 and medical speech to text with MedASR](https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/) |
| Hugging Face original model | [google/medasr](https://huggingface.co/google/medasr) |
| ManySpeech ONNX model page | [manyeyes/medasr-onnx](https://www.modelscope.cn/models/manyeyes/medasr-onnx) |

## 8. References

1. Google for Developers. *MedASR | Health AI Developer Foundations* [EB/OL]. Updated 2026-01-26. [https://developers.google.com/health-ai-developer-foundations/medasr](https://developers.google.com/health-ai-developer-foundations/medasr), accessed 2026-12-22.
2. Google for Developers. *MedASR Model Card* [EB/OL]. [https://developers.google.com/health-ai-developer-foundations/medasr/model-card](https://developers.google.com/health-ai-developer-foundations/medasr/model-card), accessed 2026-12-22.
3. Google Research. *Next generation medical image interpretation with MedGemma 1.5 and medical speech to text with MedASR* [EB/OL]. [https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/](https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/), accessed 2026-12-22.
4. Google. *google/medasr* Model Card [EB/OL]. Hugging Face. [https://huggingface.co/google/medasr](https://huggingface.co/google/medasr), accessed 2026-12-22.
5. ManySpeech Docs. *MedAsr Series* [EB/OL]. Internal path: `/models/asr/medasr`, accessed 2026-12-22.

> Note: The official specifications, WER figures and licensing information come from Google's HAI-DEF pages/model card and the Google Research blog; ManySpeech's export forms, capability boundaries and commands come from the site documentation. Actual performance of medical models depends heavily on data distribution and usage workflow; this article does not constitute medical or legal advice.


---

## v1.0/en/blog/post-009.md

# Moonshine: No 30-Second Padding — How On-Device ASR Spends Every Millisecond on Speech

## 1. Project Background: From Useful Sensors to Moonshine AI

Moonshine was first released publicly in October 2024 by the team at **Useful Sensors** (now **Moonshine AI**), in a paper titled *Moonshine: Speech Recognition for Live Transcription and Voice Commands* ([arXiv:2410.15608](https://arxiv.org/abs/2410.15608)). It targets not cloud-scale model leaderboards but **live transcription and voice commands**: text should appear as soon as the user starts speaking, and the model must be small enough to run on phones, single-board computers, and other on-device hardware.

The `moonshine-tiny` / `moonshine-base` ONNX series in the ManySpeech model library is how many developers first encounter Moonshine. But first, get the timeline straight: **the tiny/base entries in the ManySpeech tables are ONNX exports of the early non-streaming architecture and multilingual community conversions; by 2026 the official repository had evolved into Moonshine Voice, adding an independent streaming family and more languages.** The two are related by lineage, but they are not the same checkpoints, and the streaming capabilities of the newer version cannot automatically be attributed to the older ONNX models.

## 2. The Original Moonshine Design: Why “Not Padding with Zeros” Can Be Faster

A classic engineering practice in Whisper is to pad with zeros or trim all input audio (including very short clips) to 30 seconds before feeding it uniformly into the Encoder. This simplifies batching but introduces waste: if the user says only a 2-second “Turn on the light,” the remaining 28 seconds of silence or padding still take part in a large amount of computation. For real-time voice commands, the overhead of this fixed window is especially pronounced.

Moonshine's approach was designed around this pain point:

1. **Encoder-Decoder Transformer architecture**: retains the sequence modeling capability of Transformers;
2. **Uses Rotary Position Embeddings (RoPE)**: replaces conventional absolute position encoding and is better suited to variable-length input;
3. **Trains on speech segments of different lengths, without zero padding**: lets the model genuinely learn that “short audio is a short sequence.”

The official paper reports that when transcribing 10 seconds of speech, Moonshine Tiny can reduce computation by about **5×** compared with OpenAI Whisper tiny-en, while not increasing the word error rate (WER) on standard evaluation sets. This is a paper result with a specific comparison baseline and should not be extrapolated to “5× faster on any audio or any hardware.”

According to the current official Moonshine Voice model table, the original non-streaming models are:

| Model | Parameters | Language | WER (Open ASR Leaderboard average, English) | License |
| :--- | :--- | :--- | :--- | :--- |
| Moonshine Tiny | 26M | English | 12.66% | MIT |
| Moonshine Base | 58M | English | 10.07% | MIT |

These two numbers come from the current official documentation and are useful for illustrating the accuracy/scale trade-off from Tiny to Base; they do not constitute a blanket guarantee for other languages or for ManySpeech INT8 exports. In the same year the team also published *Flavors of Moonshine*, training dedicated ~27M Tiny models for multiple low-resource languages, which shows that “specializing small models by language” is also one of the team's directions.

## 3. Moonshine Voice in 2026: From “Small Non-Streaming Models” to a Streaming Toolkit

As of December 2026, the main project in the official repository has become **Moonshine Voice**: a local speech toolkit spanning Python, JavaScript/WASM, iOS, Android, macOS, Linux, Windows, and Raspberry Pi, aimed at real-time voice agents and voice interfaces.

According to the official “Available Models” documentation, the current model table differs substantially from the early models in the ManySpeech table:

- **Streaming family**: Tiny Streaming 34M, Small Streaming 123M, Medium Streaming 245M;
- Beyond English, streaming or multilingual checkpoints are also offered for Spanish, German, Japanese, Chinese (Mandarin), Vietnamese, Tagalog, Arabic, and others;
- **The default license is MIT**, but the official documentation also states clearly: **older non-streaming models for languages other than English** remain under the non-commercial Moonshine Community License. The official recommendation is to prefer the streaming checkpoint when a newer streaming version exists.
- In the official streaming model table, Medium Streaming (245M) has an English average WER of 6.65%, Small Streaming 7.84%, and Tiny Streaming 12.00%. These figures are averages over eight English datasets for the current 2026-version models and cannot be directly mixed with those of the earlier Tiny/Base models.

What this means for ManySpeech users: **do not apply the metrics, languages, or licenses of the 2026 official streaming models to the site's older `moonshine-tiny-…` / `moonshine-base-…` files.** The ManySpeech documentation currently lists tiny/base ONNX models, with language coverage including English as well as zh, vi, uk, ko, ja, ar, fr, and others; this does not correspond one-to-one with the language mix in the current official model table, and some multilingual conversions may come from community fine-tuning or older Community weights.

## 4. Licensing Requires Special Care: MIT Does Not Cover All Older Weights

This is the most easily misread point about the Moonshine family. The official 2026 documentation is explicit:

- New streaming models, older English models, and others are **MIT** by default;
- Older non-streaming models for languages other than English (for example, older Chinese, Japanese, Korean, and Vietnamese models) remain bound by the **Moonshine Community License**, which the official documentation marks as **non-commercial**;
- For certain languages (such as Korean and Ukrainian), before streaming replacements appeared, the default still pointed to the older non-streaming Community models.

Therefore, if you plan to use ManySpeech's `moonshine-base-zh-onnx` or `moonshine-tiny-ja-onnx` in a commercial product, you cannot simply go ahead because the GitHub front page says MIT. You must check **the license tag on that specific converted model page, the upstream checkpoint source, and the version**; if necessary, use only the official English MIT models, or confirm commercial licensing with the model publisher. This article does not constitute legal advice.

## 5. Using Moonshine with ManySpeech

Moonshine models in the ManySpeech documentation are consistently labeled as:

- **Non-streaming**;
- Punctuation supported;
- Timestamps not supported;
- Tiny / Base FP32 and INT8 versions, plus language versions for en, zh, vi, uk, ko, ja, ar, fr, and others.

Common command examples:

```bash
# Short English voice clip: Tiny INT8 for quickly validating low-resource scenarios
manyspeech asr -t offline -i file -f "voice_command_en.wav" \
  --model moonshine-tiny-int8-onnx

# Short Chinese audio: community-converted Base Chinese INT8 variant
manyspeech asr -t offline -i file -f "short_zh.wav" \
  --model moonshine-base-zh-int8-onnx
```

If the audio is relatively long, it is advisable to segment it into speech segments with ManySpeech's VAD first; Moonshine's strength is short speech and low on-device latency, not “swallowing hours of recordings in one pass.” The ManySpeech model table does not mark timestamp capability for these Moonshine models, so do not expect it to directly produce word-level or sentence-level SRT; for subtitles, you need to map the VAD segment results onto a timeline separately and verify boundary quality.

## 6. Suitable Scenarios and Boundaries

**Best suited for:**

- On-device voice commands and short-utterance recognition after wake-word detection;
- Offline transcription prototypes on low-compute devices, especially in memory/storage-constrained environments;
- Local validation of lightweight English real-time transcription (but use the latest official streaming runtime for a genuine low-latency evaluation);
- Serving as a baseline for on-device ASR when comparing the accuracy and resource cost of Tiny versus Base.

**Use with caution:**

- **True microphone-driven streaming output**: ManySpeech's Moonshine ONNX tables are non-streaming; the official 2026 Moonshine Streaming is a separate new model and runtime, and the two should not be confused;
- **Commercial use of older non-English models**: confirm the Community License and the terms of the converted version first;
- **Native timestamps, long audio, or very high accuracy**: prefer Paraformer timestamp, Whisper, Parakeet, etc.;
- **Support for 50+ languages**: Moonshine is not currently the broadest option; Whisper or Fun-ASR/Cohere are better fits.

## 7. Open Source Channels and Licenses

| Resource | Link |
| :--- | :--- |
| Moonshine official GitHub | [github.com/moonshine-ai/moonshine](https://github.com/moonshine-ai/moonshine) |
| Moonshine Voice documentation | [moonshine-voice.readthedocs.io](https://moonshine-voice.readthedocs.io/en/latest/) |
| Available models and licenses | [Available Models](https://moonshine-voice.readthedocs.io/en/latest/models/available-models/) |
| Original paper | [arXiv:2410.15608](https://arxiv.org/abs/2410.15608) |
| ManySpeech Moonshine model table | [moonshine series](/models/asr/moonshine) |

## 8. References

1. Jeffries N, King E, Kudlur M, et al. *Moonshine: Speech Recognition for Live Transcription and Voice Commands*[EB/OL]. arXiv:2410.15608, 2024. [https://arxiv.org/abs/2410.15608](https://arxiv.org/abs/2410.15608).
2. Moonshine AI. *Moonshine Voice — Models: Available Models*[EB/OL]. [https://moonshine-voice.readthedocs.io/en/latest/models/available-models/](https://moonshine-voice.readthedocs.io/en/latest/models/available-models/), accessed December 22, 2026.
3. Moonshine AI. *moonshine* GitHub README[EB/OL]. [https://github.com/moonshine-ai/moonshine](https://github.com/moonshine-ai/moonshine), accessed December 22, 2026.
4. ManySpeech Documentation. *moonshine series*[EB/OL]. Site path: `/models/asr/moonshine`, accessed December 22, 2026.

> Note: The model architecture, paper results, current streaming model parameters, and licenses come from Moonshine's official paper and documentation; the model names and capability tables for the older ManySpeech tiny/base ONNX models come from this site's documentation. The official 2026 streaming models and the versions currently exported by ManySpeech are not the same set of checkpoints; do not mix their metrics or licenses.


---

## v1.0/en/blog/post-010.md

# Parakeet-TDT: NVIDIA's 0.6B High-Throughput Speech Recognition Family — How It Achieves Both Speed and Accuracy

## 1. Project Background: A Speech Model Line from NVIDIA NeMo

**Parakeet** is a series of automatic speech recognition models from the NVIDIA NeMo team, covering English, multiple languages, and different parameter sizes. Together with the Canary series, it is one of the model families NVIDIA highlights in its open-source speech models and in Riva/NIM services. In June 2025, NVIDIA's technical blog reported that Parakeet TDT 0.6B v2 topped the Hugging Face Open ASR Leaderboard with **6.05% average WER** and **3386.02 RTFx**; in August of the same year, it released v3, supporting 25 European languages.

ManySpeech provides ONNX conversions of these models; the current table includes:

- `parakeet-tdt-0.6b-v2-en-onnx` and its INT8 version: English, 0.6B;
- `parakeet-tdt-0.6b-v3-multilingual-onnx` and its INT8 version: 25 European languages, 0.6B;
- `parakeet-tdt_ctc-110m-en-onnx` and its INT8 version: English, an approximately 110M TDT-CTC hybrid model;
- `parakeet-tdt_ctc-0.6b-ja-onnx` and its INT8 version: Japanese, a 0.6B hybrid model.

This shows that Parakeet in ManySpeech is not a single model but three product lines — “high-accuracy English, multilingual, and very high throughput.” Below, we take **TDT 0.6B v2 / v3**, the models with the most complete official documentation, as the main thread, and then add the other variants in ManySpeech.

## 2. Architecture: FastConformer + TDT — Why It Is Both Fast and Accurate

### 2.1 The FastConformer Encoder

Parakeet v2 / v3 use a **FastConformer encoder + TDT (Token-and-Duration Transducer) decoder**. FastConformer is an efficient redesign of Conformer, introduced by NVIDIA in the paper *Fast Conformer with Linearly Scalable Attention for Efficient Speech Recognition*, focused on more efficient downsampling and attention designs that reduce the computational cost of encoding long audio. For users, the intuitive result is that long recordings can be processed at higher throughput on the same hardware.

### 2.2 TDT: Predicting Not Only the “Next Word” but Also “How Long It Lasts”

A conventional Transducer predicts a token or a blank at each step; TDT instead models the output as a joint **token + duration** prediction: each prediction not only tells the model “what the next token is,” but also predicts how many time frames that token occupies. Following the idea of NVIDIA's TDT paper, this can skip a large number of blank predictions, thereby reducing decoding steps and increasing inference speed.

This is also why the ManySpeech documentation calls v2/v3 “non-streaming” models: they are aimed primarily at high-accuracy, high-throughput recognition of complete audio rather than streaming microphone captions. That said, ManySpeech can orchestrate long audio through VAD/chunk segmentation, and the actual segmentation approach will change latency and boundary quality.

## 3. v2 and v3: The English Flagship and the 25-Language Expansion

| Item | Parakeet-TDT 0.6B v2 | Parakeet-TDT 0.6B v3 |
| :--- | :--- | :--- |
| Parameters | ~600M | ~600M |
| Languages | English | 25 European languages, with automatic language detection |
| Punctuation and casing | Supported | Supported |
| Timestamps | Word-level / character-level / segment-level (official) | Word-level and segment-level (official model card) |
| Long audio | Official: full attention can process segments of up to about 24 minutes in a single pass | Official card: up to 24 minutes with full attention on A100 80GB; up to 3 hours with local attention |
| License | NVIDIA Community Model License (current NIM card; the earlier Hugging Face card listed CC-BY-4.0) | NVIDIA Open Model License |
| Release | May 2025 | August 14, 2025 |

v3's 25 languages are: Bulgarian, Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, German, Greek, Hungarian, Italian, Latvian, Lithuanian, Maltese, Polish, Portuguese, Romanian, Slovak, Slovenian, Spanish, Swedish, Russian, and Ukrainian. **Note: these 25 do not include Chinese, Japanese, or Korean.** The Japanese 0.6B hybrid model listed separately by ManySpeech is an independent entry, and the multilingual description of v3 does not apply to it.

v3's official model card also gives an important account of the training data: it is based on the **Granary** multilingual corpus, combined with NeMo ASR Set 3.0 human-transcribed data; training used about 660K hours of Granary pseudo-labeled data and 10K hours of human-transcribed data, followed by second-stage fine-tuning on about 7,500 hours of high-quality human-transcribed data. This data allows v3 not only to recognize English but also to automatically detect major European languages, without needing to explicitly tell it at inference time whether the speech is German or French.

## 4. How to Read the Official Benchmarks

### 4.1 v2: 6.05% WER, 3386.02 RTFx

NVIDIA's June 2025 technical blog explicitly states:

- Parakeet TDT 0.6B v2 has an average WER of **6.05%** on the Hugging Face Open ASR Leaderboard;
- Its throughput metric RTFx is **3386.02**, accompanied by the marketing claim of being “50× faster than alternatives”;
- The official announcement also highlights capabilities such as word-level timestamps, song-to-lyrics transcription, and punctuation.

These metrics were obtained on specific evaluation sets and with NVIDIA's hardware/software stack. RTFx is especially affected by batch size, GPU, decoding implementation, and runtime, and **cannot be scaled proportionally into a speedup figure for your laptop CPU**. For the ManySpeech ONNX CPU version, it is better to focus on actual latency and memory rather than directly applying the 3386 figure.

### 4.2 v3: 6.34% on the Multilingual Leaderboard, but Wide Variation Across Languages

v3's official model card reports an average WER of **6.34%** on the English subset of the Hugging Face Open ASR Leaderboard; on the multilingual Fleurs, MLS, and CoVoST evaluations, average WER is **11.97%, 7.83%, and 11.98%**, respectively. Differences across languages are pronounced: German is 5.04% on Fleurs, while Latvian is 22.84%. When selecting a model for a product, you therefore cannot look only at the overall average; you must check the official per-language breakdown for your target languages, or run local evaluations directly.

## 5. Using Parakeet with ManySpeech

ManySpeech's Parakeet models are all offline recognition; the table marks v2/v3 as supporting punctuation and timestamps, and the INT8 versions are smaller and faster. Common commands:

```bash
# Long English audio / high-accuracy baseline: v2 INT8
manyspeech asr -t offline -i file -f "english_podcast.wav" --format srt \
  --model parakeet-tdt-0.6b-v2-en-int8-onnx

# European multilingual: v3 INT8; the model table lists automatic language ID
manyspeech asr -t offline -i file -f "european_meeting.wav" --format json \
  --model parakeet-tdt-0.6b-v3-multilingual-int8-onnx

# Tighter-resource English scenarios: try the 110M hybrid model
manyspeech asr -t offline -i file -f "english_notes.wav" \
  --model parakeet-tdt_ctc-110m-en-int8-onnx
```

In ManySpeech, `--format srt` / `json` can produce output with timing information; however, whether the subtitles are usable in the end still depends on your audio and the timestamp granularity. For long meetings, ManySpeech's default VAD slices the audio first and then hands it to Parakeet; `-m chunk` can also perform chunked processing. If you need to reproduce the official local-attention capability of “processing a 2-hour recording in one pass,” verify whether the current ManySpeech ONNX export supports the corresponding long-context settings; you cannot rely on the official NeMo model card alone.

## 6. Model Selection and Deployment Advice

**Scenarios where Parakeet is preferred:**

- **High-throughput offline English transcription**: podcasts, interviews, meetings, subtitle production;
- **European multilingual meetings**: where automatic language detection, punctuation, and casing are needed, and the languages are mainly French, German, Spanish, Italian, Russian, Ukrainian, etc.;
- **Batch production on GPUs**: NVIDIA's official stack has a clear throughput advantage; NeMo / Riva can be used as needed;
- **ONNX inference on CPUs/edge devices**: ManySpeech's INT8/FP32 exports provide a low-barrier path, but you should re-measure RTF and memory on your hardware.

**Points to note:**

- **Chinese, Japanese, and Korean are not among v3's 25 languages.** For Chinese scenarios see Fun-ASR, Paraformer, FireRedASR, etc.; for Japanese you can separately evaluate ManySpeech's `parakeet-tdt_ctc-0.6b-ja`, but do not confuse it with v3;
- **Licenses differ by version and distribution channel**: the current NVIDIA NIM cards list v2 under the NVIDIA Community Model License and v3 under the NVIDIA Open Model License, while the official Hugging Face cards for the 110M English and 0.6B Japanese hybrids state CC-BY-4.0. The earlier v2 Hugging Face card had listed CC-BY-4.0, and older ManySpeech summary tables described the hybrids as Apache 2.0. Always rely on the official model card that matches the version you actually download and on its ModelScope model page;
- **Punctuation and timestamp capability is not the same as output format**: ManySpeech's `--format` must be read together with model capabilities; for example, if a model has no native timestamps, SRT output may rely on segmentation rather than native alignment;
- **Long-audio GPU memory/RAM**: the official “24 minutes / 3 hours” figures are tested limits for the model on specified GPUs and attention modes, not the default capability of ManySpeech CPU ONNX.

## 7. Resources and Licenses

| Resource | Link |
| :--- | :--- |
| NVIDIA technical blog (v2 release and leaderboard) | [NVIDIA Speech AI Models Deliver Industry-Leading Accuracy and Performance](https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/) |
| Official Parakeet TDT 0.6B v3 model card | [build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard) |
| Official Parakeet TDT 0.6B v2 model card | [build.nvidia.com/nvidia/parakeet-tdt-0_6b-v2/modelcard](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b-v2/modelcard) |
| NVIDIA NeMo open-source repository | [github.com/NVIDIA/NeMo](https://github.com/NVIDIA/NeMo) |
| ManySpeech Parakeet model table | [Parakeet series](/models/asr/parakeet) |

## 8. References

1. Margolin A, Motamedi M, Koluguri N R. *NVIDIA Speech AI Models Deliver Industry-Leading Accuracy and Performance*[EB/OL]. NVIDIA Technical Blog, 2025-06-04. [https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/](https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/), accessed December 22, 2026.
2. NVIDIA. *Model Card: parakeet-tdt-0.6b-v3*[EB/OL]. [https://build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard), accessed December 22, 2026.
3. NVIDIA. *Parakeet TDT 0.6B v2*[EB/OL]. Hugging Face. [https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2), accessed December 22, 2026.
4. ManySpeech Documentation. *Parakeet series*[EB/OL]. Site path: `/models/asr/parakeet`, accessed December 22, 2026.

> Note: The parameter counts, languages, training data, licenses, and benchmark figures in this article come from NVIDIA's official technical blog and model cards; the ManySpeech export names, capability tables, and commands come from this site's documentation. NVIDIA's official model cards are updated frequently, especially regarding licensing and long-audio capabilities; the model card of the version you actually download should be taken as authoritative.


---

## v1.0/en/blog/post-011.md

# WeNet and U2++: How One Model Serves Both Streaming and Offline

## 1. Project Background: A Speech Recognition Toolkit Built for Production

**WeNet** is an end-to-end speech recognition toolkit maintained by the open-source WeNet community, with the tagline *Production First and Production Ready*. Its first paper, published at INTERSPEECH 2021, introduced the unified **U2 (Unified Two-pass)** framework and a built-in runtime; **WeNet 2.0** in 2022 added production capabilities such as U2++, n-gram/WFST decoding, contextual biasing, and unified IO.

Unlike many research projects that focus only on model architecture, WeNet placed “how to deploy into real products” at its core from day one: the training framework, unified streaming/non-streaming support, the C++ runtime, ONNX export, and later language models and hotword biasing are all built around production deployment. This is also why the ManySpeech model library chose its U2++ Conformer models for ONNX conversion.

The WeNet models currently included in ManySpeech are:

- U2++ Conformer models for AISHELL Chinese, WenetSpeech Chinese, and GigaSpeech English;
- **online / offline** exports of the main models above;
- an **INT8** version of WenetSpeech (one online and one offline).

These are the U2++ model assets WeNet released around 2021–2022, not the full set of latest models in the 2026 WeNet repository. Understanding this is important: **choosing WeNet in ManySpeech means choosing a mature, lightweight, classic unified streaming/non-streaming solution; it is not the only entry point for tracking WeNet's latest leaderboard results.**

## 2. U2 and U2++: Why “Bidirectional” Two-Pass Decoding Is Needed

### 2.1 Original U2: Shared Encoder, Two Decoding Modes

In conventional streaming ASR, models usually use only left-to-right attention, and causality limits their use of future context; offline models can use the full bidirectional context, often achieving better accuracy but not running in real time. The key points of U2 are:

- The Encoder is shared;
- In streaming mode, it uses **CTC prefix greedy decoding**, outputting chunk by chunk with low latency;
- In non-streaming mode, it uses an **Attention Decoder** to rescore the entire sequence, giving higher accuracy;
- The same model can switch between the two modes via a setting.

This solves a production pain point: in the past, one often had to maintain a streaming model and an offline model; now a single encoder can be used. Of course, streaming and offline ultimately use different decoders and therefore differ in performance and behavior; ManySpeech currently exports online and offline as two separate model files, rather than switching dynamically within a single ONNX file.

### 2.2 U2++: Adding a Right-to-Left Attention Decoder

The change in U2++ is to add a **right-to-left attention decoder** in addition to the existing left-to-right Attention Decoder. The paper explains that this can introduce future-context information into the shared Encoder and improve the quality of second-pass rescoring. The WeNet 2.0 paper reports that on multiple corpora, U2++ achieves up to about **10% relative recognition performance improvement** over the original WeNet.

WeNet 2.0 also added several decidedly “production” capabilities:

- **n-gram language model + WFST Decoder**: uses large-scale plain-text corpora for decoding, improving domain adaptability;
- **Unified contextual biasing**: quickly adapts using user context such as contacts and terminology glossaries;
- **Unified IO**: supports large-scale data training;
- **U2++ bidirectional decoding**: improves final rescoring accuracy.

These are the 2.0 updates presented in the paper and the official repository. Whether ManySpeech's ONNX models enable WFST, LM, or contextual biasing depends on the conversion implementation and the parameters exposed by the CLI; from the model table, ManySpeech currently mainly provides inference with the model itself, and one cannot infer that the ONNX version includes all the 2.0 components by default just because hotword/language model features exist.

## 3. Choosing Among WeNet Models in ManySpeech

The model table on the site is relatively simple:

| Language / Training Set | Streaming | Non-streaming |
| :--- | :--- | :--- |
| Chinese AISHELL | `wenet-u2pp-conformer-aishell-onnx-online-20210601` | `wenet-u2pp-conformer-aishell-onnx-offline-20210601` |
| Chinese WenetSpeech | `…-wenetspeech-onnx-online-20220506`, `…-wenetspeech-int8-onnx-online-20220506` | `…-wenetspeech-onnx-offline-20220506`, `…-wenetspeech-int8-onnx-offline-20220506` |
| English GigaSpeech | `wenet-u2pp-conformer-gigaspeech-onnx-online-20210728` | `wenet-u2pp-conformer-gigaspeech-onnx-offline-20210728` |

The selection principles are straightforward:

- **Real-time Mandarin input**: the online version of WenetSpeech or AISHELL; the former has more training data, but also a larger model and higher runtime cost, so measure latency with INT8 first;
- **Offline transcription of English recordings**: GigaSpeech offline;
- **Longer Chinese recordings**: WenetSpeech offline + default VAD + `-m chunk`;
- **Low-resource or quick trial**: the AISHELL model is smaller and may be well suited when the domain matches AISHELL's read-speech style; however, for accents, noise, and spontaneous conversation, do not assume it is as good as the WenetSpeech version.

The WeNet models in the ManySpeech table **do not natively output punctuation or timestamps**. In practice, the CLI's default PUNC model adds punctuation; for subtitles, note that there is no character-level alignment, and VAD or chunk boundaries must not be treated as precise subtitle timestamps.

## 4. Using WeNet with ManySpeech

```bash
# Chinese live microphone recognition: WenetSpeech U2++ online INT8
manyspeech asr -t online -i mic \
  --model wenet-u2pp-conformer-wenetspeech-int8-onnx-online-20220506

# Chinese long-form offline recognition: WenetSpeech U2++ offline INT8
manyspeech asr -t offline -i file -f "lecture_zh.wav" \
  --model wenet-u2pp-conformer-wenetspeech-int8-onnx-offline-20220506

# English file recognition: GigaSpeech U2++ offline
manyspeech asr -t offline -i file -f "talk_en.wav" \
  --model wenet-u2pp-conformer-gigaspeech-onnx-offline-20210728
```

On first use of a model specified by `--model`, ManySpeech downloads the corresponding model package from ModelScope and caches it. If you want to first verify whether U2++'s philosophy of “one model serving both modes” means one set of models can be used universally in ManySpeech, check whether the current CLI supports using the same ONNX file for both online and offline; based on the existing model table, the two modes are offered under separate model names, so we recommend selecting them separately as listed.

## 5. Where WeNet Stands Today: Who It Suits and Who It Doesn't

**Suits:**

- Those who need a **Chinese open-source ASR baseline developed domestically, with complete documentation and papers, and deployable offline**;
- Teaching and engineering prototypes for Chinese real-time subtitles, voice input, and long-audio transcription;
- Low-resource CPU deployment: U2++ Conformer models are moderate in size and pair well with INT8 for establishing performance baselines;
- Developers who want to understand unified two-pass architectures such as “streaming CTC + offline Attention rescoring.”

**Points to note:**

- **Not the 2026 model leaderboard**: ManySpeech's WeNet weights are relatively old; if accuracy requirements are high, compare newer models such as Fun-ASR, FireRedASR, and Paraformer as well;
- **No native timestamps**: the WeNet table does not list timestamp capability; fine-grained subtitles require an additional forced-alignment tool, or choosing a model that provides timestamps;
- **The official WeNet repository has expanded by 2026**: upstream now supports more models and deployment paths (model names such as `paraformer`, `firered`, and `whisper-large-v3` appear in the README), but this does not mean ManySpeech's WeNet series has been updated in the same way;
- **Check licenses model by model**: the WeNet repository is Apache 2.0, but pretrained models may each have their own sources and terms, and ModelScope converted versions must also be checked separately.

## 6. Open Source Channels and Papers

| Resource | Link |
| :--- | :--- |
| WeNet official GitHub | [github.com/wenet-e2e/wenet](https://github.com/wenet-e2e/wenet) |
| WeNet documentation | [wenet-e2e.github.io/wenet](https://wenet-e2e.github.io/wenet) |
| WeNet paper (Interspeech 2021) | [WeNet: Production Oriented Streaming and Non-streaming End-to-End Speech Recognition Toolkit](https://www.isca-archive.org/interspeech_2021/yao21_interspeech.pdf) |
| WeNet 2.0 paper | [arXiv:2203.15455](https://arxiv.org/abs/2203.15455) |
| ManySpeech WeNet model table | [WeNet series](/models/asr/wenet) |

The WeNet code repository uses Apache 2.0. The ManySpeech WeNet models on the site are community ONNX exports; for specific copyright and terms of use, please refer to the [ModelScope model page](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-int8-onnx-online-20220506).

## 7. References

1. Yao Z, Wu D, Wang X, et al. *WeNet: Production Oriented Streaming and Non-streaming End-to-End Speech Recognition Toolkit*[C]. Interspeech 2021. [https://www.isca-archive.org/interspeech_2021/yao21_interspeech.pdf](https://www.isca-archive.org/interspeech_2021/yao21_interspeech.pdf).
2. Zhang B, Wu D, Peng Z, et al. *WeNet 2.0: More Productive End-to-End Speech Recognition Toolkit*[EB/OL]. arXiv:2203.15455, 2022. [https://arxiv.org/abs/2203.15455](https://arxiv.org/abs/2203.15455).
3. WeNet open-source community. *WeNet* GitHub README[EB/OL]. [https://github.com/wenet-e2e/wenet](https://github.com/wenet-e2e/wenet), accessed December 22, 2026.
4. ManySpeech Documentation. *WeNet series*[EB/OL]. Site path: `/models/asr/wenet`, accessed December 22, 2026.

> Note: The architecture and paper conclusions of WeNet/U2++ come from the original papers and official repository; ManySpeech's model names, capability tables, and commands come from this site's model documentation. The WeNet models in ManySpeech are ONNX exports of specific historical versions and should not be conflated with the full set of upstream WeNet features in 2026.


---

## v1.0/en/blog/post-012.md

# Whisper and Distil-Whisper: Classic Baselines for Multilingual Recognition — How to Choose the Right ONNX Version

## 1. Project Background: A General Speech Model from Large-Scale Weak Supervision

**Whisper** is a family of general-purpose speech recognition models released by OpenAI in September 2022, in a paper titled *Robust Speech Recognition via Large-Scale Weak Supervision* ([arXiv:2212.04356](https://arxiv.org/abs/2212.04356)). Its core idea is to use the large amount of noisy audio–text pairs on the internet for **weakly supervised training**, scaling up to **680,000 hours** and thereby obtaining strong zero-shot generalization. The official model card shows that of this data, about 65% (438K hours) is English audio paired with English text, about 18% (126K hours) is non-English audio paired with English text, and the remaining about 17% (117K hours) is non-English audio paired with text in the corresponding language, covering 98 different languages.

Both the official code and model weights use the **MIT License**. This has made Whisper one of the default baselines for local transcription, subtitle tools, and multilingual prototypes over the past few years. ManySpeech also provides ONNX versions of Whisper, with additional `kv` caching, INT8 quantization, and several community fine-tuned variants.

## 2. Six Model Sizes and Two Key Branches

The official README lists the following model specifications:

| Size | Parameters (README) | English-only | Multilingual | Notes |
| :--- | :---: | :---: | :---: | :--- |
| `tiny` | 39 M | `tiny.en` | ✓ | Smallest and fastest; suited to low-resource settings or quick drafts |
| `base` | 74 M | `base.en` | ✓ | Slightly more stable than tiny; a common starting point for on-device use |
| `small` | 244 M | `small.en` | ✓ | A common trade-off between accuracy and speed |
| `medium` | 769 M | `medium.en` | ✓ | Higher accuracy; resource usage increases noticeably |
| `large` | 1550 M | — | ✓ | The original large multilingual model |
| `turbo` | Listed as 798M / 809M on different official pages | — | ✓ | An inference-optimized, accelerated variant of large-v3 |

A few common pitfalls:

1. **`.en` is not simply “a stronger English version”**: the official documentation says `.en` models are better on English-only tasks, especially tiny/base; but if you need mixed languages or non-English speech, you should use the multilingual sizes.
2. **`turbo` is not a translation model**: the official README explicitly states that turbo was not trained for translation, and even with `--task translate` it returns the original language; for non-English-to-English translation, use multilingual sizes such as `medium` / `large`.
3. **`large-v3` and `large-v2` are different**: the official model card records large-v2 released in December 2022, large-v3 in November 2023, and turbo in September 2024; the ManySpeech table lists separate ONNX files for v1, v2, and v3, so do not just write `whisper-large`.

## 3. Architecture and Training: Why Multiple Tasks Fit in One Model

The official README describes Whisper as a Transformer sequence-to-sequence (Encoder-Decoder) model trained jointly on several speech processing tasks: multilingual speech recognition, speech translation, spoken language identification, and voice activity detection. These tasks are expressed uniformly through special-token task specifiers, with the Decoder predicting a token sequence. The result is that Whisper can not only transcribe but also make judgments inside the model such as “what is the language,” “is this speech,” and “should this be translated into English.”

But “multi-task training” also brings boundaries in use. ManySpeech is currently a local speech recognition CLI that primarily exposes ASR transcription capability; do not assume that `manyspeech asr` already provides translation parameters or equally good translation output just because Whisper upstream supports translation. To use the translation task, verify separately based on the official openai-whisper or a corresponding ONNX inference script.

Another classic engineering detail of Whisper is its **30-second sliding window**: `transcribe()` splits the whole audio into 30-second windows and then autoregressively predicts the result for each window. This is also why it is slower than some non-autoregressive models and is relatively sensitive to long audio, silence, and cross-window context. ManySpeech mitigates these issues at the ONNX inference layer through optimizations such as VAD, chunking, and KV Cache, but the model architecture itself has not become a streaming real-time model.

## 4. Distil-Whisper: Distilling a Large Model into a Faster English Transcriber

**Distil-Whisper** is a distilled version proposed by the Hugging Face team; the official repository and paper are [github.com/huggingface/distil-whisper](https://github.com/huggingface/distil-whisper) and [arXiv:2311.00430](https://arxiv.org/abs/2311.00430). According to the official README, on English ASR it achieves:

- **About 6× faster** than the Whisper teacher model;
- About **49% smaller** model size;
- Word error rate within about **1%** of the teacher model on out-of-distribution data;
- Uses the **MIT** license.

Its training method is no mystery: it copies and freezes Whisper's Encoder, keeps only a Decoder initialized from the teacher model's first and last two layers, and then distills knowledge using large-scale pseudo-labels generated by the teacher model, with KL divergence and cross-entropy. The official report notes that training used about 22,000 hours of pseudo-labeled audio, with WER used to filter out segments the teacher model mis-transcribed or where it hallucinated.

An important boundary of Distil-Whisper is that it is **aimed only at English speech recognition**. The official README explicitly recommends that multilingual scenarios use OpenAI's Whisper Turbo rather than treating Distil-Whisper as a multilingual model. Entries such as `distil-whisper-large-v2-multi-hans-onnx` and `distil-whisper-small-cantonese-onnx-…` in the ManySpeech table are community fine-tuned/converted versions and cannot be directly equated with the capabilities and conclusions of the official English Distil-Whisper; before use, check their source, license, and target-language accuracy separately.

## 5. Choosing Within the Whisper Family in ManySpeech

The layout of the model table on the site is clear:

- **Tiny / Small / Medium**: each has a standard multilingual version, and some have English-only and INT8/KV optimized versions;
- **Large**: v1, v2, v3, v3-turbo, plus versions with Chinese fine-tuning identifiers (such as `…-zh-onnx`, `…-belle-20241016`);
- **Distil-Whisper**: English ONNX versions of small/medium/large-v2/large-v3, plus several community multilingual/Cantonese fine-tunes;
- The table also lists community versions such as Cantonese Whisper small/medium.

The following commands cover the three most common routes:

```bash
# 1) Lightweight multilingual draft: tiny with KV optimization
manyspeech asr -t offline -i file -f "voice_note_multilingual.wav" \
  --model whisper-tiny-onnx-kv

# 2) High-quality multilingual transcription + subtitles: large-v3
manyspeech asr -t offline -i file -f "interview_multilingual.wav" \
  --format srt --model whisper-large-v3-onnx

# 3) High-throughput offline English transcription: Distil-Whisper large-v3
manyspeech asr -t offline -i file -f "english_podcast.wav" \
  --format srt --model distil-whisper-large-v3-en-onnx
```

Whisper models in the ManySpeech documentation come with punctuation and timestamps by default and support SRT, VTT, and other output formats. The `kv` suffix denotes an inference-optimized export with KV Cache enabled, and `int8` denotes a quantized version; their actual speedup and memory footprint depend on the processor, thread count, and model size, so we recommend measuring RTF and output consistency separately with the same audio clip on your current machine.

## 6. Selection Advice and a Pitfall Checklist

**When to prefer Whisper:**

- When you need **broad multilingual coverage**, especially for low-resource languages, mixed-language audio, and zero-shot scenarios;
- When you need a mature timestamp and subtitle workflow and can accept offline/batch processing;
- When you want one model both to identify languages and transcribe, or to do translation research based on the official tasks;
- As a **general baseline** for multilingual projects, to then compare against specialized models such as Paraformer, Parakeet, Fun-ASR, and Cohere.

**When to choose Distil-Whisper:**

- When the target audio is **definitely English** and you care more about speed and VRAM/RAM;
- When you already have a Whisper pipeline and want an approximate drop-in replacement;
- If you care about the official distilled versions, prefer model names explicitly listed upstream such as `distil-large-v3` / `distil-small.en`; evaluate the community-modified versions in ManySpeech separately.

**Always check before deployment:**

- **Hallucination is an officially acknowledged limitation**: the Whisper model card notes that weakly supervised training can generate text that was not actually spoken in the audio, and the sequence-to-sequence structure is prone to repetition, which may be worse on low-resource languages, silence, and noise. ManySpeech's default VAD and chunking help mitigate this, but they cannot replace spot checks.
- **Language performance varies widely**: the official model card states that about 10 languages have strong ASR results, and that low-resource languages degrade noticeably; do not assume all languages are equally usable just because “98/99 languages are supported.”
- **Look at the converted version for licensing**: OpenAI's original weights and the official Distil-Whisper are MIT; ManySpeech's community fine-tunes (Cantonese, Belle, multilingual Distil, etc.) may come from third parties, and weight licenses and sources need to be verified one by one.
- **Do not use turbo for translation**: the official README explicitly restricts this; if you need translation, use medium/large and confirm that your inference tool actually exposes the task.

## 7. Resources and Licenses

| Resource | Link |
| :--- | :--- |
| Whisper official GitHub | [github.com/openai/whisper](https://github.com/openai/whisper) |
| Whisper official model card | [model-card.md](https://github.com/openai/whisper/blob/main/model-card.md) |
| Whisper paper | [arXiv:2212.04356](https://arxiv.org/abs/2212.04356) |
| Distil-Whisper official repository | [github.com/huggingface/distil-whisper](https://github.com/huggingface/distil-whisper) |
| Distil-Whisper paper | [arXiv:2311.00430](https://arxiv.org/abs/2311.00430) |
| ManySpeech Whisper model table | [Whisper series](/models/asr/whisper) |

## 8. References

1. Radford A, Kim J W, Xu T, et al. *Robust Speech Recognition via Large-Scale Weak Supervision*[EB/OL]. arXiv:2212.04356, 2022. [https://arxiv.org/abs/2212.04356](https://arxiv.org/abs/2212.04356).
2. OpenAI. *Whisper* GitHub README and Model Card[EB/OL]. [https://github.com/openai/whisper](https://github.com/openai/whisper), [model-card.md](https://github.com/openai/whisper/blob/main/model-card.md), accessed December 22, 2026.
3. Gandhi S, von Platen P, Rush A M. *Distil-Whisper: Robust Knowledge Distillation via Large-Scale Pseudo Labelling*[EB/OL]. arXiv:2311.00430, 2023. [https://arxiv.org/abs/2311.00430](https://arxiv.org/abs/2311.00430).
4. Hugging Face. *Distil-Whisper* GitHub README[EB/OL]. [https://github.com/huggingface/distil-whisper](https://github.com/huggingface/distil-whisper), accessed December 22, 2026.
5. ManySpeech Documentation. *Whisper series*[EB/OL]. Site path: `/models/asr/whisper`, accessed December 22, 2026.

> Note: The parameter counts, training data, paper results, task restrictions, and licenses for Whisper and Distil-Whisper come from the official OpenAI / Hugging Face READMEs, Model Cards, and papers; the ManySpeech ONNX names, KV/INT8 versions, community fine-tunes, and capability tables come from this site's documentation. The official README and Model Card differ slightly in how they state turbo's parameter count; both figures are noted side by side in this article.


---

## v1.0/en/blog/index.mdx

---
title: All Blogs
pageType: custom
---
import BlogList from '../../../../components/BlogList';

<BlogList />


---

