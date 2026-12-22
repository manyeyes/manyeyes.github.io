# MedASR：Google の 105M 医療ディクテーションモデル、そしてローカル導入前に必ず押さえるべき境界

## 1. プロジェクト背景：医療口述のために生まれた専用 ASR

MedASR は **Google Research** が発表した医療向けの音声テキスト変換モデルで、**Health AI Developer Foundations（HAI-DEF）** シリーズに属します。Google は 2026 年初めに MedGemma 1.5 を紹介したのと同じ研究ブログ記事の中で MedASR を発表しました。医療ディクテーションや臨床文書などの音声アプリを開発するための基盤モデルとして位置づけられています。モデルカードが示すより完全な技術報告は、2026 年のプレプリント（[arXiv:2605.16555](https://arxiv.org/abs/2605.16555)）です。

これを「医療シーン向けの専用語彙集」と理解するのは正確ではありません。MedASR は完全な音響—テキストモデルであり、匿名化された医師の口述データで学習され、放射線科、内科、家庭医学などの診療科のディクテーションにおける医学术語と実際の口述パターンを重点的に改善しています。汎用 ASR との関係は、「専門医」と「総合診療医」の関係に近いと言えます。汎用モデルは幅広くカバーし、専用モデルは対象シーンでより細やかに対応しますが、他の言語や汎用シーンを自動的にこなせるわけではありません。

## 2. モデル概要と能力の境界

Google HAI-DEF のモデルカードと公式ブログによれば、MedASR の公開仕様は次のようにまとめられます。

| 項目      | 公式情報                                                                          |
| :------ | :---------------------------------------------------------------------------- |
| 開発元     | Google Research / Health AI Developer Foundations                             |
| パラメータ数  | 105M                                                                          |
| アーキテクチャ | **Conformer** ベースの音声→テキストモデル                                                  |
| 入力      | モノラル音声、16 kHz、int16 波形                                                        |
| 出力      | プレーンテキストの文字起こし（text-only）                                                     |
| 言語      | 英語。医療ディクテーションと転記向け                                                            |
| 学習データ   | 約 5,000 時間の匿名化された医師の口述。放射線科、内科、家庭医学など複数の診療科をカバー                               |
| ライセンス   | HAI-DEF 条項（Hugging Face のモデルカードでは `other` と表記）。Apache/MIT のような一般的な寛容ライセンスではない |

上記の「105M、Conformer、16 kHz モノラル、5,000 時間、英語の医療ディクテーション」は、公式モデルカードと Google のブログが示している内容です。モデルカードは同時に、MedASR を**出発点となるモデル**と位置づけ、開発者がこれをベースに自分の臨床業務へさらに適応させることを促しています。すべての病院、すべての診療科、すべてのアクセントに対してそのまま本番利用できると主張しているわけではありません。

さらに注意すべき点があります。ManySpeech/ModelScope の `medasr-onnx` はコミュニティによる変換版です。その入出力の約束事、量子化方式、下流での再配布条件は ManySpeech のモデルページを確認してください。公式の元モデルは Hugging Face にあり、gated アクセスとなっているため、使用前には通常ログインと条項への同意が必要です。

## 3. 注目に値する理由：より小さなモデルでより狭い問題を解く

MedASR のパラメータ数はわずか 105M で、今日の数億、数十億パラメータ規模の音声モデルの中では非常に小さいです。同モデルが選んだのは「範囲を絞り、シーンを深く掘る」路線です。

- **用語の密度が高い**：医師の口述には解剖学的構造、薬剤、検査名、略語が溢れており、汎用 ASR の一般的な言語事前分布が必ずしも役立つとは限りません。
- **口述の構造が特殊**：放射線科のレポートには定型的な文型やテンプレート的な表現が多く、日常会話、ポッドキャスト、会議とは大きく異なります。
- **データ取得が難しい**：高品質な医療の音声—テキスト対は高価でプライバシーにも関わるため、公開データセットは汎用コーパスよりはるかに少ないです。
- **ローカル導入の機密性**：医療音声のプライバシー要件は高く、院内やローカルマシンでオフライン処理できるかどうかが、「クラウドで WER が数ポイント良いか」よりも重要になることがしばしばあります。

そのため MedASR は、Whisper や Parakeet と汎用のリーダーボードを争うのではなく、医療ディクテーションという垂直領域において、パラメータ効率が高く、さらにファインチューニング可能な出発点を提供するものです。

## 4. 公式の公開評価：5.2% WER をどう読むか

Google Research のブログは MedASR の公開評価として、覚えておく価値のある 2 組の数字を挙げています。

- **胸部 X 線に関連する口述**：MedASR の単語誤り率（WER）は **5.2%** で、Whisper large-v3 の **12.5%** と比較して、Google は誤り数が約 **58%** 減少したとしています。
- **社内の多診療科・多話者による医療ディクテーションベンチマーク**：MedASR は同じく **5.2%**、Whisper large-v3 は **28.2%** で、Google は誤り数が約 **82%** 減少したとしています。

この 2 つの結果が伝えるメッセージは明確です。医療口述という分布においては、専用モデルの利得が汎用モデルをひたすら大きくするよりはるかに大きいという点です。ただし、それは次のことを意味しません。

1. 「MedASR はどんな医療音声でも 5.2% WER を出す」わけではありません。5.2% は特定の評価セットにおける点推定値です。
2. 「MedASR が Whisper を全面的に上回る」わけではありません。汎用の多言語、医療以外の内容、翻訳などのタスクは、この結論に含まれません。
3. 「ManySpeech の ONNX 版に替えても同じ数字が保証される」わけではありません。エクスポート、量子化、デコード実装、音声の前処理が実際の結果に影響します。

## 5. ManySpeech での MedASR の使い方

ManySpeech のモデルライブラリは現在、`medasr-onnx` という非ストリーミングモデルを 1 つ提供しています。表には対応言語が英語で、句読点とタイムスタンプはいずれも「いいえ」と記載されています。したがって典型的な使い方は、まず医療音声を 16 kHz モノラルの WAV に変換し、オフライン ASR でテキストを得るという流れです。

```bash
# ManySpeech の medasr-onnx で英語の医療口述をオフライン文字起こし
manyspeech asr -t offline -i file -f "dictation_en.wav" --model medasr-onnx
```

入力が長い録音の場合は、既定の前置 VAD チャンク分割を残すか、外部で録音を明確な境界を持つ段落に切っておくことをおすすめします。字幕が必要な場合、MedASR がネイティブにタイムスタンプを出力すると仮定してはいけません。ManySpeech の表ではこのモデルにタイムスタンプ機能はなく、VAD の区間情報や追加のアライメントツールで別途生成する必要があり、分割誤差を抜き取り検査する必要があります。

ManySpeech は既定で ASR の後に句読点モデルを接続します。MedASR のモデル表には句読点をネイティブ出力しないと記載されていますが、それによって既定の流れで最終テキストに句読点が補われることには変わりありません。逆に、モデル本来の句読点の傾向を評価したい場合は、`--punc ""` で後処理を無効にしてから比較する必要があります。医療テキストの薬剤名、用量、日付、略語は句読点の影響を受けやすいため、「生の出力」と「句読点を付けた出力」の両方を保存し、重要な数値を人が確認することをおすすめします。

## 6. 適用シーンと公開前のリスクチェックリスト

**試す価値のあるシーン：**

- 放射線科、内科、家庭医学などの英語の口述をオフラインで文字起こしするプロトタイプ。
- 機密性の高い医療音声を扱う必要があり、まずローカルの ONNX 環境で検証したい場合。
- 院内のアノテーションデータがあり、MedASR をベースにさらにファインチューニングする計画がある場合。
- 汎用 ASR が医学术語の認識を苦手としており、医療専用モデルを比較やモデルアンサンブルに取り入れたい場合。

**公開前に必ず確認すること：**

1. **コンプライアンスとライセンス**：HAI-DEF には専用の利用条項があり、Apache 2.0 とは異なります。用途、地域、再配布の境界を法務/コンプライアンス部門に確認してください。
2. **言語とアクセント**：モデルカードは英語の医療ディクテーションを対象としています。英語以外や訛りの強いシーンでは、英語での効果をそのまま外挿することはできません。
3. **構造化データの正確性**：ManySpeech のドキュメントは、非標準の薬剤名や日付時刻などの構造化情報の認識が変動する可能性があると注意を促しています。処方、用量、診断に関わる内容は必ず人による確認が必要です。
4. **ハルシネーションと無音**：生成型の ASR は無音や雑音の上で不合理なテキストを生成する可能性があります。VAD の保持、信頼度の確認、重要フィールドの検証は、速度をむやみに追うことよりも重要です。
5. **データガバナンス**：ローカル推論はデータが機関の外に出るリスクを下げられますが、録音のアクセス制御、匿名化、ログの保存、モデルファイルの権限は別途設計する必要があり、ツール自体がコンプライアンス認証を構成するわけではありません。

MedASR の位置づけは、医師やカルテのレビュー担当者を置き換えることではなく、構造化の程度が低い音声の口述を編集可能な初稿に変えることです。この点を製品のフローとインタラクション設計に書き込むことが、「医療大規模モデル」とだけ宣伝するより価値があります。

## 7. リソースとライセンス

| リソース                               | アドレス                                                                                                                                                                                                                                        |
| :--------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Google HAI-DEF: MedASR 概要          | [developers.google.com/health-ai-developer-foundations/medasr](https://developers.google.com/health-ai-developer-foundations/medasr)                                                                                                        |
| MedASR Model Card                  | [developers.google.com/health-ai-developer-foundations/medasr/model-card](https://developers.google.com/health-ai-developer-foundations/medasr/model-card)                                                                                  |
| Health AI Developer Foundations 条項 | [developers.google.com/health-ai-developer-foundations/terms](https://developers.google.com/health-ai-developer-foundations/terms)                                                                                                          |
| Google Research 発表ブログ              | [Next generation medical image interpretation with MedGemma 1.5 and medical speech to text with MedASR](https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/) |
| Hugging Face 元モデル                  | [google/medasr](https://huggingface.co/google/medasr)                                                                                                                                                                                       |
| ManySpeech ONNX モデルページ             | [manyeyes/medasr-onnx](https://www.modelscope.cn/models/manyeyes/medasr-onnx)                                                                                                                                                               |

## 8. 参考資料

1. Google for Developers. _MedASR | Health AI Developer Foundations_\[EB/OL]. 2026-01-26 まで更新。 [https://developers.google.com/health-ai-developer-foundations/medasr](https://developers.google.com/health-ai-developer-foundations/medasr)、閲覧日：2026-12-22。
2. Google for Developers. _MedASR Model Card_\[EB/OL]. [https://developers.google.com/health-ai-developer-foundations/medasr/model-card](https://developers.google.com/health-ai-developer-foundations/medasr/model-card)、閲覧日：2026-12-22。
3. Google Research. _Next generation medical image interpretation with MedGemma 1.5 and medical speech to text with MedASR_\[EB/OL]. [https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/](https://research.google/blog/next-generation-medical-image-interpretation-with-medgemma-15-and-medical-speech-to-text-with-medasr/)、閲覧日：2026-12-22。
4. Google. _google/medasr_ Model Card\[EB/OL]. Hugging Face. [https://huggingface.co/google/medasr](https://huggingface.co/google/medasr)、閲覧日：2026-12-22。
5. ManySpeech ドキュメント. _MedAsr シリーズ_\[EB/OL]. サイト内パス：`/models/asr/medasr`、閲覧日：2026-12-22。

> 注記：公式仕様、WER、ライセンス情報は Google HAI-DEF のページ/モデルカードと Google Research のブログに基づいています。ManySpeech のエクスポート形態、能力の境界、コマンドは本サイトのドキュメントに基づいています。医療モデルの実際の性能はデータの分布と利用フローに強く依存し、本記事は医療または法的な助言を構成するものではありません。
