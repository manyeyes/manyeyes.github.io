# 句読点復元モデル

句読点モデルは ASR 結果や任意のテキストを後処理し、句読点のない連続した文字列を読みやすい文に整えます。ManySpeech は ASR パイプラインで標準的に句読点モデルを有効にし、`manyspeech punc` から単独で呼び出すこともできます。

## 利用可能なモデル

| モデル            | 特徴                                               | ドキュメント                                                                   |
| :------------- | :----------------------------------------------- | :----------------------------------------------------------------------- |
| CT-Transformer | 中英対応の汎用句読点復元、INT8 量子化、ManySpeech のデフォルト          | [CT-Transformer シリーズ](/manyspeech/ja/models/punc/ct-transformer-punc.md) |
| FireRedPunc    | FireRedASR2S の独立した BERT ベース句読点モジュール。中国語・英語の復元に対応 | [FireRedPunc シリーズ](/manyspeech/ja/models/punc/firered-punc.md)           |

例：`manyspeech punc --text "今天天气不错一起去郊游吧"`。ASR モデル本来の出力を確認したい場合は、ASR コマンドの前に `--punc ""` を渡して後処理を無効にします。詳細は[モデル選定ガイド](/manyspeech/ja/cli/models/selection-guide/index.md)へ。
