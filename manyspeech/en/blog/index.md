MANYSPEECH JOURNAL / LOCAL SPEECH NOTES

# Read the model. Run speech locally.

Technical context, public benchmarks and real deployment boundaries of new speech models — plus how ManySpeech turns each one into a local command.

12model deep divesMODEL NOTES · 2026All articles12Model field notes8New model releases4Search articles**12** / 12 articlesGrounded in official sources · built to run locally01Model field notes2026.12.22## [Whisper and Distil-Whisper: Classic Baselines for Multilingual Recognition — How to Choose the Right ONNX Version](/manyspeech/en/blog/post-012)

Whisper is trained on 680,000 hours of weakly supervised data and offers six model sizes from tiny to large and turbo; Distil-Whisper uses knowledge distillation for about 6x speed and a smaller footprint, but the official versions target English only. This article summarizes official specifications and the hallucination and translation limitations of both models, then reviews ManySpeech's KV, INT8, multilingual, Cantonese, and community fine-tuned ONNX versions to provide an actionable selection checklist.

ASRSpeech RecognitionWhisper+5[Read article](/manyspeech/en/blog/post-012)02Model field notes2026.11.25## [WeNet and U2++: How One Model Serves Both Streaming and Offline](/manyspeech/en/blog/post-011)

WeNet is designed with production deployment as a core principle: U2 unifies streaming CTC and offline attention two-pass decoding with a shared encoder, and U2++ adds a right-to-left attention decoder. The WeNet 2.0 paper reports up to about 10% relative improvement. This article explains how U2++ works, reviews ManySpeech's AISHELL, WenetSpeech, and GigaSpeech ONNX models, and clarifies how they differ from new upstream features in 2026.

ASRSpeech RecognitionWeNet+5[Read article](/manyspeech/en/blog/post-011)03Model field notes2026.11.17## [Parakeet-TDT: NVIDIA's 0.6B High-Throughput Speech Recognition Family — How It Achieves Both Speed and Accuracy](/manyspeech/en/blog/post-010)

Parakeet-TDT pairs a FastConformer encoder with a TDT decoder that predicts both tokens and frame durations. v2 achieved 6.05% average WER and 3386.02 RTFx in the official blog, while v3 expands to 25 European languages with an official leaderboard average WER of 6.34%. This article compares v2/v3, the 110M hybrid model, and the Japanese version, explains ManySpeech ONNX usage, and clarifies easily confused licensing and long-audio boundaries.

ASRSpeech RecognitionParakeet+6[Read article](/manyspeech/en/blog/post-010)04Model field notes2026.11.09## [Moonshine: No 30-Second Padding — How On-Device ASR Spends Every Millisecond on Speech](/manyspeech/en/blog/post-009)

Moonshine uses a RoPE encoder-decoder and variable-length training without zero padding to focus on-device real-time transcription compute on actual speech. The official paper reports that transcribing 10 seconds of audio takes about one-fifth of the computation of Whisper tiny-en. This article compares the new 2026 Moonshine Voice streaming models with ManySpeech's older tiny/base ONNX exports, clarifying language coverage, licensing, and real-time capabilities so the two generations are not confused.

ASRSpeech RecognitionMoonshine+5[Read article](/manyspeech/en/blog/post-009)05Model field notes2026.11.01## [MedASR: Google's 105M Medical Dictation Model and the Boundaries You Must Understand Before Local Deployment](/manyspeech/en/blog/post-008)

MedASR is a 105M-parameter Conformer model from Google Health AI Developer Foundations, trained on about 5,000 hours of de-identified physician dictation. It reports a WER of 5.2% on chest X-ray dictation, but it is an English medical dictation model under HAI-DEF terms rather than Apache/MIT. This article also covers how to use ManySpeech's medasr-onnx, along with privacy compliance and manual review checklists.

ASRSpeech RecognitionMedASR+5[Read article](/manyspeech/en/blog/post-008)06Model field notes2026.10.24## [K2TransducerAsr and Zipformer: Streaming Recognition Engines Built for Real-Time Speech](/manyspeech/en/blog/post-007)

K2TransducerAsr is backed by the k2-fsa ecosystem, with icefall for training and sherpa-onnx for deployment. Zipformer uses a U-Net-like multi-scale encoder, BiasNorm, Swoosh activations and the ScaledAdam optimizer to reduce compute and memory overhead. This article explains the differences between Transducer and CTC, ManySpeech's online and offline model landscape, 2pass dual-model fusion, and the key boundaries for real-time subtitle selection.

ASRSpeech RecognitionK2+4[Read article](/manyspeech/en/blog/post-007)←0102→Page 1 of 2