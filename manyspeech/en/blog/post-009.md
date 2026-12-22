# Moonshine: No 30-Second Padding — How On-Device ASR Spends Every Millisecond on Speech

## 1. Project Background: From Useful Sensors to Moonshine AI

Moonshine was first released publicly in October 2024 by the team at **Useful Sensors** (now **Moonshine AI**), in a paper titled _Moonshine: Speech Recognition for Live Transcription and Voice Commands_ ([arXiv:2410.15608](https://arxiv.org/abs/2410.15608)). It targets not cloud-scale model leaderboards but **live transcription and voice commands**: text should appear as soon as the user starts speaking, and the model must be small enough to run on phones, single-board computers, and other on-device hardware.

The `moonshine-tiny` / `moonshine-base` ONNX series in the ManySpeech model library is how many developers first encounter Moonshine. But first, get the timeline straight: **the tiny/base entries in the ManySpeech tables are ONNX exports of the early non-streaming architecture and multilingual community conversions; by 2026 the official repository had evolved into Moonshine Voice, adding an independent streaming family and more languages.** The two are related by lineage, but they are not the same checkpoints, and the streaming capabilities of the newer version cannot automatically be attributed to the older ONNX models.

## 2. The Original Moonshine Design: Why “Not Padding with Zeros” Can Be Faster

A classic engineering practice in Whisper is to pad with zeros or trim all input audio (including very short clips) to 30 seconds before feeding it uniformly into the Encoder. This simplifies batching but introduces waste: if the user says only a 2-second “Turn on the light,” the remaining 28 seconds of silence or padding still take part in a large amount of computation. For real-time voice commands, the overhead of this fixed window is especially pronounced.

Moonshine's approach was designed around this pain point:

1. **Encoder-Decoder Transformer architecture**: retains the sequence modeling capability of Transformers;
2. **Uses Rotary Position Embeddings (RoPE)**: replaces conventional absolute position encoding and is better suited to variable-length input;
3. **Trains on speech segments of different lengths, without zero padding**: lets the model genuinely learn that “short audio is a short sequence.”

The official paper reports that when transcribing 10 seconds of speech, Moonshine Tiny can reduce computation by about **5×** compared with OpenAI Whisper tiny-en, while not increasing the word error rate (WER) on standard evaluation sets. This is a paper result with a specific comparison baseline and should not be extrapolated to “5× faster on any audio or any hardware.”

According to the current official Moonshine Voice model table, the original non-streaming models are:

| Model          | Parameters | Language | WER (Open ASR Leaderboard average, English) | License |
| :------------- | :--------- | :------- | :------------------------------------------ | :------ |
| Moonshine Tiny | 26M        | English  | 12.66%                                      | MIT     |
| Moonshine Base | 58M        | English  | 10.07%                                      | MIT     |

These two numbers come from the current official documentation and are useful for illustrating the accuracy/scale trade-off from Tiny to Base; they do not constitute a blanket guarantee for other languages or for ManySpeech INT8 exports. In the same year the team also published _Flavors of Moonshine_, training dedicated \~27M Tiny models for multiple low-resource languages, which shows that “specializing small models by language” is also one of the team's directions.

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

| Resource                         | Link                                                                                          |
| :------------------------------- | :-------------------------------------------------------------------------------------------- |
| Moonshine official GitHub        | [github.com/moonshine-ai/moonshine](https://github.com/moonshine-ai/moonshine)                |
| Moonshine Voice documentation    | [moonshine-voice.readthedocs.io](https://moonshine-voice.readthedocs.io/en/latest/)           |
| Available models and licenses    | [Available Models](https://moonshine-voice.readthedocs.io/en/latest/models/available-models/) |
| Original paper                   | [arXiv:2410.15608](https://arxiv.org/abs/2410.15608)                                          |
| ManySpeech Moonshine model table | [moonshine series](/manyspeech/en/models/asr/moonshine.md)                                    |

## 8. References

1. Jeffries N, King E, Kudlur M, et al. _Moonshine: Speech Recognition for Live Transcription and Voice Commands_\[EB/OL]. arXiv:2410.15608, 2024. [https://arxiv.org/abs/2410.15608](https://arxiv.org/abs/2410.15608).
2. Moonshine AI. _Moonshine Voice — Models: Available Models_\[EB/OL]. [https://moonshine-voice.readthedocs.io/en/latest/models/available-models/](https://moonshine-voice.readthedocs.io/en/latest/models/available-models/), accessed December 22, 2026.
3. Moonshine AI. _moonshine_ GitHub README\[EB/OL]. [https://github.com/moonshine-ai/moonshine](https://github.com/moonshine-ai/moonshine), accessed December 22, 2026.
4. ManySpeech Documentation. _moonshine series_\[EB/OL]. Site path: `/models/asr/moonshine`, accessed December 22, 2026.

> Note: The model architecture, paper results, current streaming model parameters, and licenses come from Moonshine's official paper and documentation; the model names and capability tables for the older ManySpeech tiny/base ONNX models come from this site's documentation. The official 2026 streaming models and the versions currently exported by ManySpeech are not the same set of checkpoints; do not mix their metrics or licenses.
