# Whisper と Distil-Whisper：多言語認識の古典的ベースラインを、ONNX で正しく選ぶには

## 1. プロジェクトの背景：大規模弱教師あり学習がもたらした汎用音声モデル

**Whisper** は OpenAI が2022年9月に公開した汎用音声認識モデルシリーズで、論文のタイトルは _Robust Speech Recognition via Large-Scale Weak Supervision_（[arXiv:2212.04356](https://arxiv.org/abs/2212.04356)）です。中心的な考え方は、インターネット上の大量のノイズを含む音声—テキストペアを使って **弱教師あり学習** を行い、規模を **680,000時間** に拡大することで、強いゼロショット汎化能力を得ることです。公式モデルカードによれば、これらのデータのうち約65%（43.8万時間）が英語音声に英語テキストを付けたもの、約18%（12.6万時間）が非英語音声に英語テキストを付けたもの、残りの約17%（11.7万時間）が非英語音声にその言語のテキストを付けたもので、98の異なる言語をカバーします。

公式コードとモデル重みはともに **MIT License** を採用しています。これにより Whisper は、ここ数年のローカル音声文字起こし、字幕ツール、多言語プロトタイプのデフォルトのベースラインのひとつとなりました。ManySpeech も Whisper の ONNX 版を提供し、さらに `kv` キャッシュ、INT8 量子化、いくつかのコミュニティファインチューニング版を追加しています。

## 2. 6段階のモデルと2つの重要な分岐

公式 README に記載されたモデル仕様は以下のとおりです：

| モデル      |       パラメータ数（README）      |     英語専用    | 多言語 | 説明                      |
| :------- | :-----------------------: | :---------: | :-: | :---------------------- |
| `tiny`   |            39 M           |  `tiny.en`  |  ✓  | 最小・最速。低リソースや素早い下書きに適する  |
| `base`   |            74 M           |  `base.en`  |  ✓  | tiny よりやや安定。エッジの一般的な出発点 |
| `small`  |           244 M           |  `small.en` |  ✓  | 精度と速度の一般的な折衷            |
| `medium` |           769 M           | `medium.en` |  ✓  | より高い精度だが、リソース消費が明らかに増加  |
| `large`  |           1550 M          |      —      |  ✓  | オリジナルの多言語大規模モデル         |
| `turbo`  | 公式のページにより 798M / 809M と表記 |      —      |  ✓  | large-v3 の推論高速化最適化版     |

注意すべき落とし穴：

1. **`.en` は単に「より強力な英語版」ではありません**：公式の説明によれば、`.en` モデルは英語専用タスクでより良好で、特に tiny/base で顕著です。ただし混在言語や非英語が必要な場合は多言語モデルを使うべきです。
2. **`turbo` は翻訳モデルではありません**：公式 README は、turbo が翻訳タスク用に学習されていないため、`--task translate` を指定しても元の言語が返ると明記しています。非英語から英語への翻訳が必要な場合は、`medium` / `large` などの多言語モデルを使ってください。
3. **`large-v3` と `large-v2` は異なります**：公式モデルカードには large-v2 が2022年12月、large-v3 が2023年11月、turbo が2024年9月にリリースされたと記録されています。ManySpeech の表には v1、v2、v3 それぞれの ONNX ファイルが列挙されているので、単に `whisper-large` と書かないでください。

## 3. アーキテクチャと学習：多タスクを1つのモデルに収められる理由

公式 README は Whisper を Transformer の系列対系列（Encoder-Decoder）モデルと説明し、多言語音声認識、音声翻訳、話し言葉の言語識別、音声活動検出という複数の音声処理タスクで同時に学習するとしています。これらのタスクは特殊トークンのタスク指定子で統一的に表現され、Decoder がトークン系列を予測します。この結果、Whisper は転写できるだけでなく、「言語は何か」「音声かどうか」「英語に翻訳するか」といった判断もモデル内部で行えます。

しかし「多タスク学習」は利用上の境界ももたらします。ManySpeech は現在ローカル音声認識 CLI で、主に公開しているのは ASR 転写能力です。Whisper 上流が翻訳に対応しているからといって、`manyspeech asr` がすでに翻訳パラメータや同等品質の翻訳出力を提供していると想定してはいけません。翻訳タスクを使う場合は、公式の openai-whisper または対応する ONNX 推論スクリプトで別途検証すべきです。

Whisper のもうひとつの古典的な実装上の詳細は **30秒のスライディングウィンドウ** です。`transcribe()` は音声全体を30秒のウィンドウに分割し、各ウィンドウの結果を自己回帰的に予測します。これが一部の非自己回帰モデルより遅い理由であり、長時間音声、無音、ウィンドウをまたぐコンテキストに敏感な理由でもあります。ManySpeech は ONNX 推論レイヤーで VAD、chunk、KV Cache などの最適化によりこれらの問題を緩和していますが、モデル自体の構造がストリーミングリアルタイムモデルになったわけではありません。

## 4. Distil-Whisper：大規模モデルをより高速な英語転写器に蒸留する

**Distil-Whisper** は Hugging Face チームが提案した蒸留版で、公式リポジトリと論文は [github.com/huggingface/distil-whisper](https://github.com/huggingface/distil-whisper) と [arXiv:2311.00430](https://arxiv.org/abs/2311.00430) です。公式 README によれば、英語 ASR において：

- Whisper 教師モデルより **約6倍高速**；
- モデルサイズを約 **49%** 縮小；
- 分布外データで単語誤り率が教師モデルとの差 **1%以内**；
- **MIT** ライセンスを採用。

その学習方法は決して神秘的なものではありません。Whisper の Encoder をコピーして固定し、教師モデルの最初と最後の2層から初期化した Decoder だけを残し、教師モデルが生成した大規模な擬似ラベルを使って、KL ダイバージェンスと交差エントロピーで知識蒸留を行います。公式は、学習に約22,000時間の擬似ラベル音声を使用し、WER で教師モデルが誤転写した断片や幻覚を生成した断片をフィルタリングしたと報告しています。

Distil-Whisper の重要な境界は **英語音声認識のみを対象としている** ことです。公式 README は明確に、多言語シーンでは OpenAI の Whisper Turbo を使うべきであり、Distil-Whisper を多言語モデルとして扱うべきではないと勧めています。ManySpeech の表に現れる `distil-whisper-large-v2-multi-hans-onnx`、`distil-whisper-small-cantonese-onnx-…` などはコミュニティのファインチューニング/変換版であり、公式の英語 Distil-Whisper の能力と結論と直接同一視することはできません。使用前に出所、ライセンス、対象言語の精度をそれぞれ確認する必要があります。

## 5. ManySpeech の Whisper シリーズの選び方

サイト内モデル表の構成は明確です：

- **Tiny / Small / Medium**：それぞれ標準の多言語版、一部の英語専用版、一部の INT8/KV 最適化版；
- **Large**：v1、v2、v3、v3-turbo、および中国語ファインチューニングの印がある版（例：`…-zh-onnx`、`…-belle-20241016`）；
- **Distil-Whisper**：small/medium/large-v2/large-v3 の英語 ONNX 版、およびいくつかのコミュニティの多言語/広東語ファインチューニング；
- 表には広東語 Whisper small/medium などのコミュニティ版も列挙されています。

以下のコマンドは最も一般的な3つのルートをカバーします：

```bash
# 1) 軽量な多言語下書き：tiny の KV 最適化版
manyspeech asr -t offline -i file -f "voice_note_multilingual.wav" \
  --model whisper-tiny-onnx-kv

# 2) 多言語の高品質文字起こし + 字幕：large-v3
manyspeech asr -t offline -i file -f "interview_multilingual.wav" \
  --format srt --model whisper-large-v3-onnx

# 3) 英語の高スループットオフライン文字起こし：Distil-Whisper large-v3
manyspeech asr -t offline -i file -f "english_podcast.wav" \
  --format srt --model distil-whisper-large-v3-en-onnx
```

ManySpeech ドキュメントの Whisper シリーズはデフォルトで句読点とタイムスタンプを持ち、SRT、VTT などの形式の出力に対応しています。`kv` 接尾辞は KV Cache を有効にした推論最適化エクスポートを示し、`int8` は量子化版を示します。実際の高速化とメモリ使用量はプロセッサ、スレッド数、モデルサイズの影響を受けるため、現在のマシンで同じ音声を使って RTF と結果の一貫性をそれぞれ測定することをお勧めします。

## 6. 選定の推奨と注意点チェックリスト

**Whisper を優先すべきとき：**

- **広い多言語カバレッジ** が必要で、特にマイナー言語、混合言語、ゼロショットのシーン；
- 成熟したタイムスタンプと字幕のワークフローが必要で、オフライン/バッチ処理を受け入れられる；
- 1つのモデルで言語識別と転写を同時に行いたい、または公式タスクに基づいて翻訳を研究したい；
- 多言語プロジェクトの **汎用ベースライン** を作り、Paraformer、Parakeet、Fun-ASR、Cohere などの専用モデルと比較したい。

**Distil-Whisper を選ぶとき：**

- 対象音声が **英語に確定** していて、速度と VRAM/メモリをより重視する；
- すでに Whisper パイプラインがあり、近似的な drop-in 代替として使いたい；
- 公式の蒸留版を重視する場合は、`distil-large-v3` / `distil-small.en` など上流が明確に列挙したモデルを優先し、ManySpeech のコミュニティ改変版は個別に評価する。

**リリース前に必ず注意すべき点：**

- **幻覚は公式が明示する限界**：Whisper モデルカードは、弱教師あり学習が音声で実際には話されていないテキストを生成することがあり、系列対系列構造も反復を生じやすいと指摘しています。低資源言語、無音、ノイズではより深刻になる可能性があります。ManySpeech のデフォルトの VAD とチャンクは緩和に役立ちますが、抜き取り検査の代わりにはなりません。
- **言語による性能差が大きい**：公式モデルカードには、約10言語が強い ASR 結果を持ち、低資源言語では明らかに低下すると書かれています。「98/99言語に対応」だからといって、すべての言語が同等に使えると仮定してはいけません。
- **ライセンスは変換版を確認**：OpenAI のオリジナル重みと公式 Distil-Whisper は MIT です。ManySpeech のコミュニティファインチューニング（Cantonese、Belle、多言語 Distil など）は第三者由来の可能性があり、重みのライセンスと出所を個別に確認する必要があります。
- **turbo を翻訳に使わない**：公式 README の明確な制限です。翻訳が必要な場合は medium/large を使い、推論ツールが実際にそのタスクを公開しているか確認してください。

## 7. リソースとライセンス

| リソース                    | アドレス                                                                                   |
| :---------------------- | :------------------------------------------------------------------------------------- |
| Whisper 公式 GitHub       | [github.com/openai/whisper](https://github.com/openai/whisper)                         |
| Whisper 公式モデルカード        | [model-card.md](https://github.com/openai/whisper/blob/main/model-card.md)             |
| Whisper 論文              | [arXiv:2212.04356](https://arxiv.org/abs/2212.04356)                                   |
| Distil-Whisper 公式リポジトリ  | [github.com/huggingface/distil-whisper](https://github.com/huggingface/distil-whisper) |
| Distil-Whisper 論文       | [arXiv:2311.00430](https://arxiv.org/abs/2311.00430)                                   |
| ManySpeech Whisper モデル表 | [Whisper シリーズ](/manyspeech/ja/models/asr/whisper.md)                                   |

## 8. 参考資料

1. Radford A, Kim J W, Xu T, et al. _Robust Speech Recognition via Large-Scale Weak Supervision_\[EB/OL]. arXiv:2212.04356, 2022. [https://arxiv.org/abs/2212.04356](https://arxiv.org/abs/2212.04356)。
2. OpenAI. _Whisper_ GitHub README と Model Card\[EB/OL]. [https://github.com/openai/whisper](https://github.com/openai/whisper)、[model-card.md](https://github.com/openai/whisper/blob/main/model-card.md)、参照日：2026-12-22。
3. Gandhi S, von Platen P, Rush A M. _Distil-Whisper: Robust Knowledge Distillation via Large-Scale Pseudo Labelling_\[EB/OL]. arXiv:2311.00430, 2023. [https://arxiv.org/abs/2311.00430](https://arxiv.org/abs/2311.00430)。
4. Hugging Face. _Distil-Whisper_ GitHub README\[EB/OL]. [https://github.com/huggingface/distil-whisper](https://github.com/huggingface/distil-whisper)、参照日：2026-12-22。
5. ManySpeech ドキュメント. _Whisper シリーズ_\[EB/OL]. サイト内パス：`/models/asr/whisper`、参照日：2026-12-22。

> 注記：Whisper と Distil-Whisper のパラメータ数、学習データ、論文の結論、タスクの制限、ライセンスは OpenAI / Hugging Face の公式 README、Model Card、論文に基づきます。ManySpeech の ONNX 名、KV/INT8 バージョン、コミュニティファインチューニング、機能表は当サイトのドキュメントに基づきます。公式 README と Model Card では turbo のパラメータ数の表記に微妙な差異があるため、本記事では併記しています。
