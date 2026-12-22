# Whisper and Distil-Whisper: Classic Baselines for Multilingual Recognition — How to Choose the Right ONNX Version

## 1. Project Background: A General Speech Model from Large-Scale Weak Supervision

**Whisper** is a family of general-purpose speech recognition models released by OpenAI in September 2022, in a paper titled _Robust Speech Recognition via Large-Scale Weak Supervision_ ([arXiv:2212.04356](https://arxiv.org/abs/2212.04356)). Its core idea is to use the large amount of noisy audio–text pairs on the internet for **weakly supervised training**, scaling up to **680,000 hours** and thereby obtaining strong zero-shot generalization. The official model card shows that of this data, about 65% (438K hours) is English audio paired with English text, about 18% (126K hours) is non-English audio paired with English text, and the remaining about 17% (117K hours) is non-English audio paired with text in the corresponding language, covering 98 different languages.

Both the official code and model weights use the **MIT License**. This has made Whisper one of the default baselines for local transcription, subtitle tools, and multilingual prototypes over the past few years. ManySpeech also provides ONNX versions of Whisper, with additional `kv` caching, INT8 quantization, and several community fine-tuned variants.

## 2. Six Model Sizes and Two Key Branches

The official README lists the following model specifications:

| Size     |                Parameters (README)                | English-only | Multilingual | Notes                                                                     |
| :------- | :-----------------------------------------------: | :----------: | :----------: | :------------------------------------------------------------------------ |
| `tiny`   |                        39 M                       |   `tiny.en`  |       ✓      | Smallest and fastest; suited to low-resource settings or quick drafts     |
| `base`   |                        74 M                       |   `base.en`  |       ✓      | Slightly more stable than tiny; a common starting point for on-device use |
| `small`  |                       244 M                       |  `small.en`  |       ✓      | A common trade-off between accuracy and speed                             |
| `medium` |                       769 M                       |  `medium.en` |       ✓      | Higher accuracy; resource usage increases noticeably                      |
| `large`  |                       1550 M                      |       —      |       ✓      | The original large multilingual model                                     |
| `turbo`  | Listed as 798M / 809M on different official pages |       —      |       ✓      | An inference-optimized, accelerated variant of large-v3                   |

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

| Resource                           | Link                                                                                   |
| :--------------------------------- | :------------------------------------------------------------------------------------- |
| Whisper official GitHub            | [github.com/openai/whisper](https://github.com/openai/whisper)                         |
| Whisper official model card        | [model-card.md](https://github.com/openai/whisper/blob/main/model-card.md)             |
| Whisper paper                      | [arXiv:2212.04356](https://arxiv.org/abs/2212.04356)                                   |
| Distil-Whisper official repository | [github.com/huggingface/distil-whisper](https://github.com/huggingface/distil-whisper) |
| Distil-Whisper paper               | [arXiv:2311.00430](https://arxiv.org/abs/2311.00430)                                   |
| ManySpeech Whisper model table     | [Whisper series](/manyspeech/en/models/asr/whisper.md)                                 |

## 8. References

1. Radford A, Kim J W, Xu T, et al. _Robust Speech Recognition via Large-Scale Weak Supervision_\[EB/OL]. arXiv:2212.04356, 2022. [https://arxiv.org/abs/2212.04356](https://arxiv.org/abs/2212.04356).
2. OpenAI. _Whisper_ GitHub README and Model Card\[EB/OL]. [https://github.com/openai/whisper](https://github.com/openai/whisper), [model-card.md](https://github.com/openai/whisper/blob/main/model-card.md), accessed December 22, 2026.
3. Gandhi S, von Platen P, Rush A M. _Distil-Whisper: Robust Knowledge Distillation via Large-Scale Pseudo Labelling_\[EB/OL]. arXiv:2311.00430, 2023. [https://arxiv.org/abs/2311.00430](https://arxiv.org/abs/2311.00430).
4. Hugging Face. _Distil-Whisper_ GitHub README\[EB/OL]. [https://github.com/huggingface/distil-whisper](https://github.com/huggingface/distil-whisper), accessed December 22, 2026.
5. ManySpeech Documentation. _Whisper series_\[EB/OL]. Site path: `/models/asr/whisper`, accessed December 22, 2026.

> Note: The parameter counts, training data, paper results, task restrictions, and licenses for Whisper and Distil-Whisper come from the official OpenAI / Hugging Face READMEs, Model Cards, and papers; the ManySpeech ONNX names, KV/INT8 versions, community fine-tunes, and capability tables come from this site's documentation. The official README and Model Card differ slightly in how they state turbo's parameter count; both figures are noted side by side in this article.
