# MedASR: Google's 105M Medical Dictation Model and the Boundaries You Must Understand Before Local Deployment

## 1. Project Background: A Purpose-Built ASR for Medical Dictation

MedASR is a medical speech-to-text model from **Google Research**, part of the **Health AI Developer Foundations (HAI-DEF)** series. Google released MedASR in the same research blog post in early 2026 that introduced MedGemma 1.5, positioning it as a foundation model to help developers build voice applications such as medical dictation and clinical documentation. The more complete technical report cited by the model card is a 2026 preprint ([arXiv:2605.16555](https://arxiv.org/abs/2605.16555)).

Thinking of it as "a specialized vocabulary for medical settings" is inaccurate: MedASR is a complete acoustic-to-text model trained on de-identified physician dictation data, with a focus on improving medical terminology and real dictation patterns in specialties such as radiology, internal medicine and family medicine. Its relationship to general-purpose ASR is more like "a specialist" and "a general practitioner": general models cover a broad range, while a specialized model is more detailed in its target setting but cannot automatically handle other languages or general scenarios.

## 2. Model Overview & Capability Boundaries

According to Google's HAI-DEF model card and official blog, MedASR's public specifications can be summarized as:

| Item          | Official Information                                                                                                                |
| :------------ | :---------------------------------------------------------------------------------------------------------------------------------- |
| Developer     | Google Research / Health AI Developer Foundations                                                                                   |
| Parameters    | 105M                                                                                                                                |
| Architecture  | **Conformer**-based speech-to-text model                                                                                            |
| Input         | Mono audio, 16 kHz, int16 waveform                                                                                                  |
| Output        | Plain-text transcription (text-only)                                                                                                |
| Language      | English, for medical dictation and transcription                                                                                    |
| Training data | About 5,000 hours of de-identified physician dictation covering radiology, internal medicine, family medicine and other specialties |
| License       | HAI-DEF terms (marked `other` on the Hugging Face model card), not a permissive general-purpose license such as Apache/MIT          |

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

| Resource                              | Link                                                                                                                                                                                                                                        |
| :------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Google HAI-DEF: MedASR overview       | [developers.google.com/health-ai-developer-foundations/medasr](https://developers.google.com/health-ai-developer-foundations/medasr)                                                                                                        |
| MedASR Model Card                     | [developers.google.com/health-ai-developer-foundations/medasr/model-card](https://developers.google.com/health-ai-developer-foundations/medasr/model-card)                                                                                  |
| Health AI Developer Foundations Terms | [developers.google.com/health-ai-developer-foundations/terms](https://developers.google.com/health-ai-developer-foundations/terms)                                                                                                          |
| Google Research announcement blog     | [Next generation medical image interpretation with MedGemma 1.5 and medical speech to text with MedASR](https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/) |
| Hugging Face original model           | [google/medasr](https://huggingface.co/google/medasr)                                                                                                                                                                                       |
| ManySpeech ONNX model page            | [manyeyes/medasr-onnx](https://www.modelscope.cn/models/manyeyes/medasr-onnx)                                                                                                                                                               |

## 8. References

1. Google for Developers. _MedASR | Health AI Developer Foundations_ \[EB/OL]. Updated 2026-01-26. [https://developers.google.com/health-ai-developer-foundations/medasr](https://developers.google.com/health-ai-developer-foundations/medasr), accessed 2026-12-22.
2. Google for Developers. _MedASR Model Card_ \[EB/OL]. [https://developers.google.com/health-ai-developer-foundations/medasr/model-card](https://developers.google.com/health-ai-developer-foundations/medasr/model-card), accessed 2026-12-22.
3. Google Research. _Next generation medical image interpretation with MedGemma 1.5 and medical speech to text with MedASR_ \[EB/OL]. [https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/](https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/), accessed 2026-12-22.
4. Google. _google/medasr_ Model Card \[EB/OL]. Hugging Face. [https://huggingface.co/google/medasr](https://huggingface.co/google/medasr), accessed 2026-12-22.
5. ManySpeech Docs. _MedAsr Series_ \[EB/OL]. Internal path: `/models/asr/medasr`, accessed 2026-12-22.

> Note: The official specifications, WER figures and licensing information come from Google's HAI-DEF pages/model card and the Google Research blog; ManySpeech's export forms, capability boundaries and commands come from the site documentation. Actual performance of medical models depends heavily on data distribution and usage workflow; this article does not constitute medical or legal advice.
