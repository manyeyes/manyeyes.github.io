# K2TransducerAsr と Zipformer：リアルタイム音声のためのストリーミング認識エンジン

## 1. プロジェクト背景：k2-fsa エコシステムにおける「学習」と「デプロイ」

`k2transducer-zipformer-…-online-…` のようなファイル名を初めて目にした読者の多くは、それが単独のモデルや企業の製品だと思うかもしれません。より正確には、これは **k2-fsa** のオープンソースエコシステムに由来します。基盤となる学習フレームワークは主に **icefall** で、端末側や多言語でのデプロイに向けた推論ランタイムは **sherpa-onnx** です。ManySpeech は、このエコシステムの中でさまざまな研究者やコミュニティが学習・公開したモデルを ONNX に変換し、`K2TransducerAsr` という推論カテゴリとしてまとめています。

したがって、K2TransducerAsr は「一つのモデル」ではなく、さまざまなモデルを収めた一群です。LSTM や Conformer もあれば、多数の **Zipformer** や Zipformer-CTC モデルもあります。英語や中国語だけでなく、広東語、タイ語、日本語、ロシア語、ベトナム語、韓国語なども含まれます。オンラインのストリーミング版もあれば、オフラインの非ストリーミング版もあります。ManySpeech の価値は、こうした sherpa-onnx / icefall に分散していた成果を同じ CLI とモデル命名に整理し、`--model` で直接切り替えられるようにした点にあります。

## 2. Transducer と Zipformer はそれぞれ何を解決するのか

### 2.1 Transducer：「聞きながら文字を出す」をモデル構造に組み込む

Transducer（RNN-T とその後続の変種）は通常、次の 3 つの部分から成ります。

- **Encoder**：音声フレームを音響表現に写像します。
- **Predictor / Decoder**：すでに出力したトークンに基づいて予測状態を維持します。
- **Joiner**：Encoder と Predictor の出力を組み合わせ、「次のトークンは何か」または「blank を出力して（聞き続ける）」を共同で予測します。

この構造は本質的にストリーミングに向いています。Encoder がチャンク単位で音声を受け取るだけで、Joiner はタイムステップに沿って新しいトークンを次々に生成でき、文全体の終了を待つ必要がありません。だからこそ Transducer は、マイクを使ったリアルタイム字幕、音声入力、音声コマンドに特に適しています。その代わり、デコード経路と学習目標は CTC より複雑です。ManySpeech のドキュメントで `ctc` という接尾辞が付く Zipformer モデルは、CTC のデコード目標を採用したもう一つの系統で、一般にシンプルかつ直接的ですが、Transducer 版と混同してはいけません。

### 2.2 Zipformer：Encoder をより速く、よりメモリ効率良く

Zipformer は k2-fsa チームが **ICLR 2024** に発表した Encoder 構造で、論文のタイトルは _Zipformer: A faster and better encoder for automatic speech recognition_（[arXiv:2310.11230](https://arxiv.org/abs/2310.11230)）です。論文の要旨によると、Conformer と比べた主な変更点は次のとおりです。

1. **U-Net に似たマルチスケール構造**：中間のいくつかの層をより低いフレームレートで演算し、計算量を減らします。
2. **再配置された Block 構造**：モジュールを増やしつつ、アテンションの重みを再利用して効率を高めます。
3. **BiasNorm**：LayerNorm を改良し、長さの情報をある程度保持できるようにします。
4. **SwooshR / SwooshL 活性化関数**：論文は Swish より優れていると報告しています。
5. **ScaledAdam オプティマイザ**：テンソルの現在のスケールに応じて更新をスケーリングし、より速い収束を助けます。

論文は LibriSpeech、AISHELL-1、WenetSpeech において、当時の他の先進的な ASR モデルと比べた効果を報告しています。強調しておきたいのは、これが**Encoder レベルでの研究結果**であり、ManySpeech のすべての `K2TransducerAsr` モデルにそのまま当てはまる統一的な精度の保証ではないという点です。Zipformer モデルによってパラメータ数、学習データ、言語、量子化の有無が異なるため、最終的には個別のモデルカードと自分のテストセットで判断する必要があります。

## 3. ManySpeech における K2TransducerAsr モデルの全体像

サイト内のモデル表は K2TransducerAsr をストリーミングと非ストリーミングの 2 グループに分けており、古典的な小型モデルから 2025～2026 年に新たに公開されたモデルまで、幅広いラインナップをカバーしています。用途に応じて次のように理解できます。

| ニーズ                      | 優先して見る系列                                  | 説明                                                             |
| :----------------------- | :---------------------------------------- | :------------------------------------------------------------- |
| 中国語/英語のマイクリアルタイム認識       | `k2transducer-zipformer-…-online-…`       | 中国語、英語、中英混在のオンラインモデルを含みます。一部は `large` / `xlarge` や `ctc` を伴います |
| 中国語のオフライン文字起こし           | `k2transducer-zipformer-…-zh…-offline-…`  | zipformer、WenetSpeech、multi-zh-hans などの学習版                     |
| 広東語、タイ語、日本語、ロシア語、ベトナム語など | 対応する言語サフィックスの非ストリーミングモデル                  | ManySpeech の表には多言語のオフラインモデルがあり、言語ごとに直接選べます                     |
| 低遅延の中英バイリンガル             | `x-asr-zh-en-160ms` / `480ms` を含むオンラインモデル | 2026 年に追加された項目です。名前に含まれるミリ秒数が遅延クラスの位置づけを示します                   |
| 2pass でリアルタイム性と精度を両立したい  | オンラインモデル 1 つ + オフラインモデル 1 つ               | `--model` と `--model2` でそれぞれ指定します                              |

サイト内の表には見落とされがちな点も記されています。ManySpeech の K2TransducerAsr は**通常、句読点もタイムスタンプもネイティブには出力しません**。そのため、すぐに高精度な文字単位の字幕を生成するモデルというよりは、リアルタイム認識エンジンそのものに向いています。CLI の既定の句読点モデルが結果に句読点を補います。SRT を生成する場合は、通常は VAD やストリーミングのチャンクによって作られる時間境界に頼ることになり、字幕の粒度と精度は実際の出力で判断してください。

## 4. ManySpeech で動かす

### 4.1 オンラインでのマイク認識

```bash
manyspeech asr -t online -i mic \
  --model k2transducer-zipformer-ctc-large-zh-onnx-online-yuekai-20250630
```

`-t online` をマイク入力と組み合わせると、話しながら文字を出す用途に適しています。ここでの `ctc-large-zh` は Zipformer-CTC のオンラインモデルです。Transducer の統一されたデコードフレームワークを重視するなら、表の中で `ctc` を含まない `k2transducer-zipformer-large-zh-…-online-…` 版に切り替えることもできます。遅延、リソース使用量、対象のアクセントでの精度を比較することがポイントです。

### 4.2 オフラインでのファイル文字起こし

```bash
manyspeech asr -t offline -i file -f "podcast_zh_en.wav" \
  --model k2transducer-zipformer-zh-en-onnx-offline-20231122
```

これは中英バイリンガルのオフラインモデルを使うコマンドです。長い音声では `-m chunk` を追加して ManySpeech に分割処理させることができますが、ManySpeech の chunk は推論のオーケストレーション層であり、モデル本来のストリーミング能力とは同じではありません。オフラインモデルは一度により多くの文脈を見られるため、通常はアーカイブや文字起こしに向いています。

### 4.3 2pass：オンラインの下書き + オフラインの精修

```bash
manyspeech asr -t 2pass -i mic \
  --model k2transducer-zipformer-ctc-large-zh-onnx-online-yuekai-20250630 \
  --model2 k2transducer-zipformer-zh-onnx-offline-wenetspeech-20230615
```

2pass の要点は「2 つのモデルが同時に話す」ことではありません。online モデルが低遅延の初回結果を担当し、offline モデルが utterance の終了後に同じ音声をより高品質に再スコアリング/再認識するという仕組みです。ManySpeech のパラメータ説明では、`--model2` が 2pass の補助モデルです。具体的な融合戦略と出力の更新動作は、デスクトップ端末や 2pass モードで実際に確認することをおすすめします。

## 5. 選定の提案：K2/Zipformer を選ぶとき

**適しているシーン：**

- **マイクでのリアルタイム字幕、音声入力、音声コマンド**が必要で、遅延に敏感な場合。
- **多言語・多地域のモデル**が必要で、言語ごとに異なるフレームワークを接続したくない場合。
- **ONNX / ONNX Runtime** を使って CPU、エッジデバイス、デスクトップ端末で実行したい場合。モデルごとに精度を検証することに納得できるなら選択肢になります。
- **Transducer と CTC、small/large/xlarge、量子化と非量子化**の遅延—精度のカーブを比較したい場合。

**そのまま当てはめるのが難しいシーン：**

- 高精度な文字単位のタイムスタンプと既成の字幕をモデルにネイティブ出力させたい場合。Paraformer timestamp、Whisper、Parakeet などタイムスタンプをネイティブにサポートするモデルを見るか、まず VAD/chunk 下での K2 の字幕効果を検証してください。
- 組み込みの句読点、リッチテキスト、ホットワードが必要な場合。K2TransducerAsr は ManySpeech の表ではこれらを得意としていないため、CLI の後処理に頼るか、SeACo-Paraformer などのモデルを別に選ぶ必要があります。
- 中国語のオフライン長音声だけを扱い、より成熟した既成の組み合わせを求める場合。Paraformer/FunASR や Fun-ASR シリーズのほうが手間が少ないかもしれません。K2 は、ストリーミングのパラメータやモデルのクラスを自分で調整する意欲のあるチームに向いています。

## 6. オープンソースの公開チャネルとライセンス

| リソース                                | アドレス                                                                                                                                           |
| :---------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| k2-fsa / icefall 学習フレームワーク          | [github.com/k2-fsa/icefall](https://github.com/k2-fsa/icefall)                                                                                 |
| k2-fsa / sherpa-onnx 推論ランタイム        | [github.com/k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)                                                                         |
| Zipformer オンラインモデル一覧（sherpa ドキュメント） | [Zipformer-transducer-based Models](https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/zipformer-transducer-models.html) |
| Zipformer 論文                        | [arXiv:2310.11230](https://arxiv.org/abs/2310.11230)                                                                                           |
| ManySpeech オフライン/オンラインモデル表          | [K2TransducerAsr シリーズ](/manyspeech/ja/models/asr/k2.md)                                                                                        |

K2 エコシステムにおけるコードとモデルのライセンスは統一されていません。icefall や sherpa-onnx はオープンソースプロジェクトですが、個々の事前学習モデルにはそれぞれの出所、学習データ、ライセンス表示がある場合があります。ManySpeech の ModelScope モデルページは変換版の実際の公開ページであり、商用利用の前にはモデルごとに確認する必要があります。「K2 ファミリーはすべて商用利用できる」と一括りに書くことはできません。

## 7. さらに読むために

1. Yao Z, Guo L, Yang X, et al. _Zipformer: A faster and better encoder for automatic speech recognition_\[C]. ICLR 2024. [https://arxiv.org/abs/2310.11230](https://arxiv.org/abs/2310.11230)。
2. k2-fsa. _icefall_\[EB/OL]. [https://github.com/k2-fsa/icefall](https://github.com/k2-fsa/icefall)、閲覧日：2026-12-22。
3. k2-fsa. _sherpa-onnx Pretrained Models_\[EB/OL]. [https://k2-fsa.github.io/sherpa/onnx/pretrained\_models/online-transducer/zipformer-transducer-models.html](https://k2-fsa.github.io/sherpa/onnx/pretrained_models/online-transducer/zipformer-transducer-models.html)、閲覧日：2026-12-22。
4. ManySpeech ドキュメント. _K2TransducerAsr シリー&#x30BA;_&#x3068;_典型的な使用例_\[EB/OL]. サイト内パス：`/models/asr/k2`、`/cli/usage/examples`、閲覧日：2026-12-22。

> 注記：本記事のアーキテクチャと論文のデータは ICLR 2024 の論文と k2-fsa 公式ドキュメントに基づいています。ManySpeech のモデル名、能力表、コマンドは本サイトのドキュメントに基づいています。k2-fsa エコシステムのモデル更新は頻繁なため、モデル一覧と利用可否は ManySpeech の現在のモデルページと各上流モデルカードを確認してください。
