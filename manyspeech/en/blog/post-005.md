# Dolphin: 0.1B/0.4B Multilingual Speech Recognition Models for Eastern Languages

## 1. Project Background & Research Team

Dolphin is a multilingual, multi-task speech recognition model jointly developed by **Dataocean AI and Tsinghua University**. Its technical report was released on **March 26, 2025** ([arXiv:2503.20212](https://arxiv.org/abs/2503.20212)). Rather than being a generic Whisper clone aimed at a single language, it focuses its research on the **40 Eastern languages** of East Asia, South Asia, Southeast Asia and the Middle East, while also covering **22 Chinese dialects**.

The official repository explicitly releases the code and model weights under the **Apache 2.0** license. By May 2026, upstream had also released the Dolphin-CN-Dialect series, adding base and small models for Chinese dialects along with streaming, prompt and other variants. One distinction matters here: **the current ManySpeech model table includes the two multilingual ONNX series, base and small, from DolphinAsr**; whether the newly added upstream dialect, streaming or hotword variants already have corresponding ONNX exports should be checked against the ManySpeech model pages.

## 2. Model Overview & Capability Boundaries

According to the official README and paper, Dolphin has the following main specifications:

| Item                          | Official Public Information                                                                            |
| :---------------------------- | :----------------------------------------------------------------------------------------------------- |
| Developer                     | Dataocean AI, Tsinghua University                                                                      |
| Language coverage             | 40 Eastern languages, plus 22 Chinese dialects                                                         |
| Public general-purpose models | base: 0.1B parameters; small: 0.4B parameters                                                          |
| Training data                 | Over 210,000 hours, combining DataoceanAI proprietary data and open-source datasets                    |
| Tasks                         | Speech recognition, voice activity detection (VAD), speech segmentation, language identification (LID) |
| License                       | Apache 2.0                                                                                             |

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

| Resource                             | Link                                                                                                              |
| :----------------------------------- | :---------------------------------------------------------------------------------------------------------------- |
| Dolphin official GitHub              | [github.com/DataoceanAI/Dolphin](https://github.com/DataoceanAI/Dolphin)                                          |
| Technical report                     | [arXiv:2503.20212](https://arxiv.org/abs/2503.20212)                                                              |
| ManySpeech ONNX model page (example) | [manyeyes/DolphinAsr-base-int8-onnx-opt](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-int8-onnx-opt) |
| ManySpeech offline model list        | [DolphinAsr series](/manyspeech/en/models/asr/dolphin.md)                                                         |

The upstream code and model weights are Apache 2.0; ManySpeech's ONNX conversions are community-exported artifacts. For specific model files, quantization methods and redistribution terms, refer to the ModelScope model pages, and do not treat them as an official release from the upstream repository.

## 8. References

1. DataoceanAI, Tsinghua University. _Dolphin_ GitHub README \[EB/OL]. [https://github.com/DataoceanAI/Dolphin](https://github.com/DataoceanAI/Dolphin), accessed 2026-12-22.
2. Meng Y, Li J, Lin G, et al. _Dolphin: A Large-Scale Automatic Speech Recognition Model for Eastern Languages_ \[EB/OL]. arXiv:2503.20212, 2025-03-26. [https://arxiv.org/abs/2503.20212](https://arxiv.org/abs/2503.20212).
3. ManySpeech Docs. _DolphinAsr Series_ \[EB/OL]. Internal path: `/models/asr/dolphin`, accessed 2026-12-22.
4. ManySpeech Docs. _Model Selection Guide and ASR Model Table_ \[EB/OL]. Internal path: `/cli/models/selection-guide/`, accessed 2026-12-22.

> Note: The official model specifications, language coverage, data scale and licensing discussed in this article come from the upstream README and paper; ManySpeech's ONNX names, quantization/optimization suffixes and commands come from the site's model tables and CLI documentation. Upstream capabilities and the site's exports are not always in sync; before actual use, refer to the corresponding model page and the current version's `manyspeech asr --help`.
