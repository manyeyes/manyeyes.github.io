MANYSPEECH JOURNAL / ローカル音声ノート

# モデルを読み解き、音声をローカルで動かす。

新しい音声モデルの技術的背景、公開ベンチマーク、実運用の境界を整理。ManySpeech でそれをローカルコマンドに変える方法も紹介します。

12件のモデル解説MODEL NOTES · 2026すべて12モデル図鑑8新モデル速報4記事を検索**12** / 12 件の記事公式資料に基づく · ローカルで実行可能01モデル図鑑2026.12.22## [Whisper と Distil-Whisper：多言語認識の古典的ベースラインを、ONNX で正しく選ぶには](/manyspeech/ja/blog/post-012)

Whisper は68万時間の弱教師ありデータで学習され、tiny から large、turbo までの6段階のモデルを提供しています。Distil-Whisper は知識蒸留により約6倍の速度とより小さなサイズを実現しますが、公式版は英語のみを対象としています。本記事では両者の公式仕様、幻覚と翻訳の制限を整理し、ManySpeech の KV、INT8、多言語、広東語、コミュニティファインチューニングの ONNX と対照して、実行可能な選定チェックリストを示します。

ASR音声認識Whisper+4[続きを読む](/manyspeech/ja/blog/post-012)02モデル図鑑2026.11.25## [WeNet と U2++：1つのモデルで、ストリーミングとオフラインの両方をどう両立させるか](/manyspeech/ja/blog/post-011)

WeNet は実運用への導入を設計原則とし、U2 は共有 Encoder でストリーミング CTC とオフライン Attention の2パスデコードを統一、U2++ はさらに右から左へのアテンションデコーダーを追加しています。WeNet 2.0 論文は最大約10%の相対的な改善を報告しています。本記事では U2++ の動作を説明し、ManySpeech の AISHELL、WenetSpeech、GigaSpeech ONNX モデルを整理するとともに、2026年の上流の新機能との違いを明確にします。

ASR音声認識WeNet+4[続きを読む](/manyspeech/ja/blog/post-011)03モデル図鑑2026.11.17## [Parakeet-TDT：NVIDIA の 0.6B 高スループット音声認識ファミリー、速さと正確さはどう両立するか](/manyspeech/ja/blog/post-010)

Parakeet-TDT は FastConformer エンコーダーと、トークンとフレームの時間長を同時に予測する TDT デコーダーを採用しています。v2 は公式ブログで平均 WER 6.05%、RTFx 3386.02 を達成し、v3 は25種のヨーロッパ言語に拡張して公式ランキングの平均 WER は 6.34% です。本記事では v2/v3、110M ハイブリッドモデル、日本語版を比較し、ManySpeech ONNX の使い方と、混同しやすいライセンスや長時間音声の境界を説明します。

ASR音声認識Parakeet+5[続きを読む](/manyspeech/ja/blog/post-010)04モデル図鑑2026.11.09## [Moonshine：30秒パディングをしない、エッジASRはいかにすべてのミリ秒を発話に使うか](/manyspeech/ja/blog/post-009)

Moonshine は RoPE を採用したエンコーダー・デコーダーと、可変長でゼロ埋めを行わない学習方法により、エッジでのリアルタイム文字起こしの計算を実際の発話に集中させます。公式論文は、10秒の音声を転写する際の計算量が Whisper tiny-en の約5分の1になると報告しています。本記事では、2026年の Moonshine Voice の新しいストリーミングモデルと ManySpeech の旧版 tiny/base ONNX を対照し、言語、ライセンス、リアルタイム性能の境界を整理して、2世代のモデルの混用を防ぎます。

ASR音声認識Moonshine+4[続きを読む](/manyspeech/ja/blog/post-009)05モデル図鑑2026.11.01## [MedASR：Google の 105M 医療ディクテーションモデル、そしてローカル導入前に必ず押さえるべき境界](/manyspeech/ja/blog/post-008)

MedASR は Google Health AI Developer Foundations の 105M パラメータの Conformer モデルで、約 5,000 時間の匿名化された医師の口述に基づいて学習されています。公式は胸部 X 線の口述で WER 5.2% を報告していますが、英語の医療ディクテーション専用モデルであり、適用されるのは Apache/MIT ではなく HAI-DEF 条項です。本記事では ManySpeech の medasr-onnx の使い方と、プライバシー・コンプライアンス・人による確認のチェックリストも整理します。

ASRMedASR医療音声+5[続きを読む](/manyspeech/ja/blog/post-008)06モデル図鑑2026.10.24## [K2TransducerAsr と Zipformer：リアルタイム音声のためのストリーミング認識エンジン](/manyspeech/ja/blog/post-007)

K2TransducerAsr の背景には k2-fsa の icefall 学習エコシステムと sherpa-onnx のデプロイエコシステムがあります。Zipformer は U-Net に似たマルチスケールエンコーダ、BiasNorm、Swoosh 活性化、ScaledAdam オプティマイザによって計算とメモリのコストを下げています。本記事では Transducer と CTC の違い、ManySpeech のオンライン・オフラインモデルの全体像、2pass の二段階融合、リアルタイム字幕選定の重要な境界を紹介します。

ASRK2Zipformer+4[続きを読む](/manyspeech/ja/blog/post-007)←0102→1 / 2 ページ