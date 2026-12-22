# 音声端点検出（VAD）モデル

VAD（Voice Activity Detection）は、音声内で発話が始まる位置と終わる位置を見つけます。ASR の前処理として無音や無意味なノイズを除くほか、`manyspeech vad` で単独実行して発話区間を出力できます。

## 利用可能なモデル

| モデル        | 特徴                              | 適したシーン           | ドキュメント                                                     |
| :--------- | :------------------------------ | :--------------- | :--------------------------------------------------------- |
| FSMN-VAD   | 精度と速度のバランスが良く、ManySpeech のデフォルト | 会議、講義、静かな録音      | [FSMN-VAD シリーズ](/manyspeech/ja/models/vad/fsmn-vad.md)     |
| Silero-VAD | 雑音の多い環境でよりロバスト                  | 電話、屋外、遠隔、複数話者の音声 | [Silero-VAD シリーズ](/manyspeech/ja/models/vad/silero-vad.md) |

ASR 内で VAD を切り替えるにはグローバルな `--vad` オプションを使います。例：`manyspeech --vad silero-vad-v6-onnx asr -t online -i mic`。詳細は[モデル選定ガイド](/manyspeech/ja/cli/models/selection-guide/index.md)をご覧ください。
