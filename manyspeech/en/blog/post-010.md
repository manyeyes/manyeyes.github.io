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

Parakeet v2 / v3 use a **FastConformer encoder + TDT (Token-and-Duration Transducer) decoder**. FastConformer is an efficient redesign of Conformer, introduced by NVIDIA in the paper _Fast Conformer with Linearly Scalable Attention for Efficient Speech Recognition_, focused on more efficient downsampling and attention designs that reduce the computational cost of encoding long audio. For users, the intuitive result is that long recordings can be processed at higher throughput on the same hardware.

### 2.2 TDT: Predicting Not Only the “Next Word” but Also “How Long It Lasts”

A conventional Transducer predicts a token or a blank at each step; TDT instead models the output as a joint **token + duration** prediction: each prediction not only tells the model “what the next token is,” but also predicts how many time frames that token occupies. Following the idea of NVIDIA's TDT paper, this can skip a large number of blank predictions, thereby reducing decoding steps and increasing inference speed.

This is also why the ManySpeech documentation calls v2/v3 “non-streaming” models: they are aimed primarily at high-accuracy, high-throughput recognition of complete audio rather than streaming microphone captions. That said, ManySpeech can orchestrate long audio through VAD/chunk segmentation, and the actual segmentation approach will change latency and boundary quality.

## 3. v2 and v3: The English Flagship and the 25-Language Expansion

| Item                   | Parakeet-TDT 0.6B v2                                                                              | Parakeet-TDT 0.6B v3                                                                                 |
| :--------------------- | :------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------- |
| Parameters             | \~600M                                                                                            | \~600M                                                                                               |
| Languages              | English                                                                                           | 25 European languages, with automatic language detection                                             |
| Punctuation and casing | Supported                                                                                         | Supported                                                                                            |
| Timestamps             | Word-level / character-level / segment-level (official)                                           | Word-level and segment-level (official model card)                                                   |
| Long audio             | Official: full attention can process segments of up to about 24 minutes in a single pass          | Official card: up to 24 minutes with full attention on A100 80GB; up to 3 hours with local attention |
| License                | NVIDIA Community Model License (current NIM card; the earlier Hugging Face card listed CC-BY-4.0) | NVIDIA Open Model License                                                                            |
| Release                | May 2025                                                                                          | August 14, 2025                                                                                      |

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

| Resource                                           | Link                                                                                                                                                                                      |
| :------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| NVIDIA technical blog (v2 release and leaderboard) | [NVIDIA Speech AI Models Deliver Industry-Leading Accuracy and Performance](https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/) |
| Official Parakeet TDT 0.6B v3 model card           | [build.nvidia.com/nvidia/parakeet-tdt-0\_6b/modelcard](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard)                                                                       |
| Official Parakeet TDT 0.6B v2 model card           | [build.nvidia.com/nvidia/parakeet-tdt-0\_6b-v2/modelcard](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b-v2/modelcard)                                                                 |
| NVIDIA NeMo open-source repository                 | [github.com/NVIDIA/NeMo](https://github.com/NVIDIA/NeMo)                                                                                                                                  |
| ManySpeech Parakeet model table                    | [Parakeet series](/manyspeech/en/models/asr/parakeet.md)                                                                                                                                  |

## 8. References

1. Margolin A, Motamedi M, Koluguri N R. _NVIDIA Speech AI Models Deliver Industry-Leading Accuracy and Performance_\[EB/OL]. NVIDIA Technical Blog, 2025-06-04. [https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/](https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/), accessed December 22, 2026.
2. NVIDIA. _Model Card: parakeet-tdt-0.6b-v3_\[EB/OL]. [https://build.nvidia.com/nvidia/parakeet-tdt-0\_6b/modelcard](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard), accessed December 22, 2026.
3. NVIDIA. _Parakeet TDT 0.6B v2_\[EB/OL]. Hugging Face. [https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2), accessed December 22, 2026.
4. ManySpeech Documentation. _Parakeet series_\[EB/OL]. Site path: `/models/asr/parakeet`, accessed December 22, 2026.

> Note: The parameter counts, languages, training data, licenses, and benchmark figures in this article come from NVIDIA's official technical blog and model cards; the ManySpeech export names, capability tables, and commands come from this site's documentation. NVIDIA's official model cards are updated frequently, especially regarding licensing and long-audio capabilities; the model card of the version you actually download should be taken as authoritative.
