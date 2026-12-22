# FunASR ファミリー：Paraformer と SenseVoice——スピード、タイムスタンプ、リッチテキストを同じ選定表にどう収めるか

## 1. プロジェクト背景と開発チーム

**FunASR** は、アリババ達摩院（DAMO Academy）音声ラボがオープンソースとして公開し、継続的に維持している基盤的なエンドツーエンド音声認識ツールキットです。公式リポジトリの紹介によれば、音声認識だけでなく、VAD、句読点復元、言語モデル、話者検証、話者分離、多話者 ASR などの機能も提供しており、学術研究と産業応用をつなぐことを目指しています。代表的なモデル**Paraformer-large**は産業グレードの非自己回帰エンドツーエンド音声認識モデルで、論文は INTERSPEECH 2022 に発表されました。

一方、**SenseVoice** は **FunAudioLLM** モデルファミリーに属し、論文のタイトルは _FunAudioLLM: Voice Understanding and Generation Foundation Models for Natural Interaction Between Humans and LLMs_（[arXiv:2407.04051](https://arxiv.org/abs/2407.04051)）です。現在公開されているチェックポイントは **SenseVoiceSmall** で、公式リポジトリは QwenAudio/SenseVoice に移転しています。ManySpeech はこれを他の FunASR モデルとまとめて「FunASR シリーズ」のページに置き、ONNX ファイル名から選びやすくしています。本記事もこのサイト内の分類に従いますが、両者の上流におけるチーム、論文、ライセンスの違いは区別して説明します。

## 2. ファミリーには結局どのモデルがあるのか

初心者が最も誤解しやすいのは、「FunASR」を一つのモデル名と捉えてしまうことです。実際には、FunASR はツールボックスに一連のモデルを備えたものと考えるほうが近く、ManySpeech のモデル表で直接関係するのは次のカテゴリです。

| カテゴリ              | 代表モデル                         | 公式の位置づけ                                                                   | ManySpeech での一般的な形態                                              |
| :---------------- | :---------------------------- | :------------------------------------------------------------------------ | :--------------------------------------------------------------- |
| Paraformer        | Paraformer-large              | 220M パラメータ、非ストリーミング/ストリーミング、中国語と英語が得意。公式リポジトリは中国語 6 万時間、英語 5 万時間の学習データを記載 | `paraformer-large-zh-en-…-offline`、`…-online`、一部は `timestamp` 付き |
| 多言語/方言 Paraformer | zh / yue / en 多言語版            | 中国語・広東語・英語の混在シーン向けのコミュニティ学習版                                              | `paraformer-large-zh-yue-en-…` シリーズ                              |
| SeACo-Paraformer  | `paraformer-seaco-large-zh-…` | 中国語向けのホットワードカスタマイズモデル。ホットワードモジュールと ASR を分離し、事後確率の融合によるブーストを行う             | `paraformer-seaco-large-zh-timestamp-onnx-offline`               |
| SenseVoice        | SenseVoiceSmall               | 非自己回帰、多言語、感情や音声イベントなどのリッチテキスト出力に対応                                        | `sensevoice-small-onnx`、`sensevoice-small-int8-onnx` など          |

非常に重要な表現の違いがあります。SenseVoice の研究論文は **50 以上の言語**をカバーし、40 万時間超のデータを用いたより広い研究を記述していますが、現在公開されている **SenseVoiceSmall チェックポイントが対応するのは中国語、広東語、英語、日本語、韓国語の ASR と言語識別だけ**です。論文の研究範囲をそのまま「このオープンソース重みは 50 以上の言語に対応する」と書くことはできません。

## 3. アーキテクチャ：一方は「より速く並列に出力する」、もう一方は「より多くの情報を読み取る」

### 3.1 Paraformer：非自己回帰は精度の犠牲を意味しない

自己回帰（AR）Transformer はトークンを 1 つずつ生成するため精度は良いものの、推論の遅延を圧縮しにくくなります。単一ステップの非自己回帰（NAR）は並列出力ができる一方で、2 つの難点があります。1 つは生成すべきトークンの数が分からないこと、もう 1 つは出力トークン間の文脈依存をモデル化できないことです。

Paraformer の論文は 2 つの重要な設計を示しています。

1. **CIF-based predictor**：Continuous Integrate-and-Fire（連続積分と発火）を用いて出力トークン数を予測し、対応する潜在変数を生成します。
2. **Glancing Language Model（GLM）sampler**：意味埋め込みを生成し、非自己回帰デコーダが文脈上の相互依存をモデル化する能力を強化します。

論文はさらに、負例を用いた最小単語誤り率学習を導入し、AISHELL-1、AISHELL-2、および産業向けの 2 万時間タスクにおいて、当時最先端の AR Transformer と同等の性能を達成しつつ **10 倍以上の高速化**を実現したと報告しています。これは明確な実験条件の下での論文の結論であり、「どのマシンでも、どのモデルでも、すべての自己回帰モデルより 10 倍速い」と解釈すべきものではありません。

### 3.2 SenseVoiceSmall：認識に加えてタグも出力する

SenseVoiceSmall は非自己回帰のエンドツーエンドフレームワークを採用しています。公式 README に挙げられている機能は次のとおりです。

- 中国語、広東語、英語、日本語、韓国語の 5 言語の音声認識。
- 言語識別（LID）。
- 音声感情認識（SER）。
- 音響イベントの分類と検出（AEC / AED）。音楽、拍手、笑い、泣き声、咳など。

公式が示す効率の比較では、設定されたベンチマークにおいて、SenseVoiceSmall の推論速度は Whisper-Small より 5 倍以上速く、Whisper-Large より 15 倍速いとされています。ここでもモデル設定、ハードウェア、テストスクリプトと合わせて理解する必要があり、どの導入環境でも固定の倍率になると捉えることはできません。

特に注意が必要です。**ManySpeech の現在のモデル表が主に約束しているのは、ASR の文字起こし、句読点、タイムスタンプといった情報です。感情や音声イベントのラベルを出力するかどうかは、これらの ONNX モデルページの共通の能力説明には含まれていません。** 業務で SER/AED が必要な場合は、まず対象の変換版で出力構造を検証するか、公式の FunASR/SenseVoice ランタイムに戻って評価してください。上流の論文だけから、ManySpeech CLI がこれらのリッチテキストフィールドを公開していると推測してはいけません。

## 4. ライセンス：コード、モデル重み、変換版を分けて考える

FunASR リポジトリのコードは **MIT License** ですが、その事前学習モデルには別途のモデルライセンスがあります。SenseVoice のコードも同様に MIT で、モデル重みは別に公開されています。現在の公式リポジトリは、SenseVoiceSmall のライセンスに関する議論がまだ進行中であることを明確に注意喚起しており、使用前に対象のモデルカード、バージョン、`MODEL_LICENSE` の文言を確認すべきだとしています。ManySpeech の ONNX エクスポートはさらに別のレイヤーの成果物であり、ModelScope のモデルページの説明を確認する必要があります。

そのため、企業が導入する際に「プロジェクトが MIT だから」という理由だけで、すべてのモデルが無条件に商用利用できると考えるべきではありません。より確実な方法は、「コードのライセンス、上流の重みのライセンス、ManySpeech 変換版の重みのライセンス」をそれぞれ記録し、実際にダウンロードしたモデルのバージョン番号も一緒に保管することです。

## 5. ManySpeech での選択と実行

ManySpeech は Paraformer、SeACo-Paraformer、SenseVoice をいずれも ONNX モデル化し、`manyspeech asr` で統一的に呼び出せます。サイト内のモデル表が示す主な違いは、次の表にまとめられます。

| 最優先の目標                            | まず見るべきもの                                           | 注意点                                                       |
| :-------------------------------- | :------------------------------------------------- | :-------------------------------------------------------- |
| 中国語/英語のオフライン文字起こし + ネイティブのタイムスタンプ | `paraformer-large-zh-en-timestamp-onnx-offline`    | モデル表は非ストリーミングと記載。タイムスタンプを出力し、字幕や段落の位置特定に適しています            |
| マイクでの低遅延                          | `paraformer-large-zh-en-onnx-online`               | ストリーミングの精度は通常オフラインと異なります。重要な内容は 2pass で精修できます             |
| 中国語のホットワード/固有名詞                   | `paraformer-seaco-large-zh-timestamp-onnx-offline` | ホットワード機能は SeACo 由来です。具体的なホットワードパラメータは現在の CLI ヘルプを確認してください |
| 中国語/広東語/英語の混在                     | `paraformer-large-zh-yue-en-…`                     | 2024 年のコミュニティ版の命名と出所に注意し、必要に応じて品質を比較してください                |
| 短い音声、多言語、リッチテキストタグ                | `sensevoice-small-int8-onnx`                       | 5 言語対応。ManySpeech の ONNX 表は感情/イベントフィールドを保証していないため、実測が必要です |

すぐに使えるコマンドをいくつか示します。

```bash
# 中国語の会議録音：Paraformer オフライン + タイムスタンプ + SRT
manyspeech asr -t offline -i file -f "meeting_zh.wav" --format srt \
  --model paraformer-large-zh-en-timestamp-onnx-offline

# マイクへのリアルタイム出力：Paraformer online
manyspeech asr -t online -i mic --model paraformer-large-zh-en-onnx-online

# 短い多言語音声：SenseVoiceSmall の INT8 ONNX 版
manyspeech asr -t offline -i file -f "short_multilingual.wav" --model sensevoice-small-int8-onnx

# 2pass：online が高速な下書き、オフラインの SeACo-Paraformer が最終整形とタイムスタンプを担当
manyspeech asr -t 2pass -i mic \
  --model paraformer-large-zh-en-onnx-online \
  --model2 paraformer-seaco-large-zh-timestamp-onnx-offline
```

ManySpeech CLI は既定で句読点復元を有効にします。モデル本来の句読点を評価したい場合は、グローバルオプションで `--punc ""` を渡して無効化できます。SenseVoice のように句読点付与と逆テキスト正規化（ITN）の機能を備えたモデルでは、「ネイティブ出力」と「さらに PUNC を通した出力」の差を別々にテストし、二重処理や中国語/英語の句読点ルールの混在を避けることをおすすめします。

## 6. 典型的な応用シーン

- **会議や講義の録音文字起こし**：Paraformer のオフライン・タイムスタンプ付き版を VAD 分割と SRT 出力と組み合わせると、長時間音声のアーカイブや見返しに適しています。
- **リアルタイム字幕、音声入力**：Paraformer online が低遅延の下書きを担当し、必要に応じて 2pass やオフライン後処理を加えます。
- **ドメインのホットワード**：ブランド名、人名、製品名が集中する中国語のシーンでは、まず SeACo-Paraformer を検証するとよいでしょう。
- **多言語の短い音声や混在コーパス**：SenseVoiceSmall は中・広東・英・日・韓を 1 つのモデルで扱えるため、ベースラインとして適しています。
- **感情/イベント分析の研究**：公式の SenseVoice ランタイムを使うか、変換版がこれらの出力に対応することを確認してから本番に投入してください。

## 7. オープンソースの公開チャネルとライセンス情報

| リソース                 | アドレス                                                                       |
| :------------------- | :------------------------------------------------------------------------- |
| FunASR 公式リポジトリ       | [github.com/modelscope/FunASR](https://github.com/modelscope/FunASR)       |
| Paraformer 論文        | [arXiv:2206.08317](https://arxiv.org/abs/2206.08317)                       |
| SenseVoice 公式リポジトリ   | [github.com/QwenAudio/SenseVoice](https://github.com/QwenAudio/SenseVoice) |
| FunAudioLLM 論文       | [arXiv:2407.04051](https://arxiv.org/abs/2407.04051)                       |
| ManySpeech モデルドキュメント | [FunASR シリーズ](/manyspeech/ja/models/asr/funasr.md)                         |

## 8. 参考資料

1. Gao Z, Zhang S, McLoughlin I, Yan Z. _Paraformer: Fast and Accurate Parallel Transformer for Non-autoregressive End-to-End Speech Recognition_\[C]. INTERSPEECH 2022. [https://arxiv.org/abs/2206.08317](https://arxiv.org/abs/2206.08317)。
2. An K, Chen Q, Deng C, et al. _FunAudioLLM: Voice Understanding and Generation Foundation Models for Natural Interaction Between Humans and LLMs_\[EB/OL]. arXiv:2407.04051, 2024. [https://arxiv.org/abs/2407.04051](https://arxiv.org/abs/2407.04051)。
3. modelscope/FunASR. _FunASR: A Fundamental End-to-End Speech Recognition Toolkit_ README\[EB/OL]. [https://github.com/modelscope/FunASR](https://github.com/modelscope/FunASR)、閲覧日：2026-12-22。
4. QwenAudio/SenseVoice. _SenseVoice_ README\[EB/OL]. [https://github.com/QwenAudio/SenseVoice](https://github.com/QwenAudio/SenseVoice)、閲覧日：2026-12-22。
5. ManySpeech ドキュメント. _FunASR シリー&#x30BA;_&#x3068;_モデル選定ガイド_\[EB/OL]. サイト内パス：`/models/asr/funasr`、`/cli/models/selection-guide/`、閲覧日：2026-12-22。

> 注記：本記事のモデル仕様、学習データの規模、論文の結論、ライセンスは公式の論文/リポジトリを基準としています。ManySpeech のモデル名、エクスポート形態、コマンドは本サイトのドキュメントに基づいています。上流の README とライセンス表示は更新される可能性があるため、正式公開前に該当するモデルカードを改めて確認してください。
