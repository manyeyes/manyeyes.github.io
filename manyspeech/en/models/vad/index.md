# Voice Activity Detection (VAD) Models

VAD (Voice Activity Detection) finds where speech starts and ends in audio. It can run before ASR to remove silence and meaningless noise, or be called on its own through `manyspeech vad` to output speech segments.

## Available Models

| Model      | Characteristics                                     | Best for                                          | Documentation                                                |
| :--------- | :-------------------------------------------------- | :------------------------------------------------ | :----------------------------------------------------------- |
| FSMN-VAD   | Balanced accuracy and speed; the ManySpeech default | Meetings, lectures and quiet recordings           | [FSMN-VAD series](/manyspeech/en/models/vad/fsmn-vad.md)     |
| Silero-VAD | More robust in noisy environments                   | Phone, outdoor, far-field and multi-speaker audio | [Silero-VAD series](/manyspeech/en/models/vad/silero-vad.md) |

Use the global `--vad` option to switch VAD inside ASR, for example `manyspeech --vad silero-vad-v6-onnx asr -t online -i mic`. See the [model selection guide](/manyspeech/en/cli/models/selection-guide/index.md) for full parameters and guidance.
