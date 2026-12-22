# 音声分離と強調

> **現在の状態：CLI では計画中。** ManySpeech の .NET エコシステムには音声分離・ノイズ除去・強調のコンポーネント構想がありますが、現行の ManySpeech-CLI モデル表とサブコマンドは ASR・VAD・PUNC が中心で、音声分離は安定機能としてまだ公開されていません。本セクションは将来のためのプレースホルダーで、未公開の ONNX モデルは掲載しません。

音声強調・分離は通常 ASR の前処理です。ノイズを抑えるか対象話者を分離してから認識モデルへ渡します。まず [VAD モデル](/manyspeech/ja/models/vad/index.md)と[モデル選定ガイド](/manyspeech/ja/cli/models/selection-guide/index.md)の AudioSep 計画をご確認ください。公式のモデルとコマンドが公開され次第、本ページを更新します。
