# Moonshine：30秒パディングをしない、エッジASRはいかにすべてのミリ秒を発話に使うか

## 1. プロジェクトの背景：Useful Sensors から Moonshine AI へ

Moonshine はもともと **Useful Sensors**（現在の **Moonshine AI**）チームによって2024年10月に公開されました。論文のタイトルは _Moonshine: Speech Recognition for Live Transcription and Voice Commands_（[arXiv:2410.15608](https://arxiv.org/abs/2410.15608)）です。ターゲットにしているのはクラウド上の大規模モデルのランキングではなく、**リアルタイム文字起こしと音声コマンド**です。ユーザーが話し始めたらできるだけ早く文字を出し、しかも携帯電話、シングルボードコンピュータ、その他のエッジデバイスで動かせる程度の小ささが求められています。

ManySpeech モデルライブラリの `moonshine-tiny` / `moonshine-base` ONNX シリーズは、多くの開発者が最初に Moonshine に触れる入口です。ただし、まずタイムラインを区別しておく必要があります。**ManySpeech の表にある tiny/base は、初期の非ストリーミングアーキテクチャを ONNX にエクスポートしたものや、多言語向けのコミュニティ変換版です。一方、公式リポジトリは2026年までに Moonshine Voice へと発展し、独立した streaming シリーズとより多くの言語を追加しました。** 両者には系譜がありますが、同じチェックポイントではなく、新版のストリーミング能力を旧版の ONNX に自動的に当てはめることはできません。

## 2. オリジナル Moonshine の設計：なぜ「ゼロ埋めなし」でも速くなれるのか

Whisper の古典的な実装手法のひとつは、短いクリップを含むすべての入力音声を30秒にゼロ埋めまたは切り詰め、まとめて Encoder に渡すことです。これはバッチ処理を単純化しますが、無駄も生みます。ユーザーが「照明をつけて」という2秒の一言を話しただけでも、残り28秒の無音またはパディングも大量の計算に参加するのです。リアルタイムの音声コマンドでは、この固定ウィンドウのオーバーヘッドが特に目立ちます。

Moonshine はこの課題に合わせて設計されています：

1. **Encoder-Decoder Transformer アーキテクチャ**：Transformer の系列モデリング能力を維持；
2. **Rotary Position Embedding（RoPE）を使用**：従来の絶対位置エンコーディングを置き換え、可変長入力に適する；
3. **長さの異なる音声クリップで学習し、ゼロ埋めをしない**：「短い音声は短い系列である」という扱いをモデルに本当に学ばせる。

公式論文は、10秒の音声を文字起こしする際、Moonshine Tiny は OpenAI Whisper tiny-en と比べて計算量を約 **5分の1** に減らし、同時に標準評価セットで単語誤り率（WER）を増やさなかったと報告しています。これは明確な比較対象を持つ論文の結論であり、「あらゆる音声、あらゆるハードウェアで5倍速い」と外挿すべきものではありません。

現在の Moonshine Voice 公式モデル表によると、オリジナルの非ストリーミングモデルは以下のとおりです：

| モデル            | パラメータ数 | 言語 | WER（英語 Open ASR Leaderboard 平均） | ライセンス |
| :------------- | :----- | :- | :------------------------------ | :---- |
| Moonshine Tiny | 26M    | 英語 | 12.66%                          | MIT   |
| Moonshine Base | 58M    | 英語 | 10.07%                          | MIT   |

この2つの数値は公式の現行ドキュメントに由来し、Tiny から Base への精度と規模のトレードオフを説明するのに適しています。他の言語や ManySpeech の INT8 エクスポート全般に対する一律の保証ではありません。同じ年に公式は _Flavors of Moonshine_ も発表し、複数の低資源言語向けに約27Mの Tiny 専用モデルを学習しました。言語ごとに小さなモデルを特化させることも、このチームの路線のひとつであることがわかります。

## 3. 2026年の Moonshine Voice：「非ストリーミングの小規模モデル」からストリーミングツールキットへ

2026年12月時点で、公式リポジトリのメインプロジェクトは **Moonshine Voice** になっています。Python、JavaScript/WASM、iOS、Android、macOS、Linux、Windows、Raspberry Pi を横断するローカル音声ツールキットで、リアルタイム音声エージェントと音声インターフェースを目標としています。

公式の "Available Models" ドキュメントによると、現在のモデル表は ManySpeech の表にある初期モデルと大きく異なります：

- **ストリーミングシリーズ（Streaming）**：Tiny Streaming 34M、Small Streaming 123M、Medium Streaming 245M；
- 英語以外に、スペイン語、ドイツ語、日本語、中国語（普通話）、ベトナム語、タガログ語、アラビア語などのストリーミングまたは多言語チェックポイントも提供；
- **ライセンスはデフォルトで MIT** ですが、公式は同時に、**英語以外の旧版非ストリーミングモデル**は依然として非商用の Moonshine Community License に属することを明言しています。公式は新しいストリーミング版がある場合はストリーミングチェックポイントを優先するよう勧めています。
- 公式のストリーミングモデル表では、Medium Streaming（245M）の英語平均 WER は 6.65%、Small Streaming は 7.84%、Tiny Streaming は 12.00% です。これらの数値は2026年版の現行モデルによる英語8データセットの平均であり、初期の Tiny/Base と直接混用することはできません。

これが ManySpeech ユーザーにとって意味することは、**「2026年の公式ストリーミングモデル」の指標、言語、ライセンスを、サイト内の旧版 `moonshine-tiny-…` / `moonshine-base-…` ファイルに当てはめてはいけない**ということです。ManySpeech ドキュメントが現在列挙しているのは tiny/base の ONNX モデルで、言語カバレッジには英語のほか zh、vi、uk、ko、ja、ar、fr などが含まれます。これは公式の現行モデル表の言語構成と一対一に対応するものではなく、一部の多言語変換版はコミュニティによるファインチューニングや旧版の Community 重みに由来する可能性があります。

## 4. ライセンスには特に注意：MIT はすべての旧重みをカバーしない

これは Moonshine シリーズで最も誤読されやすい点です。公式の2026年版ドキュメントには明確に書かれています：

- 新版のストリーミングモデル、英語の旧版モデルなどはデフォルトで **MIT**；
- 英語以外の旧版非ストリーミングモデル（例：旧版の中国語、日本語、韓国語、ベトナム語など）は依然として **Moonshine Community License** の制約を受け、公式は **非商用** と表記しています；
- 一部の言語（韓国語、ウクライナ語など）は、ストリーミングの代替が現れるまでデフォルトで旧来の非ストリーミング Community モデルが使われています。

したがって、ManySpeech の `moonshine-base-zh-onnx` や `moonshine-tiny-ja-onnx` を商用製品で使う予定がある場合、GitHub のトップページに MIT と書いてあるのを見ただけでそのまま使うことはできません。**その具体的な変換モデルページのライセンス表示、上流チェックポイントの出所とバージョン**を確認する必要があります。必要に応じて公式の英語 MIT モデルのみを使うか、モデル配布元に商用ライセンスを確認してください。本記事は法的助言を構成するものではありません。

## 5. ManySpeech で Moonshine を使う

ManySpeech ドキュメントの Moonshine モデルは、共通して次のように記載されています：

- **非ストリーミング**；
- 句読点に対応；
- タイムスタンプには非対応；
- Tiny / Base の FP32、INT8 バージョン、および en、zh、vi、uk、ko、ja、ar、fr などの言語版を提供。

よく使うコマンドの例：

```bash
# 短い英語音声：Tiny INT8 で低リソース環境を素早く検証
manyspeech asr -t offline -i file -f "voice_command_en.wav" \
  --model moonshine-tiny-int8-onnx

# 短い中国語音声：コミュニティ変換版 Base の中国語 INT8
manyspeech asr -t offline -i file -f "short_zh.wav" \
  --model moonshine-base-zh-int8-onnx
```

音声が比較的長い場合は、まず ManySpeech の VAD で音声区間に分割することをお勧めします。Moonshine の強みは短い音声とエッジでの低遅延にあり、「数時間の録音を一度に飲み込む」ことではありません。ManySpeech のモデル表にはこれらの Moonshine モデルへのタイムスタンプ機能の記載がないため、文字単位・文単位の SRT を直接生成できると期待してはいけません。字幕が必要な場合は、VAD の分割結果から別途タイムラインを対応付け、境界の品質を検証する必要があります。

## 6. 適用シーンと境界

**適している場合：**

- エッジでの音声コマンド、ウェイクアップ後の短文認識；
- 低計算リソースのデバイスでのオフライン文字起こしプロトタイプ、特にメモリやストレージが限られた環境；
- 英語の軽量リアルタイム文字起こしのローカル検証（ただし、実際の低遅延評価には公式の最新ストリーミングランタイムを使用してください）；
- エッジ ASR の比較ベースラインとして、Tiny/Base の精度とリソース消費を比較。

**注意が必要な場合：**

- **マイクからの真のストリーミング出力が必要な場合**：ManySpeech の Moonshine ONNX 表は非ストリーミングです。公式の2026年の Moonshine Streaming は独立した新モデルとランタイムであり、混同しないでください；
- **英語以外の旧モデルを商用利用する場合**：まず Community License と変換版の条件を確認；
- **ネイティブのタイムスタンプ、長時間音声、極めて高い精度が必要な場合**：Paraformer timestamp、Whisper、Parakeet などを優先；
- **50言語以上が必要な場合**：Moonshine は現在最もカバレッジの広い選択肢ではなく、Whisper や Fun-ASR/Cohere の方が適しています。

## 7. オープンソースの入手先とライセンス

| リソース                      | アドレス                                                                                          |
| :------------------------ | :-------------------------------------------------------------------------------------------- |
| Moonshine 公式 GitHub       | [github.com/moonshine-ai/moonshine](https://github.com/moonshine-ai/moonshine)                |
| Moonshine Voice ドキュメント    | [moonshine-voice.readthedocs.io](https://moonshine-voice.readthedocs.io/en/latest/)           |
| 利用可能なモデルとライセンス表           | [Available Models](https://moonshine-voice.readthedocs.io/en/latest/models/available-models/) |
| 原著論文                      | [arXiv:2410.15608](https://arxiv.org/abs/2410.15608)                                          |
| ManySpeech Moonshine モデル表 | [moonshine シリーズ](/manyspeech/ja/models/asr/moonshine.md)                                      |

## 8. 参考資料

1. Jeffries N, King E, Kudlur M, et al. _Moonshine: Speech Recognition for Live Transcription and Voice Commands_\[EB/OL]. arXiv:2410.15608, 2024. [https://arxiv.org/abs/2410.15608](https://arxiv.org/abs/2410.15608)。
2. Moonshine AI. _Moonshine Voice — Models: Available Models_\[EB/OL]. [https://moonshine-voice.readthedocs.io/en/latest/models/available-models/](https://moonshine-voice.readthedocs.io/en/latest/models/available-models/)、参照日：2026-12-22。
3. Moonshine AI. _moonshine_ GitHub README\[EB/OL]. [https://github.com/moonshine-ai/moonshine](https://github.com/moonshine-ai/moonshine)、参照日：2026-12-22。
4. ManySpeech ドキュメント. _moonshine シリーズ_\[EB/OL]. サイト内パス：`/models/asr/moonshine`、参照日：2026-12-22。

> 注記：モデルアーキテクチャ、論文の数値、現行ストリーミングモデルのパラメータとライセンスは Moonshine 公式論文とドキュメントに基づきます。ManySpeech の旧版 tiny/base ONNX のモデル名と機能表は当サイトのドキュメントに基づきます。2026年版の公式ストリーミングモデルと ManySpeech の現行エクスポート版は同じチェックポイント群ではないため、指標とライセンスを混用しないでください。
