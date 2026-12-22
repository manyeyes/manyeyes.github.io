# Model Library: Start With the Task, Find the Model That Runs

The ManySpeech model library catalogues **ONNX models that can be loaded by the ManySpeech CLI and components**. They come from different upstream research teams and training communities; after conversion, quantization and inference adaptation, they share one naming scheme, download location and command-line workflow. You do not need to memorize every model name — start from the task below.

## 1. Enter by Task

| What you want to do                                     | Where to go                                                                                                                               | What you will find                                                                                                              |
| :------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------ |
| Turn audio or microphone speech into text and subtitles | [Speech Recognition (ASR)](/manyspeech/en/models/asr/index.md)                                                                            | Paraformer, Fun-ASR, Whisper, Parakeet, Zipformer, Dolphin, Moonshine, WeNet, FireRedASR, MedASR and Cohere Transcribe families |
| Keep only spoken segments in long recordings            | [Voice Activity Detection (VAD)](/manyspeech/en/models/vad/index.md)                                                                      | FSMN-VAD and Silero-VAD, usable before ASR or on their own                                                                      |
| Add punctuation to unpunctuated text                    | [Punctuation Processing (PUNC)](/manyspeech/en/models/punc/index.md)                                                                      | CT-Transformer and FireRedPunc families                                                                                         |
| Check the roadmap for synthesis and separation          | [Speech Synthesis (TTS)](/manyspeech/en/models/tts/index.md) · [Audio Separation & Enhancement](/manyspeech/en/models/audio-sep/index.md) | Planning documents for now; available CLI models are mainly ASR, VAD and PUNC                                                   |

> Suffixes such as `int8`, `kv` and `opt` mark different quantized or optimized inference variants. Use `--model` for the main model, `--vad` / `--punc` for pre- and post-processing, and `--model2` for the secondary model in 2pass mode.

## 2. Distinguish Three Kinds of “Model”

When reading a model page, keep three layers separate:

1. **The upstream model**: OpenAI Whisper, NVIDIA Parakeet, Google MedASR, Alibaba Paraformer and others. Their specifications, papers, training data and original licenses are defined by their official repositories and model cards.
2. **The ManySpeech ONNX conversion**: model pages under `manyeyes/...` on ModelScope, with ONNX files, quantized variants and configs that ManySpeech can load. These are community exports; their capabilities may differ from the full upstream runtime, and the conversion page governs licensing.
3. **The model field notes on this blog**: we separate “what the upstream team officially published”, “what ManySpeech actually provides” and “how to use it in your scenario”. Filter by “Model field notes” on the [blog](/manyspeech/en/blog/index.md).

## 3. Read the Five Columns of a Model Table

| Column                       | How to use it                                                                                                                                                                                      |
| :--------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Model name**               | Copy the full name to `--model`; suffixes such as `int8`, `opt`, `timestamp` and `kv` change resource use and output capabilities                                                                  |
| **Type**                     | `Streaming` suits microphones and low latency; `non-streaming` prioritises accuracy on complete audio; ManySpeech also supports `2pass` combinations                                               |
| **Languages**                | Chinese, English, Cantonese, Japanese, Korean, 25 European languages, 40 Eastern languages and more; a specialised model is often more accurate than a broad one                                   |
| **Punctuation / timestamps** | These describe native model capability, not necessarily final CLI output. The CLI enables a punctuation model by default; SRT/VTT needs timing and models marked “No” usually rely on segmentation |
| **Download**                 | Open the ModelScope page to check file lists, versions, licenses and provenance. The CLI downloads a model automatically on first use of `--model`                                                 |

## 4. Three Shortest Paths by Scenario

### Path A: Chinese long-form audio, meetings, interviews

Start with the newer **Fun-ASR-Nano** and **FireRedASR2-AED** field notes, then compare the mature **Paraformer timestamp** offline setup. When noise, dialects, hotwords or subtitle timing matter in different ways, run an A/B test on a small sample first.

- [Fun-ASR-Nano: 800M parameters, dialects and far-field recognition](/manyspeech/en/blog/post-002.md)
- [FireRedASR2-AED: Chinese-English, dialects and character-level timestamps](/manyspeech/en/blog/post-003.md)
- [The FunASR family: how to choose between Paraformer and SenseVoice](/manyspeech/en/blog/post-006.md)

### Path B: live microphone recognition and 2pass

Look at **K2TransducerAsr / Zipformer online**, **Paraformer online** and **WeNet U2++ online**; then use an offline model as `--model2` for 2pass refinement. If 160ms / 480ms latency tiers matter, check the X-ASR entries in the K2 model table.

- [K2TransducerAsr and Zipformer: streaming engines](/manyspeech/en/blog/post-007.md)
- [WeNet and U2++: unified two-pass decoding](/manyspeech/en/blog/post-011.md)
- [X-ASR-zh-en: a 0.16B bilingual streaming/offline model](/manyspeech/en/blog/post-001.md)

### Path C: multilingual, English and low-resource edge devices

- [Whisper and Distil-Whisper: multilingual baselines and ONNX variant selection](/manyspeech/en/blog/post-012.md)
- [Parakeet-TDT: high-throughput English and 25 European languages](/manyspeech/en/blog/post-010.md)
- [Dolphin: 40 Eastern languages and 22 Chinese dialects](/manyspeech/en/blog/post-005.md)
- [Cohere Transcribe: 2B parameters, 14 languages and long audio](/manyspeech/en/blog/post-004.md)
- [Moonshine: compact models for short edge speech](/manyspeech/en/blog/post-009.md)
- [MedASR: the 105M medical dictation model and its boundaries](/manyspeech/en/blog/post-008.md)

## 5. Next Steps

- Not installed yet? Read the [installation guide](/manyspeech/en/cli/getting-started/installation.md) and [first use](/manyspeech/en/cli/getting-started/first-use.md).
- Want to filter by language, latency, hardware and timestamps? Open the [model selection guide](/manyspeech/en/cli/models/selection-guide/index.md).
- Want the papers, benchmarks and limits behind each model? Browse [all articles](/manyspeech/en/blog/index.md).
