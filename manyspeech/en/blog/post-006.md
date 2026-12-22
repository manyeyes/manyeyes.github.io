# The FunASR Family: How Paraformer and SenseVoice Put Speed, Timestamps and Rich Text in One Selection Table

## 1. Project Background & Research Team

**FunASR** is a foundational end-to-end speech recognition toolkit open-sourced and continuously maintained by the Speech Lab at Alibaba DAMO Academy. According to the official repository, it goes beyond speech recognition, also providing VAD, punctuation restoration, language models, speaker verification, speaker diarization and multi-speaker ASR, with the goal of connecting academic research and industrial applications. Its representative model, **Paraformer-large**, is an industrial-grade non-autoregressive end-to-end speech recognition model whose paper was published at INTERSPEECH 2022.

**SenseVoice**, in turn, belongs to the **FunAudioLLM** model family; its paper is titled _FunAudioLLM: Voice Understanding and Generation Foundation Models for Natural Interaction Between Humans and LLMs_ ([arXiv:2407.04051](https://arxiv.org/abs/2407.04051)). The currently public checkpoint is **SenseVoiceSmall**, and the official repository has moved to QwenAudio/SenseVoice. ManySpeech groups it with the other FunASR models on the "FunASR Series" page to make selection by ONNX filename easy. This article follows the same site grouping, but distinguishes the two upstream teams, papers and license terms.

## 2. Which Models Are Actually in the Family

Newcomers most easily mistake "FunASR" for the name of a single model. In fact, it is more like a toolbox plus a collection of models. In ManySpeech's model table, the directly related categories are:

| Category                        | Representative Model               | Official Public Positioning                                                                                                                                            | Common Forms in ManySpeech                                            |
| :------------------------------ | :--------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------- |
| Paraformer                      | Paraformer-large                   | 220M parameters, non-streaming/streaming, strong in Chinese and English; the official repository cites training on 60,000 hours of Chinese and 50,000 hours of English | `paraformer-large-zh-en-…-offline`, `…-online`, some with `timestamp` |
| Multilingual/dialect Paraformer | zh / yue / en multilingual version | Community-trained version for mixed Chinese, Cantonese and English scenarios                                                                                           | `paraformer-large-zh-yue-en-…` series                                 |
| SeACo-Paraformer                | `paraformer-seaco-large-zh-…`      | Hotword-customizable model for Chinese; decouples the hotword module from ASR and boosts through posterior probability fusion                                          | `paraformer-seaco-large-zh-timestamp-onnx-offline`                    |
| SenseVoice                      | SenseVoiceSmall                    | Non-autoregressive, multilingual, with rich-text output capabilities such as emotion and audio events                                                                  | `sensevoice-small-onnx`, `sensevoice-small-int8-onnx`, etc.           |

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

| Your Primary Goal                                         | Look First At                                      | Notes                                                                                                         |
| :-------------------------------------------------------- | :------------------------------------------------- | :------------------------------------------------------------------------------------------------------------ |
| Chinese/English offline transcription + native timestamps | `paraformer-large-zh-en-timestamp-onnx-offline`    | Marked non-streaming in the model table; outputs timestamps, suitable for subtitles and paragraph positioning |
| Low-latency microphone input                              | `paraformer-large-zh-en-onnx-online`               | Streaming accuracy usually differs from offline; 2pass refinement can be used for important content           |
| Chinese hotwords/proper names                             | `paraformer-seaco-large-zh-timestamp-onnx-offline` | Hotword capability comes from SeACo; refer to the current CLI help for specific hotword parameters            |
| Mixed Chinese/Cantonese/English                           | `paraformer-large-zh-yue-en-…`                     | Note the naming and provenance of the 2024 community version; compare quality where necessary                 |
| Short audio, multilingual, rich-text labels               | `sensevoice-small-int8-onnx`                       | Five languages; the ManySpeech ONNX table does not promise emotion/event fields — test them yourself          |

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

| Resource                       | Link                                                                       |
| :----------------------------- | :------------------------------------------------------------------------- |
| FunASR official repository     | [github.com/modelscope/FunASR](https://github.com/modelscope/FunASR)       |
| Paraformer paper               | [arXiv:2206.08317](https://arxiv.org/abs/2206.08317)                       |
| SenseVoice official repository | [github.com/QwenAudio/SenseVoice](https://github.com/QwenAudio/SenseVoice) |
| FunAudioLLM paper              | [arXiv:2407.04051](https://arxiv.org/abs/2407.04051)                       |
| ManySpeech model documentation | [FunASR series](/manyspeech/en/models/asr/funasr.md)                       |

## 8. References

1. Gao Z, Zhang S, McLoughlin I, Yan Z. _Paraformer: Fast and Accurate Parallel Transformer for Non-autoregressive End-to-End Speech Recognition_ \[C]. INTERSPEECH 2022. [https://arxiv.org/abs/2206.08317](https://arxiv.org/abs/2206.08317).
2. An K, Chen Q, Deng C, et al. _FunAudioLLM: Voice Understanding and Generation Foundation Models for Natural Interaction Between Humans and LLMs_ \[EB/OL]. arXiv:2407.04051, 2024. [https://arxiv.org/abs/2407.04051](https://arxiv.org/abs/2407.04051).
3. modelscope/FunASR. _FunASR: A Fundamental End-to-End Speech Recognition Toolkit_ README \[EB/OL]. [https://github.com/modelscope/FunASR](https://github.com/modelscope/FunASR), accessed 2026-12-22.
4. QwenAudio/SenseVoice. _SenseVoice_ README \[EB/OL]. [https://github.com/QwenAudio/SenseVoice](https://github.com/QwenAudio/SenseVoice), accessed 2026-12-22.
5. ManySpeech Docs. _FunASR Series_ and _Model Selection Guide_ \[EB/OL]. Internal paths: `/models/asr/funasr`, `/cli/models/selection-guide/`, accessed 2026-12-22.

> Note: The model specifications, training-data figures, paper conclusions and licenses in this article follow the official papers/repositories; ManySpeech model names, export forms and commands come from the site documentation. Upstream READMEs and license statements may be updated; re-check the corresponding model card before release.
