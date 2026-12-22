# WeNet and U2++: How One Model Serves Both Streaming and Offline

## 1. Project Background: A Speech Recognition Toolkit Built for Production

**WeNet** is an end-to-end speech recognition toolkit maintained by the open-source WeNet community, with the tagline _Production First and Production Ready_. Its first paper, published at INTERSPEECH 2021, introduced the unified **U2 (Unified Two-pass)** framework and a built-in runtime; **WeNet 2.0** in 2022 added production capabilities such as U2++, n-gram/WFST decoding, contextual biasing, and unified IO.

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

| Language / Training Set | Streaming                                                                       | Non-streaming                                                                     |
| :---------------------- | :------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------- |
| Chinese AISHELL         | `wenet-u2pp-conformer-aishell-onnx-online-20210601`                             | `wenet-u2pp-conformer-aishell-onnx-offline-20210601`                              |
| Chinese WenetSpeech     | `…-wenetspeech-onnx-online-20220506`, `…-wenetspeech-int8-onnx-online-20220506` | `…-wenetspeech-onnx-offline-20220506`, `…-wenetspeech-int8-onnx-offline-20220506` |
| English GigaSpeech      | `wenet-u2pp-conformer-gigaspeech-onnx-online-20210728`                          | `wenet-u2pp-conformer-gigaspeech-onnx-offline-20210728`                           |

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

| Resource                       | Link                                                                                                                                                                |
| :----------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| WeNet official GitHub          | [github.com/wenet-e2e/wenet](https://github.com/wenet-e2e/wenet)                                                                                                    |
| WeNet documentation            | [wenet-e2e.github.io/wenet](https://wenet-e2e.github.io/wenet)                                                                                                      |
| WeNet paper (Interspeech 2021) | [WeNet: Production Oriented Streaming and Non-streaming End-to-End Speech Recognition Toolkit](https://www.isca-archive.org/interspeech_2021/yao21_interspeech.pdf) |
| WeNet 2.0 paper                | [arXiv:2203.15455](https://arxiv.org/abs/2203.15455)                                                                                                                |
| ManySpeech WeNet model table   | [WeNet series](/manyspeech/en/models/asr/wenet.md)                                                                                                                  |

The WeNet code repository uses Apache 2.0. The ManySpeech WeNet models on the site are community ONNX exports; for specific copyright and terms of use, please refer to the [ModelScope model page](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-int8-onnx-online-20220506).

## 7. References

1. Yao Z, Wu D, Wang X, et al. _WeNet: Production Oriented Streaming and Non-streaming End-to-End Speech Recognition Toolkit_\[C]. Interspeech 2021. [https://www.isca-archive.org/interspeech\_2021/yao21\_interspeech.pdf](https://www.isca-archive.org/interspeech_2021/yao21_interspeech.pdf).
2. Zhang B, Wu D, Peng Z, et al. _WeNet 2.0: More Productive End-to-End Speech Recognition Toolkit_\[EB/OL]. arXiv:2203.15455, 2022. [https://arxiv.org/abs/2203.15455](https://arxiv.org/abs/2203.15455).
3. WeNet open-source community. _WeNet_ GitHub README\[EB/OL]. [https://github.com/wenet-e2e/wenet](https://github.com/wenet-e2e/wenet), accessed December 22, 2026.
4. ManySpeech Documentation. _WeNet series_\[EB/OL]. Site path: `/models/asr/wenet`, accessed December 22, 2026.

> Note: The architecture and paper conclusions of WeNet/U2++ come from the original papers and official repository; ManySpeech's model names, capability tables, and commands come from this site's model documentation. The WeNet models in ManySpeech are ONNX exports of specific historical versions and should not be conflated with the full set of upstream WeNet features in 2026.
