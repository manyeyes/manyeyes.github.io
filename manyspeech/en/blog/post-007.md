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

Zipformer is an Encoder architecture published by the k2-fsa team at **ICLR 2024**; the paper is titled _Zipformer: A faster and better encoder for automatic speech recognition_ ([arXiv:2310.11230](https://arxiv.org/abs/2310.11230)). According to the paper's abstract, its main changes relative to Conformer include:

1. **U-Net-like multi-scale structure**: several intermediate layers operate at lower frame rates, reducing computation;
2. **Rearranged block structure**: more modules that reuse attention weights for greater efficiency;
3. **BiasNorm**: an improved LayerNorm that retains some length information;
4. **SwooshR / SwooshL activation functions**: reported in the paper to outperform Swish;
5. **ScaledAdam optimizer**: scales updates to each tensor's current scale to help convergence faster.

The paper reports results on LibriSpeech, AISHELL-1 and WenetSpeech compared with other state-of-the-art ASR models of the time. It should be stressed that these are **Encoder-level research findings**, not a uniform accuracy guarantee that can be applied to every ManySpeech `K2TransducerAsr` model. Zipformer models differ in parameter count, training data, language and whether they are quantized; ultimately it comes down to the specific model card and your own test set.

## 3. The K2TransducerAsr Model Landscape in ManySpeech

The site's model table divides K2TransducerAsr into streaming and non-streaming groups, spanning a long product line from classic small models to models newly released in 2025–2026. By use case, they can be understood as follows:

| Need                                                 | Series to Look At First                                     | Notes                                                                                                    |
| :--------------------------------------------------- | :---------------------------------------------------------- | :------------------------------------------------------------------------------------------------------- |
| Real-time Chinese/English microphone recognition     | `k2transducer-zipformer-…-online-…`                         | Includes Chinese, English and Chinese-English mixed online models; some with `large` / `xlarge` or `ctc` |
| Chinese offline transcription                        | `k2transducer-zipformer-…-zh…-offline-…`                    | Training variants such as zipformer, WenetSpeech and multi-zh-hans                                       |
| Cantonese, Thai, Japanese, Russian, Vietnamese, etc. | Non-streaming models with the corresponding language suffix | The ManySpeech table includes multiple multilingual offline models, easy to select by language           |
| Low-latency bilingual Chinese-English                | Online models with `x-asr-zh-en-160ms` / `480ms`            | Entries added in 2026; the milliseconds in the name indicate their latency tier                          |
| Want 2pass to balance real-time and accuracy         | One online model + one offline model                        | Specify separately via `--model` and `--model2`                                                          |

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

| Resource                                  | Link                                                                                                                                           |
| :---------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| k2-fsa / icefall training framework       | [github.com/k2-fsa/icefall](https://github.com/k2-fsa/icefall)                                                                                 |
| k2-fsa / sherpa-onnx inference runtime    | [github.com/k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)                                                                         |
| Zipformer online model list (sherpa docs) | [Zipformer-transducer-based Models](https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/zipformer-transducer-models.html) |
| Zipformer paper                           | [arXiv:2310.11230](https://arxiv.org/abs/2310.11230)                                                                                           |
| ManySpeech offline/online model tables    | [K2TransducerAsr series](/manyspeech/en/models/asr/k2.md)                                                                                      |

Licenses for code and models in the K2 ecosystem are not uniform: icefall and sherpa-onnx are open-source projects, but each pre-trained model may have its own provenance, training data and license statement. ManySpeech's ModelScope model pages are the actual publication pages for the converted versions; commercial use requires checking each model individually rather than stating broadly that "the whole K2 suite is commercially usable."

## 7. Further Reading

1. Yao Z, Guo L, Yang X, et al. _Zipformer: A faster and better encoder for automatic speech recognition_ \[C]. ICLR 2024. [https://arxiv.org/abs/2310.11230](https://arxiv.org/abs/2310.11230).
2. k2-fsa. _icefall_ \[EB/OL]. [https://github.com/k2-fsa/icefall](https://github.com/k2-fsa/icefall), accessed 2026-12-22.
3. k2-fsa. _sherpa-onnx Pretrained Models_ \[EB/OL]. [https://k2-fsa.github.io/sherpa/onnx/pretrained\_models/online-transducer/zipformer-transducer-models.html](https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/zipformer-transducer-models.html), accessed 2026-12-22.
4. ManySpeech Docs. _K2TransducerAsr Series_ and _Typical Usage Examples_ \[EB/OL]. Internal paths: `/models/asr/k2`, `/cli/usage/examples`, accessed 2026-12-22.

> Note: The architecture and paper data in this article come from the ICLR 2024 paper and official k2-fsa documentation; ManySpeech model names, capability tables and commands come from the site documentation. Because models in the k2-fsa ecosystem are updated frequently, refer to the current ManySpeech model pages and each upstream model card for the latest model list and availability.
