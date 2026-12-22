# モデルライブラリ：タスクから始めて、実行できるモデルを見つける

ManySpeech のモデルライブラリは、**ManySpeech CLI とコンポーネントから読み込める ONNX モデル**を収録しています。研究チームやコミュニティが公開したモデルを、変換・量子化・推論向けの調整を経て、共通のモデル名、ダウンロード先、コマンドライン操作にまとめたものです。すべての名前を覚える必要はありません。下のタスクから辿ってください。

## 1. タスクから入る

| やりたいこと              | 参照先                                                                                                   | 収録内容                                                                                                            |
| :------------------ | :---------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------- |
| 音声やマイク入力をテキスト・字幕にする | [音声認識（ASR）](/manyspeech/ja/models/asr/index.md)                                                       | Paraformer、Fun-ASR、Whisper、Parakeet、Zipformer、Dolphin、Moonshine、WeNet、FireRedASR、MedASR、Cohere Transcribe 各シリーズ |
| 長い録音から人の声がある区間だけを残す | [音声端点検出（VAD）](/manyspeech/ja/models/vad/index.md)                                                     | FSMN-VAD と Silero-VAD。ASR の前処理にも単独でも利用可能                                                                        |
| 句読点のないテキストに句読点を補う   | [句読点処理（PUNC）](/manyspeech/ja/models/punc/index.md)                                                    | CT-Transformer と FireRedPunc シリーズ                                                                               |
| 音声生成・音声分離の予定を確認する   | [音声生成（TTS）](/manyspeech/ja/models/tts/index.md) · [音声分離と強調](/manyspeech/ja/models/audio-sep/index.md) | 現時点では計画説明。CLI の利用可能なモデルは主に ASR・VAD・PUNC                                                                         |

> `int8`、`kv`、`opt` などの接尾辞は量子化・最適化の違いを表します。`--model` はメインモデル、`--vad` / `--punc` は前処理・後処理、`--model2` は 2pass のサブモデルを指定します。

## 2. 「モデル」の三つの層を分ける

モデルページを読む際は、次の三つを混同しないようにしましょう。

1. **上流の元モデル**：OpenAI Whisper、NVIDIA Parakeet、Google MedASR、Alibaba Paraformer など。仕様、論文、学習データ、元のライセンスは各公式リポジトリとモデルカードが基準です。
2. **ManySpeech の ONNX 変換版**：ModelScope の `manyeyes/...` ページで公開される ONNX ファイル、量子化版、ManySpeech 用の設定。コミュニティによる変換物であり、上流の完全なランタイムと能力が一致しない場合があります。ライセンスも変換ページを確認してください。
3. **このブログのモデル図鑑**：「上流の公式発表」「ManySpeech が実際に提供するもの」「用途別の使い方」を分けて解説しています。[ブログ](/manyspeech/ja/blog/index.md)で「モデル図鑑」を選ぶと一覧になります。

## 3. モデル表の五つの列を読む

| 列                 | 使い方                                                                                         |
| :---------------- | :------------------------------------------------------------------------------------------ |
| **モデル名**          | そのまま `--model` に指定します。`int8`、`opt`、`timestamp`、`kv` などの接尾辞はリソース使用量や出力能力を変えます                |
| **タイプ**           | `ストリーミング` はマイク・低遅延向け、`非ストリーミング` は音声全体を使った精度重視。ManySpeech は `2pass` の組み合わせにも対応               |
| **対応言語**          | 中国語、英語、広東語、日本語、韓国語、欧州 25 言語、東方 40 言語など。専用モデルの方が精度が高いことが多いです                                 |
| **句読点 / タイムスタンプ** | モデル自体の能力であり、CLI の最終出力と同一とは限りません。CLI は標準で句読点モデルを追加します。SRT/VTT には時刻情報が必要で、「なし」のモデルは分割情報に依存します |
| **ダウンロード先**       | ModelScope ページでファイル一覧、バージョン、ライセンス、出典を確認します。`--model` を初めて使うとき CLI が自動で取得します                 |

## 4. シーン別・最短ルート

### A：中国語の長尺音声・会議・インタビュー

まず新しい **Fun-ASR-Nano** と **FireRedASR2-AED** の解説を読み、成熟した **Paraformer timestamp** のオフライン構成と比較しましょう。雑音、方言、ホットワード、字幕の時刻について優先順位が異なる場合は、まず小さいサンプルで A/B 比較してください。

- [Fun-ASR-Nano：800M パラメータ、多方言、遠隔音声](/manyspeech/ja/blog/post-002.md)
- [FireRedASR2-AED：中英バイリンガル、方言、文字単位タイムスタンプ](/manyspeech/ja/blog/post-003.md)
- [FunASR ファミリー：Paraformer と SenseVoice の選び方](/manyspeech/ja/blog/post-006.md)

### B：マイクのリアルタイム認識と 2pass

**K2TransducerAsr / Zipformer online**、**Paraformer online**、**WeNet U2++ online** を確認し、オフラインモデルを `--model2` に指定して 2pass で仕上げます。160ms / 480ms の遅延段階が重要な場合は K2 のモデル表にある X-ASR の項目も見てください。

- [K2TransducerAsr と Zipformer：ストリーミングエンジン](/manyspeech/ja/blog/post-007.md)
- [WeNet と U2++：統合された二段階デコード](/manyspeech/ja/blog/post-011.md)
- [X-ASR-zh-en：0.16B の中英バイリンガル・ストリーミング/オフラインモデル](/manyspeech/ja/blog/post-001.md)

### C：多言語・英語・低リソースのエッジ端末

- [Whisper と Distil-Whisper：多言語の基準と ONNX 版の選び方](/manyspeech/ja/blog/post-012.md)
- [Parakeet-TDT：英語の高スループットと欧州 25 言語](/manyspeech/ja/blog/post-010.md)
- [Dolphin：東方 40 言語と中国方言 22 種](/manyspeech/ja/blog/post-005.md)
- [Cohere Transcribe：2B、14 言語、長尺音声](/manyspeech/ja/blog/post-004.md)
- [Moonshine：エッジの短い音声に向けた軽量モデル](/manyspeech/ja/blog/post-009.md)
- [MedASR：105M の医療ディクテーションモデルとその境界](/manyspeech/ja/blog/post-008.md)

## 5. 次のステップ

- まだインストールしていない方は、[インストールガイド](/manyspeech/ja/cli/getting-started/installation.md)と[はじめての利用](/manyspeech/ja/cli/getting-started/first-use.md)へ。
- 言語・遅延・ハードウェア・タイムスタンプで絞り込みたい方は、[モデル選定ガイド](/manyspeech/ja/cli/models/selection-guide/index.md)へ。
- 各モデルの論文、指標、限界を知りたい方は、[ブログ一覧](/manyspeech/ja/blog/index.md)へ。
