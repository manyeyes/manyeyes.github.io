# MANYSPEECH / ローカル音声ツールキット

音声はローカルに。<br/>使えるテキストに。

> オフラインのファイル文字起こし、マイクのリアルタイム認識、字幕生成、句読点復元を、ひとつの ONNX パイプラインで。GPU もクラウドアカウントも不要、音声を端末の外へ送りません。

[クイックスタート](/ja/cli/getting-started/) | [シーンからモデルを選ぶ](/ja/cli/models/selection-guide/)

## Features

- **オフライン文字起こし**: VAD による自動分割と ASR、長い音声のチャンク処理。テキスト・JSON・SRT・VTT で出力します。
- **マイクのリアルタイム認識**: online ストリーミングと 2pass の二段構成。話しながら表示し、大事な内容はオフラインモデルで仕上げます。
- **モデルを自由に組み合わせ**: ONNX Runtime でローカル推論。Whisper、Paraformer、Fun-ASR、Parakeet、Moonshine、Zipformer などに対応します。
- **一度ダウンロード、あとはオフライン**: --model で指定したモデルを初回に自動取得・キャッシュ。その後は音声を端末の外へ出さずに処理できます。
- **音声区間検出と句読点**: FSMN-VAD、Silero-VAD、CT-Transformer 句読点モデルを内蔵。vad・punc サブコマンドから単独でも呼び出せます。
- **クロスプラットフォーム・ゼロ設定**: Windows / Linux ですぐに動作し、GPU やクラウドアカウントは不要。C# コンポーネントは .NET アプリにも組み込めます。
