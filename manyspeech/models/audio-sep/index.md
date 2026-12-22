# 音频分离与增强

> **当前状态：CLI 中规划中。** ManySpeech 的 .NET 生态已有面向音频分离、降噪与增强的组件方向，但当前 ManySpeech-CLI 模型表与子命令以 ASR、VAD、PUNC 为主，尚未把音频分离列为可直接调用的稳定功能。本目录保留后续导航位，不列出未发布的 ONNX 占位模型。

语音增强与分离通常是 ASR 的前置环节：先降低噪声或分离目标说话人，再送入识别模型。你可以先阅读 [VAD 模型](/manyspeech/models/vad/index.md)（判断哪里有人说话）以及 [模型选型指南](/manyspeech/cli/models/selection-guide/index.md)中关于 AudioSep 的规划说明；正式模型与命令发布后，本页会同步更新。
