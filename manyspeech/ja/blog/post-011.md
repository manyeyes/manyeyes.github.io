# WeNet と U2++：1つのモデルで、ストリーミングとオフラインの両方をどう両立させるか

## 1. プロジェクトの背景：「実運用」のために生まれた音声認識ツールキット

**WeNet** は WeNet オープンソースコミュニティが維持するエンドツーエンド音声認識ツールキットで、スローガンは _Production First and Production Ready_ です。最初の論文は INTERSPEECH 2021 で発表され、統一された **U2（Unified Two-pass）** フレームワークと組み込みランタイムを紹介しました。2022年の **WeNet 2.0** は、さらに U2++、n-gram/WFST デコード、コンテキストバイアス、統一 IO などの実運用向け機能を提案しました。

モデル構造だけに注目する多くの研究プロジェクトとは異なり、WeNet は最初から「実際の製品にどうデプロイするか」を中心に据えてきました。学習フレームワーク、ストリーミング/非ストリーミングの統一、C++ ランタイム、ONNX エクスポート、さらに言語モデルやホットワードバイアスまで、すべて実運用の導入を念頭に展開されています。これが ManySpeech モデルライブラリがその U2++ Conformer モデルを ONNX 変換の対象に選んだ理由でもあります。

ManySpeech が現在収録している WeNet モデルには：

- AISHELL 中国語、WenetSpeech 中国語、GigaSpeech 英語の U2++ Conformer；
- 上記主要モデルの **online / offline** の2種類のエクスポート；
- WenetSpeech の **INT8** 版（online と offline が各1つ）。

これらは WeNet が2021～2022年頃に公開した U2++ モデル資産であり、2026年の WeNet リポジトリにある全最新モデルではありません。この点を理解することが重要です。**ManySpeech の WeNet を選ぶことは、成熟して軽量、かつ古典的なストリーミング/非ストリーミング統一ソリューションのセットを選ぶことであり、WeNet の最新ランキングを追う唯一の入口ではありません。**

## 2. U2 と U2++：なぜ「双方向」の2回デコードが必要なのか

### 2.1 オリジナル U2：Encoder を共有し、2種類のデコード

伝統的なストリーミング ASR では、モデルは通常左から右へのアテンションのみを使い、因果性が未来のコンテキストの利用を制限します。オフラインモデルは完全な双方向コンテキストを使え、精度はしばしば良好ですがリアルタイム処理はできません。U2 の要点は：

- Encoder を共有；
- ストリーミング時は **CTC プレフィックス貪欲デコード** を使い、チャンクごとに出力して低遅延を実現；
- 非ストリーミング時は **Attention Decoder** で系列全体を再スコアリングし、より高い精度を実現；
- 同じモデルを、スイッチで2つのモードを切り替え可能。

これにより生産上の課題を解決しました。かつてはストリーミングモデルとオフラインモデルのセットをそれぞれ維持する必要がありましたが、今は1つの Encoder セットだけで済みます。もちろん、ストリーミングとオフラインで最終的に使うデコーダは異なり、性能と挙動も異なります。ManySpeech は現在 online と offline を別々の2つのモデルファイルにエクスポートしており、同じ ONNX ファイル内で動的に切り替えるわけではありません。

### 2.2 U2++：右から左へのアテンションデコーダを追加

U2++ の変更点は、従来の左から右への Attention Decoder に加えて、**右から左へのアテンションデコーダ**を追加したことです。論文の説明では、これにより未来のコンテキスト情報を共有 Encoder に導入でき、2回目のリサコアリング（rescoring）の品質を改善できます。WeNet 2.0 論文は、複数のコーパスで U2++ がオリジナルの WeNet に比べ最大約 **10% の相対的な認識性能向上** を達成したと報告しています。

WeNet 2.0 は同時に、いくつかの非常に「製品向け」の機能も追加しました：

- **n-gram 言語モデル + WFST Decoder**：大規模なテキストのみのコーパスをデコードに活用し、ドメイン適応能力を高める；
- **統一コンテキストバイアス（Contextual Biasing）**：連絡先や用語集などのユーザーコンテキストを利用して迅速に適応；
- **統一 IO**：大規模データの学習を支える；
- **U2++ 双方向デコード**：最終的なリサコアリング精度を向上。

これらは論文と公式リポジトリが示す 2.0 の更新です。ManySpeech の ONNX モデルで WFST、LM、コンテキストバイアスが有効かどうかは、変換の実装と CLI が公開するパラメータによって決まります。モデル表から見ると、ManySpeech が現在主に提供しているのはモデル自体の推論であり、ホットワードや言語モデルがあるからといって、ONNX 版がデフォルトで 2.0 の全コンポーネントを備えていると推論することはできません。

## 3. ManySpeech の WeNet モデルの選び方

サイト内のモデル表は比較的シンプルです：

| 言語 / 学習セット      | ストリーミング                                                                        | 非ストリーミング                                                                         |
| :-------------- | :----------------------------------------------------------------------------- | :------------------------------------------------------------------------------- |
| 中国語 AISHELL     | `wenet-u2pp-conformer-aishell-onnx-online-20210601`                            | `wenet-u2pp-conformer-aishell-onnx-offline-20210601`                             |
| 中国語 WenetSpeech | `…-wenetspeech-onnx-online-20220506`、`…-wenetspeech-int8-onnx-online-20220506` | `…-wenetspeech-onnx-offline-20220506`、`…-wenetspeech-int8-onnx-offline-20220506` |
| 英語 GigaSpeech   | `wenet-u2pp-conformer-gigaspeech-onnx-online-20210728`                         | `wenet-u2pp-conformer-gigaspeech-onnx-offline-20210728`                          |

選択の原則は直感的です：

- **標準中国語のリアルタイム入力**：WenetSpeech または AISHELL の online 版。前者は学習データが大きいですが、モデルサイズと所要時間も大きいため、まず INT8 で遅延を測定；
- **英語録音のオフライン文字起こし**：GigaSpeech offline；
- **比較的長い中国語録音**：WenetSpeech offline + デフォルト VAD + `-m chunk`；
- **低リソースまたは素早い試用が必要**：AISHELL モデルは小さく、AISHELL の朗読スタイルへのドメイン適応が合う場合は適しているかもしれません。ただし、アクセント、ノイズ、自由な会話については、WenetSpeech 版と同じ程度に良いとそのまま仮定しないでください。

ManySpeech の表では WeNet モデルは**ネイティブに句読点を出力せず、ネイティブにタイムスタンプも出力しません**。実際に使う際には、CLI のデフォルトの PUNC モデルが句読点を補います。字幕が必要な場合は、文字レベルのアライメントがないことを明確に認識し、VAD や chunk の境界をそのまま正確な字幕タイムスタンプとして扱ってはいけません。

## 4. ManySpeech で WeNet を使う

```bash
# 中国語のマイクリアルタイム認識：WenetSpeech U2++ online INT8 版
manyspeech asr -t online -i mic \
  --model wenet-u2pp-conformer-wenetspeech-int8-onnx-online-20220506

# 中国語の長音声オフライン認識：WenetSpeech U2++ offline INT8 版
manyspeech asr -t offline -i file -f "lecture_zh.wav" \
  --model wenet-u2pp-conformer-wenetspeech-int8-onnx-offline-20220506

# 英語のファイル認識：GigaSpeech U2++ offline
manyspeech asr -t offline -i file -f "talk_en.wav" \
  --model wenet-u2pp-conformer-gigaspeech-onnx-offline-20210728
```

初めて `--model` で指定したモデルを使うとき、ManySpeech は ModelScope から対応するモデルパッケージをダウンロードしてキャッシュします。U2++ の「同一モデルで両方を兼ねる」という理念を ManySpeech で1つのモデル共通に実現できるか先に検証したい場合は、現在の CLI が同じ ONNX ファイルを online と offline の両方に使えるか確認する必要があります。既存のモデル表からは、2つのモードそれぞれに独立したモデル名が用意されているため、表に従って個別に選ぶことをお勧めします。

## 5. 今日における WeNet の位置づけ：向いている人、向いていない人

**適している：**

- **中国発のオープンソースで、ドキュメントと論文が揃い、オフライン配備可能な**中英語 ASR ベースラインが必要な場合；
- 中国語のリアルタイム字幕、音声入力、長時間音声文字起こしの教育・エンジニアリングプロトタイプ；
- 低リソース CPU 配備：U2++ Conformer モデルは規模が適度で、INT8 と組み合わせると性能ベースラインの確立に適しています；
- 「ストリーミング CTC + オフライン Attention リサコアリング」のような統一 two-pass アーキテクチャを理解したい開発者。

**注意が必要な点：**

- **2026年の最新モデルランキングではありません**：ManySpeech が収録する WeNet の重みは古めです。精度に高い要求がある場合は、Fun-ASR、FireRedASR、Paraformer などのより新しいモデルも併せて比較してください；
- **ネイティブのタイムスタンプはありません**：WeNet の表にはタイムスタンプ機能の記載がありません。精密な字幕作成には追加の強制アライメントツールを用意するか、タイムスタンプ対応モデルに切り替える必要があります；
- **2026年の公式 WeNet リポジトリは拡張されています**：公式は現在より多くのモデルとデプロイ経路に対応しています（README には `paraformer`、`firered`、`whisper-large-v3` などのモデル名が出現します）。しかしこれは ManySpeech の WeNet シリーズも同様に更新されていることを意味しません；
- **ライセンスはモデルごとに確認が必要**：WeNet リポジトリは Apache 2.0 ですが、事前学習モデルは出所と条件がそれぞれ異なる場合があり、ModelScope の変換版も個別に確認する必要があります。

## 6. オープンソースの入手先と論文

| リソース                       | アドレス                                                                                                                                                                |
| :------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| WeNet 公式 GitHub            | [github.com/wenet-e2e/wenet](https://github.com/wenet-e2e/wenet)                                                                                                    |
| WeNet ドキュメント               | [wenet-e2e.github.io/wenet](https://wenet-e2e.github.io/wenet)                                                                                                      |
| WeNet 論文（Interspeech 2021） | [WeNet: Production Oriented Streaming and Non-streaming End-to-End Speech Recognition Toolkit](https://www.isca-archive.org/interspeech_2021/yao21_interspeech.pdf) |
| WeNet 2.0 論文               | [arXiv:2203.15455](https://arxiv.org/abs/2203.15455)                                                                                                                |
| ManySpeech WeNet モデル表      | [WeNet シリーズ](/manyspeech/ja/models/asr/wenet.md)                                                                                                                    |

WeNet のコードリポジトリは Apache 2.0 を採用しています。サイト内の ManySpeech WeNet モデルはコミュニティによる ONNX エクスポートであり、具体的な著作権と利用条件は [ModelScope モデルページ](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-int8-onnx-online-20220506) を基準にしてください。

## 7. 参考資料

1. Yao Z, Wu D, Wang X, et al. _WeNet: Production Oriented Streaming and Non-streaming End-to-End Speech Recognition Toolkit_\[C]. Interspeech 2021. [https://www.isca-archive.org/interspeech\_2021/yao21\_interspeech.pdf](https://www.isca-archive.org/interspeech_2021/yao21_interspeech.pdf)。
2. Zhang B, Wu D, Peng Z, et al. _WeNet 2.0: More Productive End-to-End Speech Recognition Toolkit_\[EB/OL]. arXiv:2203.15455, 2022. [https://arxiv.org/abs/2203.15455](https://arxiv.org/abs/2203.15455)。
3. WeNet オープンソースコミュニティ. _WeNet_ GitHub README\[EB/OL]. [https://github.com/wenet-e2e/wenet](https://github.com/wenet-e2e/wenet)、参照日：2026-12-22。
4. ManySpeech ドキュメント. _WeNet シリーズ_\[EB/OL]. サイト内パス：`/models/asr/wenet`、参照日：2026-12-22。

> 注記：WeNet/U2++ のアーキテクチャと論文の結論は原著論文および公式リポジトリに基づきます。ManySpeech のモデル名、機能表、コマンドは当サイトのモデルドキュメントに基づきます。ManySpeech の WeNet モデルは特定の歴史的バージョンの ONNX エクスポートであり、WeNet 上流の2026年の全機能と混同すべきではありません。
