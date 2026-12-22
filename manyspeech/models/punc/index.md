# 标点符号处理模型

标点模型用于识别结果或任意文本的后处理，把缺少标记的连续文本恢复成更易读的句子。ManySpeech 在 ASR 流程中默认启用标点模型，也可以通过 `manyspeech punc` 单独调用。

## 可用模型

| 模型             | 特点                                       | 站内文档                                                                |
| :------------- | :--------------------------------------- | :------------------------------------------------------------------ |
| CT-Transformer | 中英文通用、INT8 量化，ManySpeech 默认选择            | [CT-Transformer 系列](/manyspeech/models/punc/ct-transformer-punc.md) |
| FireRedPunc    | FireRedASR2S 的独立标点模块，基于 BERT，支持中英文双语标点恢复 | [FireRedPunc 系列](/manyspeech/models/punc/firered-punc.md)           |

常见用法：`manyspeech punc --text "今天天气不错一起去郊游吧"`。如需观察 ASR 模型的原生输出，可在 ASR 命令前传入 `--punc ""` 关闭后处理；更多配置见[模型选型指南](/manyspeech/cli/models/selection-guide/index.md)。
