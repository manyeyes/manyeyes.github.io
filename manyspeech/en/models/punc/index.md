# Punctuation Restoration Models

Punctuation models post-process ASR results or arbitrary text, turning an unpunctuated stream into readable sentences. ManySpeech enables a punctuation model by default in the ASR pipeline and also exposes it separately through `manyspeech punc`.

## Available Models

| Model          | Characteristics                                                                                        | Documentation                                                              |
| :------------- | :----------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------- |
| CT-Transformer | General Chinese/English punctuation restoration with INT8 quantization; the ManySpeech default         | [CT-Transformer series](/manyspeech/en/models/punc/ct-transformer-punc.md) |
| FireRedPunc    | Standalone BERT-based punctuation module from FireRedASR2S, supporting Chinese and English restoration | [FireRedPunc series](/manyspeech/en/models/punc/firered-punc.md)           |

Example: `manyspeech punc --text "今天天气不错一起去郊游吧"`. To inspect an ASR model's raw output, pass `--punc ""` before the ASR command to disable post-processing. See the [model selection guide](/manyspeech/en/cli/models/selection-guide/index.md) for more.
