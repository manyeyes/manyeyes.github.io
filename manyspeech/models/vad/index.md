# 语音端点检测（VAD）模型

VAD（Voice Activity Detection）用于找到音频中的有效语音起止点。它既能作为 ASR 的前置步骤，剔除静音与无意义噪声，也能单独通过 `manyspeech vad` 调用，输出语音片段。

## 可用模型

| 模型         | 特点                       | 适用场景          | 站内文档                                                  |
| :--------- | :----------------------- | :------------ | :---------------------------------------------------- |
| FSMN-VAD   | 平衡准确率与速度，ManySpeech 默认选择 | 会议、课程、安静录音    | [FSMN-VAD 系列](/manyspeech/models/vad/fsmn-vad.md)     |
| Silero-VAD | 对嘈杂环境更鲁棒                 | 电话、户外、远场与多人杂谈 | [Silero-VAD 系列](/manyspeech/models/vad/silero-vad.md) |

在 ASR 中切换 VAD 使用全局参数 `--vad`，例如 `manyspeech --vad silero-vad-v6-onnx asr -t online -i mic`。更完整的参数与选型说明见[模型选型指南](/manyspeech/cli/models/selection-guide/index.md)。
