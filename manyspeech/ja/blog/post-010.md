# Parakeet-TDT：NVIDIA の 0.6B 高スループット音声認識ファミリー、速さと正確さはどう両立するか

## 1. プロジェクトの背景：NVIDIA NeMo の音声モデルライン

**Parakeet** は NVIDIA NeMo チームが発表した一連の自動音声認識モデルで、英語、多言語、さまざまなパラメータ規模をカバーしています。Canary シリーズとともに、NVIDIA がオープンソース音声モデルと Riva/NIM サービスで重点的に紹介しているモデルファミリーです。2025年6月、NVIDIA は技術ブログで Parakeet TDT 0.6B v2 が **平均 WER 6.05%** と **3386.02 RTFx** で Hugging Face Open ASR Leaderboard の首位に立ったと述べました。同年8月には、25種のヨーロッパ言語に対応する v3 が公式に公開されました。

ManySpeech はこれらのモデルを ONNX に変換しており、現在の表では以下を確認できます：

- `parakeet-tdt-0.6b-v2-en-onnx` と INT8 版：英語、0.6B；
- `parakeet-tdt-0.6b-v3-multilingual-onnx` と INT8 版：25種のヨーロッパ言語、0.6B；
- `parakeet-tdt_ctc-110m-en-onnx` と INT8 版：英語、約110Mの TDT-CTC ハイブリッドモデル；
- `parakeet-tdt_ctc-0.6b-ja-onnx` と INT8 版：日本語、0.6Bのハイブリッドモデル。

これが示すのは、Parakeet は ManySpeech において単一モデルではなく、「英語の高精度」「多言語」「超高スループット」という3つの製品ラインであるということです。以下では公式資料が最も充実している **TDT 0.6B v2 / v3** を主軸にし、ManySpeech のその他の派生版を補足します。

## 2. アーキテクチャ：FastConformer + TDT が速く、かつ正確である理由

### 2.1 FastConformer エンコーダ

Parakeet v2 / v3 は **FastConformer エンコーダ + TDT（Token-and-Duration Transducer）デコーダ** を採用しています。FastConformer は Conformer の効率化版で、NVIDIA が論文 _Fast Conformer with Linearly Scalable Attention for Efficient Speech Recognition_ で提案しました。重点は、より効率的なダウンサンプリングとアテンション設計により、長い音声のエンコードに必要な計算コストを下げることです。ユーザーにとっての直感的な結果は、同じハードウェアでより高いスループットで長時間の録音を処理できることです。

### 2.2 TDT：「次の単語」だけでなく「どれだけの長さ話すか」も予測する

従来の Transducer は各ステップでトークンまたは blank のどちらかを予測します。TDT は出力を **token + duration** の同時予測としてモデル化します。1回の予測で「次のトークンは何か」だけでなく、そのトークンが何フレームを占めるかも予測します。NVIDIA の TDT 論文の考え方によれば、これにより大量の blank 予測をスキップでき、デコードステップ数を減らして推論速度を高められます。

これが ManySpeech ドキュメントが v2/v3 を「非ストリーミング」モデルと呼ぶ理由でもあります。これらは主に、完全な音声に対する高精度・高スループットの認識を対象としており、マイクからのストリーミング字幕向けではありません。ただし ManySpeech では VAD/chunk で長時間音声を分割して処理する構成を組めます。実際の分割方法は遅延と境界品質を変えます。

## 3. v2 と v3：英語のフラッグシップと25言語への拡張

| 項目         | Parakeet-TDT 0.6B v2                                                                | Parakeet-TDT 0.6B v3                              |
| :--------- | :---------------------------------------------------------------------------------- | :------------------------------------------------ |
| パラメータ規模    | 約 600M                                                                              | 約 600M                                            |
| 言語         | 英語                                                                                  | 25種のヨーロッパ言語、自動言語検出に対応                             |
| 句読点と大文字小文字 | 対応                                                                                  | 対応                                                |
| タイムスタンプ    | 単語レベル/文字レベル/セグメントレベル（公式）                                                            | 単語レベルとセグメントレベル（公式モデルカード）                          |
| 長時間音声      | 公式は全アテンションで最大約24分のセグメントを1回で処理可能と主張                                                  | 公式カードでは A100 80GB の全アテンションで最長24分、ローカルアテンションで最長3時間 |
| ライセンス      | 現行 NVIDIA NIM カードでは NVIDIA Community Model License（初期の Hugging Face カードは CC-BY-4.0） | NVIDIA Open Model License                         |
| リリース       | 2025年5月                                                                             | 2025年8月14日                                        |

v3 の25言語には、ブルガリア語、クロアチア語、チェコ語、デンマーク語、オランダ語、英語、エストニア語、フィンランド語、フランス語、ドイツ語、ギリシャ語、ハンガリー語、イタリア語、ラトビア語、リトアニア語、マルタ語、ポーランド語、ポルトガル語、ルーマニア語、スロバキア語、スロベニア語、スペイン語、スウェーデン語、ロシア語、ウクライナ語が含まれます。**注意：この25言語には中国語、日本語、韓国語は含まれていません。** ManySpeech に別途記載されている日本語の0.6Bハイブリッドモデルは独立した項目であり、v3 の多言語という説明をそれに当てはめることはできません。

v3 の公式モデルカードは、学習データに関する重要な説明も示しています。**Granary** 多言語コーパスに基づき、NeMo ASR Set 3.0 の人手文字起こしデータを組み合わせています。学習には約66万時間の Granary 擬似ラベルデータと1万時間の人手文字起こしデータを使用し、さらに約7,500時間の高品質な人手文字起こしデータで第2段階のファインチューニングを行いました。このデータにより、v3 は英語だけでなく主要なヨーロッパ言語を自動検出できます。推論時に「今話されているのはドイツ語かフランス語か」を明示的に教える必要はありません。

## 4. 公式ベンチマークをどう読むか

### 4.1 v2：WER 6.05%、RTFx 3386.02

NVIDIA の2025年6月の技術ブログには明確にこう書かれています：

- Parakeet TDT 0.6B v2 の Hugging Face Open ASR Leaderboard での平均 WER は **6.05%**；
- スループット指標の RTFx は **3386.02** で、「代替案より50倍速い」というマーケティング表現も使われています；
- 公式は単語レベルタイムスタンプ、楽曲の歌詞書き起こし、句読点などの機能も強調しています。

これらの指標は特定の評価セットと NVIDIA のハードウェア・ソフトウェアスタックで得られたものです。RTFx は特に batch、GPU、デコード実装、ランタイムの影響を受けるため、**お使いのノート PC の CPU での加速比に比例換算することはできません**。ManySpeech の ONNX CPU 版では、3386 という数値をそのまま当てはめるのではなく、実際の遅延とメモリに注目すべきです。

### 4.2 v3：多言語ベンチマーク 6.34%、ただし言語間の差が大きい

v3 の公式モデルカードが報告する Hugging Face Open ASR Leaderboard 英語サブセットの平均 WER は **6.34%** です。Fleurs、MLS、CoVoST の多言語評価では、平均 WER がそれぞれ **11.97%、7.83%、11.98%** です。言語間の差は明白で、ドイツ語は Fleurs で 5.04% なのに対し、ラトビア語は 22.84% です。したがって、製品の選定では全体平均だけを見るのではなく、対象言語の公式の個別値を確認するか、直接ローカル評価を行う必要があります。

## 5. ManySpeech で Parakeet を使う

ManySpeech の Parakeet モデルはすべてオフライン認識です。表では v2/v3 が句読点とタイムスタンプに対応すると記載されており、INT8 版はサイズが小さく、速度も速くなります。よく使うコマンド：

```bash
# 英語の長音声 / 高精度ベースライン：v2 INT8
manyspeech asr -t offline -i file -f "english_podcast.wav" --format srt \
  --model parakeet-tdt-0.6b-v2-en-int8-onnx

# 欧州多言語：v3 INT8。モデル表では自動言語識別に対応
manyspeech asr -t offline -i file -f "european_meeting.wav" --format json \
  --model parakeet-tdt-0.6b-v3-multilingual-int8-onnx

# よりリソースの厳しい英語シーン：110M ハイブリッドモデルを試す
manyspeech asr -t offline -i file -f "english_notes.wav" \
  --model parakeet-tdt_ctc-110m-en-int8-onnx
```

ManySpeech では `--format srt` / `json` により時間情報付きの出力を得られますが、字幕の最終的な実用性は音声とタイムスタンプの粒度によって決まります。長時間の会議では、ManySpeech のデフォルトの VAD が先に音声を分割し、それを Parakeet に渡します。`-m chunk` によるチャンク処理も可能です。公式の「2時間の長時間音声を一度に処理する」ローカルアテンション能力を再現したい場合は、ManySpeech の現行 ONNX エクスポートが対応する長コンテキスト設定をサポートしているか確認する必要があります。公式の NeMo モデルカードだけを見て判断してはいけません。

## 6. 選定とデプロイの推奨

**Parakeet を優先すべきシーン：**

- **英語の高スループットなオフライン文字起こし**：ポッドキャスト、インタビュー、会議、字幕制作；
- **ヨーロッパの多言語会議**：自動言語検出、句読点、大文字小文字が必要で、主にフランス語、ドイツ語、スペイン語、イタリア語、ロシア語、ウクライナ語などを使う場合；
- **GPU でバッチ処理の本番運用を行いたい場合**：NVIDIA 公式スタックのスループット優位は明らかで、必要に応じて NeMo / Riva を選べます；
- **CPU/エッジデバイスで ONNX 推論を行いたい場合**：ManySpeech の INT8/FP32 エクスポートが参入障壁の低い経路を提供しますが、自身のハードウェアで RTF とメモリを再測定してください。

**注意が必要な点：**

- **中国語、日本語、韓国語は v3 の25言語に含まれていません**。中国語では Fun-ASR、Paraformer、FireRedASR などを確認してください。日本語は ManySpeech の `parakeet-tdt_ctc-0.6b-ja` を個別に検証できますが、v3 と混同しないでください；
- **ライセンスはバージョンと配布経路により異なります**：現行の NVIDIA NIM カードでは v2 が NVIDIA Community Model License、v3 が NVIDIA Open Model License と記載されています。一方、110M 英語版と 0.6B 日本語版の公式 Hugging Face カードは CC-BY-4.0 です。以前の v2 Hugging Face カードは CC-BY-4.0 と記載し、ManySpeech の古い概要表ではハイブリッド版を Apache 2.0 と書いていました。実際にダウンロードするバージョンの公式モデルカードと ModelScope モデルページを必ず確認してください；
- **句読点・タイムスタンプ機能は出力形式と同義ではありません**：ManySpeech の `--format` とモデル機能は併せて確認が必要です。例えばモデルがネイティブにタイムスタンプを持たない場合、SRT 出力はネイティブのアライメントではなくセグメンテーションに依存する可能性があります；
- **長時間音声の VRAM/メモリ**：公式の「24分/3時間」は、指定 GPU とアテンションモードでのテスト上限であり、ManySpeech CPU ONNX のデフォルト能力と同等ではありません。

## 7. リソースとライセンス

| リソース                          | アドレス                                                                                                                                                                                      |
| :---------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| NVIDIA 技術ブログ（v2 のリリースとランキング）  | [NVIDIA Speech AI Models Deliver Industry-Leading Accuracy and Performance](https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/) |
| Parakeet TDT 0.6B v3 公式モデルカード | [build.nvidia.com/nvidia/parakeet-tdt-0\_6b/modelcard](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard)                                                                       |
| Parakeet TDT 0.6B v2 公式モデルカード | [build.nvidia.com/nvidia/parakeet-tdt-0\_6b-v2/modelcard](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b-v2/modelcard)                                                                 |
| NVIDIA NeMo オープンソースリポジトリ      | [github.com/NVIDIA/NeMo](https://github.com/NVIDIA/NeMo)                                                                                                                                  |
| ManySpeech Parakeet モデル表      | [Parakeet シリーズ](/manyspeech/ja/models/asr/parakeet.md)                                                                                                                                    |

## 8. 参考資料

1. Margolin A, Motamedi M, Koluguri N R. _NVIDIA Speech AI Models Deliver Industry-Leading Accuracy and Performance_\[EB/OL]. NVIDIA Technical Blog, 2025-06-04. [https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/](https://developer.nvidia.com/blog/nvidia-speech-ai-models-deliver-industry-leading-accuracy-and-performance/)、参照日：2026-12-22。
2. NVIDIA. _Model Card: parakeet-tdt-0.6b-v3_\[EB/OL]. [https://build.nvidia.com/nvidia/parakeet-tdt-0\_6b/modelcard](https://build.nvidia.com/nvidia/parakeet-tdt-0_6b/modelcard)、参照日：2026-12-22。
3. NVIDIA. _Parakeet TDT 0.6B v2_\[EB/OL]. Hugging Face. [https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2)、参照日：2026-12-22。
4. ManySpeech ドキュメント. _Parakeet シリーズ_\[EB/OL]. サイト内パス：`/models/asr/parakeet`、参照日：2026-12-22。

> 注記：本記事のパラメータ数、言語、学習データ、ライセンス、ベンチマークの数値は NVIDIA の公式技術ブログとモデルカードに基づきます。ManySpeech のエクスポート名、機能表、コマンドは当サイトのドキュメントに基づきます。NVIDIA の公式モデルカードは更新が頻繁で、特にライセンスと長時間音声の能力については、実際にダウンロードしたバージョンのモデルカードを基準にしてください。
