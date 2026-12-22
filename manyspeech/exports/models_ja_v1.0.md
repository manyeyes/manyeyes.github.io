## v1.0/ja/models/getting-started/index.md

# モデルライブラリ：タスクから始めて、実行できるモデルを見つける

ManySpeech のモデルライブラリは、**ManySpeech CLI とコンポーネントから読み込める ONNX モデル**を収録しています。研究チームやコミュニティが公開したモデルを、変換・量子化・推論向けの調整を経て、共通のモデル名、ダウンロード先、コマンドライン操作にまとめたものです。すべての名前を覚える必要はありません。下のタスクから辿ってください。

## 1. タスクから入る

| やりたいこと | 参照先 | 収録内容 |
| :--- | :--- | :--- |
| 音声やマイク入力をテキスト・字幕にする | [音声認識（ASR）](../asr/index.md) | Paraformer、Fun-ASR、Whisper、Parakeet、Zipformer、Dolphin、Moonshine、WeNet、FireRedASR、MedASR、Cohere Transcribe 各シリーズ |
| 長い録音から人の声がある区間だけを残す | [音声端点検出（VAD）](../vad/index.md) | FSMN-VAD と Silero-VAD。ASR の前処理にも単独でも利用可能 |
| 句読点のないテキストに句読点を補う | [句読点処理（PUNC）](../punc/index.md) | CT-Transformer と FireRedPunc シリーズ |
| 音声生成・音声分離の予定を確認する | [音声生成（TTS）](../tts/index.md) · [音声分離と強調](../audio-sep/index.md) | 現時点では計画説明。CLI の利用可能なモデルは主に ASR・VAD・PUNC |

> `int8`、`kv`、`opt` などの接尾辞は量子化・最適化の違いを表します。`--model` はメインモデル、`--vad` / `--punc` は前処理・後処理、`--model2` は 2pass のサブモデルを指定します。

## 2. 「モデル」の三つの層を分ける

モデルページを読む際は、次の三つを混同しないようにしましょう。

1. **上流の元モデル**：OpenAI Whisper、NVIDIA Parakeet、Google MedASR、Alibaba Paraformer など。仕様、論文、学習データ、元のライセンスは各公式リポジトリとモデルカードが基準です。
2. **ManySpeech の ONNX 変換版**：ModelScope の `manyeyes/...` ページで公開される ONNX ファイル、量子化版、ManySpeech 用の設定。コミュニティによる変換物であり、上流の完全なランタイムと能力が一致しない場合があります。ライセンスも変換ページを確認してください。
3. **このブログのモデル図鑑**：「上流の公式発表」「ManySpeech が実際に提供するもの」「用途別の使い方」を分けて解説しています。[ブログ](/blog/)で「モデル図鑑」を選ぶと一覧になります。

## 3. モデル表の五つの列を読む

| 列 | 使い方 |
| :--- | :--- |
| **モデル名** | そのまま `--model` に指定します。`int8`、`opt`、`timestamp`、`kv` などの接尾辞はリソース使用量や出力能力を変えます |
| **タイプ** | `ストリーミング` はマイク・低遅延向け、`非ストリーミング` は音声全体を使った精度重視。ManySpeech は `2pass` の組み合わせにも対応 |
| **対応言語** | 中国語、英語、広東語、日本語、韓国語、欧州 25 言語、東方 40 言語など。専用モデルの方が精度が高いことが多いです |
| **句読点 / タイムスタンプ** | モデル自体の能力であり、CLI の最終出力と同一とは限りません。CLI は標準で句読点モデルを追加します。SRT/VTT には時刻情報が必要で、「なし」のモデルは分割情報に依存します |
| **ダウンロード先** | ModelScope ページでファイル一覧、バージョン、ライセンス、出典を確認します。`--model` を初めて使うとき CLI が自動で取得します |

## 4. シーン別・最短ルート

### A：中国語の長尺音声・会議・インタビュー

まず新しい **Fun-ASR-Nano** と **FireRedASR2-AED** の解説を読み、成熟した **Paraformer timestamp** のオフライン構成と比較しましょう。雑音、方言、ホットワード、字幕の時刻について優先順位が異なる場合は、まず小さいサンプルで A/B 比較してください。

- [Fun-ASR-Nano：800M パラメータ、多方言、遠隔音声](/blog/post-002)
- [FireRedASR2-AED：中英バイリンガル、方言、文字単位タイムスタンプ](/blog/post-003)
- [FunASR ファミリー：Paraformer と SenseVoice の選び方](/blog/post-006)

### B：マイクのリアルタイム認識と 2pass

**K2TransducerAsr / Zipformer online**、**Paraformer online**、**WeNet U2++ online** を確認し、オフラインモデルを `--model2` に指定して 2pass で仕上げます。160ms / 480ms の遅延段階が重要な場合は K2 のモデル表にある X-ASR の項目も見てください。

- [K2TransducerAsr と Zipformer：ストリーミングエンジン](/blog/post-007)
- [WeNet と U2++：統合された二段階デコード](/blog/post-011)
- [X-ASR-zh-en：0.16B の中英バイリンガル・ストリーミング/オフラインモデル](/blog/post-001)

### C：多言語・英語・低リソースのエッジ端末

- [Whisper と Distil-Whisper：多言語の基準と ONNX 版の選び方](/blog/post-012)
- [Parakeet-TDT：英語の高スループットと欧州 25 言語](/blog/post-010)
- [Dolphin：東方 40 言語と中国方言 22 種](/blog/post-005)
- [Cohere Transcribe：2B、14 言語、長尺音声](/blog/post-004)
- [Moonshine：エッジの短い音声に向けた軽量モデル](/blog/post-009)
- [MedASR：105M の医療ディクテーションモデルとその境界](/blog/post-008)

## 5. 次のステップ

- まだインストールしていない方は、[インストールガイド](/cli/getting-started/installation)と[はじめての利用](/cli/getting-started/first-use)へ。
- 言語・遅延・ハードウェア・タイムスタンプで絞り込みたい方は、[モデル選定ガイド](/cli/models/selection-guide/)へ。
- 各モデルの論文、指標、限界を知りたい方は、[ブログ一覧](/blog/)へ。


---

## v1.0/ja/models/asr/index.md

# 音声認識モデル一覧

ManySpeech は現在 **11 の ASR モデルファミリー**を提供しています。東方言語に特化した Dolphin、中国語エコシステムの FunASR / Fun-ASR / FireRedASR、リアルタイム向け Zipformer、二段階デコードの WeNet、世界的な多言語モデル Whisper・Parakeet・Cohere Transcribe、医療特化の MedASR です。

この表は三つの問いに答えます。**各シリーズの得意分野は？ 対応言語・モード・出力は？ 詳しく読むならどの公式資料と解説を？** パラメータ数やメモリ使用量、個別ファイル名は各シリーズのモデルページを確認してください。

| シリーズ | 注目ポイント | 言語・モード・出力 | モデルページ | 解説記事 |
| :--- | :--- | :--- | :--- | :--- |
| **Dolphin** | 東方 40 言語 + 中国方言 22 種。E-Branchformer と CTC-Attention の統合。base 0.1B / small 0.4B | 多言語・非ストリーミング。タイムスタンプ対応、句読点はネイティブ非対応 | [DolphinAsr](./dolphin) | [Dolphin モデル図鑑](/blog/post-005) |
| **FunASR** | Paraformer の非自己回帰並列デコード、中国語ホットワード向け SeACo-Paraformer、感情・音声イベントなどのリッチ出力を備えた SenseVoiceSmall | 中・英・粤・日・韓。Paraformer は offline/online、SenseVoice は非ストリーミング。Paraformer の一部はタイムスタンプ対応 | [FunASR シリーズ](./funasr) | [FunASR ファミリー：Paraformer と SenseVoice](/blog/post-006) |
| **Fun-ASR** | 通義実験室の新しいエンドツーエンドモデル。Nano は約 800M で多方言・アクセント、遠隔音声、音楽背景の歌詞認識に対応。多言語 MLT もあり | 中・英・日と方言、MLT は 31 言語。非ストリーミング。ManySpeech 版は句読点とタイムスタンプに対応 | [Fun-ASR シリーズ](./fun-asr) | [Fun-ASR-Nano：800M の実音声モデル](/blog/post-002) |
| **K2TransducerAsr** | k2-fsa / icefall + sherpa-onnx エコシステム。LSTM・Conformer・Zipformer・CTC 系列。中英・多言語モデルが豊富 | 中・英・粤・韓・泰・日・露・越など。online/offline の両方。多くは句読点・タイムスタンプ非対応 | [K2TransducerAsr シリーズ](./k2) | [K2TransducerAsr と Zipformer：ストリーミングエンジン](/blog/post-007) · [X-ASR-zh-en](/blog/post-001) |
| **FireRedAsr** | 小紅書 FireRedTeam の AED シリーズ。v1/v2 は中英バイリンガル、v2 は 20 以上の方言・アクセント、文字単位タイムスタンプ、歌声認識に対応 | 中国語・英語・方言。非ストリーミング。v2 はタイムスタンプ対応、一部 KV 最適化版あり | [FireRedAsr シリーズ](./fireredasr) | [FireRedASR2-AED モデル解説](/blog/post-003) |
| **MedAsr** | Google HAI-DEF の 105M Conformer 医療ディクテーション特化モデル。約 5,000 時間の匿名化された医師口述で学習 | 英語医療ディクテーション。非ストリーミング。サイト表では句読点・タイムスタンプ非対応。HAI-DEF 条項を適用 | [MedAsr シリーズ](./medasr) | [MedASR：105M 医療モデルと境界](/blog/post-008) |
| **moonshine** | エッジ・音声コマンド向け Encoder-Decoder Transformer。RoPE とパディングなしの可変長入力。tiny/base と多言語変換版 | 英語および zh/vi/uk/ko/ja/ar/fr などの変換版。非ストリーミング。句読点対応、タイムスタンプは非対応 | [moonshine シリーズ](./moonshine) | [Moonshine：エッジ ASR がミリ秒を活かす方法](/blog/post-009) |
| **Parakeet** | NVIDIA FastConformer + TDT の高スループット構成。v2 英語、v3 欧州 25 言語、110M TDT-CTC、日本語 0.6B ハイブリッドも | 英語 / 欧州 25 言語 / 日本語。非ストリーミング。句読点・大小文字・タイムスタンプ対応 | [Parakeet シリーズ](./parakeet) | [Parakeet-TDT：NVIDIA の 0.6B 高スループット一家](/blog/post-010) |
| **WeNet** | 生産志向の U2 / U2++ 統一二段階構成。Conformer のストリーミング・オフライン版。定番で軽量 | 中国語 AISHELL / WenetSpeech、英語 GigaSpeech。online/offline。サイト表では句読点・タイムスタンプ非対応 | [WeNet シリーズ](./wenet) | [WeNet と U2++：1 モデルで両端を支える](/blog/post-011) |
| **Whisper** | OpenAI の大規模弱教師あり学習。tiny→large・turbo。Distil-Whisper による英語向け高速化。コミュニティ製の多言語・広東語・中国語ファインチューン | 多言語（表では約 99/106 言語）、英語専用、Distil 英語版。非ストリーミング。句読点・タイムスタンプ対応、KV 版あり | [Whisper シリーズ](./whisper) | [Whisper と Distil-Whisper：ONNX の選定リスト](/blog/post-012) |
| **cohere-transcribe** | Cohere Labs がゼロから学習した専用 ASR。2B・14 言語・長い音声の自動チャンク・高スループット | 欧州・アジア・中東の 14 言語。ManySpeech 版は非ストリーミング。自動言語検出・ネイティブのタイムスタンプ・話者分離は非対応 | [cohere-transcribe シリーズ](./cohere-transcribe) | [cohere-transcribe：2B 多言語モデル](/blog/post-004) |

## 候補を素早く絞る

1. **言語で絞る**：中国語の長尺 → Fun-ASR / FireRedASR / Paraformer、リアルタイム → Paraformer online / Zipformer / WeNet、英語・欧州言語 → Parakeet / Whisper / Dolphin、医療英語 → MedASR。
2. **モードで絞る**：マイクと低遅延は `online`、アーカイブと高精度は `offline`、両方なら online + offline の `2pass`。
3. **出力を確認する**：SRT/VTT にはタイムスタンプ対応の Paraformer、FireRedASR、Whisper、Parakeet、Dolphin などが有利。句読点やホットワードは `--punc` や専用 SeACo モデルで補います。

> 正確なモデル名は[モデル選定ガイド](/cli/models/selection-guide/asr)と各 ModelScope ページの最新一覧をご確認ください。「ネイティブ」はモデル自身の能力で、ManySpeech CLI の最終出力形式とは限りません。CLI は標準で句読点などの後処理も行います。


---

## v1.0/ja/models/asr/cohere-transcribe.md

# cohere-transcribe シリーズ
> **説明**
>
> - ライセンス：Apache 2.0。商用利用・再配布が可能
> - ベースモデルは [`CohereLabs/cohere-transcribe-03-2026`](https://huggingface.co/CohereLabs/cohere-transcribe-03-2026) を採用。**2BパラメータのConformerエンコーダ + 軽量Transformerデコーダ**構成。50万時間の高品質音声テキストペアでゼロから学習。同規模のASRモデルと比較し、推論スループットを最大3倍に向上。
> - 入力前処理：音声は自動的に16kHzにリサンプリング。ステレオなど複数チャンネル入力は平均処理でモノラル化し、log-Melスペクトログラムへ変換。長時間音声は自動的にチャンク分割・再結合され、1時間級の音声書き起こしに対応。
> - 出力仕様：**句読点は標準で有効。パラメータにより無効化可能**。
> - 制限事項：**タイムスタンプ、話者分離、自動言語判別機能は搭載されていません**。推論実行前に対象言語を手動で指定する必要があります。言語混在音声では認識精度が不安定。背景ノイズをテキストとして誤出力する場合があるため、VAD（音声区間検出）と併用することを推奨。
> - モデル性能：公式ASRベンチマークで平均WER 5.42%を達成。会議録音・長文音声で高い精度を発揮し、Whisper Large v3をはじめとする主要なオープンソースASRモデルを上回る性能。
> - エコシステム対応：Transformers、vLLM、MLX、Rust、WebGPUにネイティブ対応。ブラウザ、Apple Silicon、サーバーなど複数プラットフォームにデプロイ可能。

対応言語・地域コード一覧：
```
zh-CN: 中国語（普通話）
en-US: 英語（米国）、en-GB: 英語（英国）
fr-FR: フランス語（フランス）
de-DE: ドイツ語（ドイツ）
it-IT: イタリア語（イタリア）
es-ES: スペイン語（スペイン）
pt-PT: ポルトガル語（ポルトガル）
el-GR: ギリシャ語（ギリシャ）
nl-NL: オランダ語（オランダ）
pl-PL: ポーランド語（ポーランド）
ja-JP: 日本語
ko-KR: 韓国語
vi-VN: ベトナム語
ar-GLA: アラビア語、ar-MA: アラビア語（モロッコ）、ar-SA: アラビア語（サウジアラビア）、ar-EG: アラビア語（エジプト）、ar-KW: アラビア語（クウェート）、ar-LY: アラビア語（リビア）、ar-JO: アラビア語（ヨルダン）、ar-AE: アラビア語（UAE）、ar-LVT: アラビア語（レバント地域）
```

### cohere-transcribe モデル
| モデル名 | 種別 | 対応言語 | 句読点 | タイムスタンプ | ダウンロードリンク |
| ----------------------------- | --- | ---- | -- | --- | ------------------------------------------------------------------------------------- |
| cohere-transcribe-03-2026-int8-onnx | 非ストリーミング | 14言語 | 切替可能 | 不可 | [modelscope](https://modelscope.cn/models/manyeyes/cohere-transcribe-03-2026-int8-onnx) |

---

## v1.0/ja/models/asr/dolphin.md

# DolphinAsr シリーズ

> **説明**  
> - License: Apache 2.0
> - `opt`：最適化バージョン。オーディオ特徴抽出モジュールをモデルから分離し、推論オーバーヘッドを低減  
> - 完全対応言語および地域コード対応表：
> ```
> zh-CN: 中国語(普通話)，zh-TW: 中国語(台湾)，zh-WU: 中国語(呉語)，zh-SICHUAN: 中国語(四川話)，zh-SHANXI: 中国語(山西話)，zh-ANHUI: 中国語(安徽話)，zh-TIANJIN: 中国語(天津話)，zh-NINGXIA: 中国語(寧夏話)，zh-SHAANXI: 中国語(陝西話)，zh-HEBEI: 中国語(河北話)，zh-SHANDONG: 中国語(山東話)，zh-GUANGDONG: 中国語(広東話)，zh-SHANGHAI: 中国語(上海話)，zh-HUBEI: 中国語(湖北話)，zh-LIAONING: 中国語(遼寧話)，zh-GANSU: 中国語(甘粛話)，zh-FUJIAN: 中国語(福建話)，zh-HUNAN: 中国語(湖南話)，zh-HENAN: 中国語(河南話)，zh-YUNNAN: 中国語(雲南話)，zh-MINNAN: 中国語(閩南語)，zh-WENZHOU: 中国語(温州話)
> ja-JP: 日本語，th-TH: タイ語，ru-RU: ロシア語，ko-KR: 韓国語，id-ID: インドネシア語，vi-VN: ベトナム語
> ct-NULL: 広東語，ct-HK: 広東語(香港)，ct-GZ: 広東語(広東)
> hi-IN: ヒンディー語，ur-IN: ウルドゥー語(インド)，ur-PK: ウルドゥー語，ms-MY: マレー語，uz-UZ: ウズベク語
> ar-MA: アラビア語(モロッコ)，ar-GLA: アラビア語，ar-SA: アラビア語(サウジアラビア)，ar-EG: アラビア語(エジプト)，ar-KW: アラビア語(クウェート)，ar-LY: アラビア語(リビア)，ar-JO: アラビア語(ヨルダン)，ar-AE: アラビア語(アラブ首長国連邦)，ar-LVT: アラビア語(レバント)
> fa-IR: ペルシア語，bn-BD: ベンガル語
> ta-SG: タミル語(シンガポール)，ta-LK: タミル語(スリランカ)，ta-IN: タミル語(インド)，ta-MY: タミル語(マレーシア)
> te-IN: テルグ語，ug-NULL: ウイグル語，ug-CN: ウイグル語，gu-IN: グジャラート語
> my-MM: ビルマ語，tl-PH: タガログ語，kk-KZ: カザフ語，or-IN: オリヤー語，ne-NP: ネパール語
> mn-MN: モンゴル語，km-KH: クメール語，jv-ID: ジャワ語，lo-LA: ラオ語，si-LK: シンハラ語
> fil-PH: フィリピノ語，ps-AF: パシュトー語，pa-IN: パンジャブ語，kab-NULL: カビル語
> ba-NULL: バシキール語，ks-IN: カシミール語，tg-TJ: タジク語，su-ID: スンダ語
> mr-IN: マラーティー語，ky-KG: キルギス語，az-AZ: アゼルバイジャン語
> ```

## DolphinAsr-base モデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| DolphinAsr-base-onnx | 非ストリーミング | 多言語 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-onnx) |
| DolphinAsr-base-int8-onnx | 非ストリーミング | 多言語 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-int8-onnx) |
| DolphinAsr-base-onnx-opt | 非ストリーミング | 多言語 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-onnx-opt) |
| DolphinAsr-base-int8-onnx-opt | 非ストリーミング | 多言語 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-base-int8-onnx-opt) |

## DolphinAsr-small モデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| DolphinAsr-small-onnx | 非ストリーミング | 多言語 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-small-onnx) |
| DolphinAsr-small-int8-onnx | 非ストリーミング | 多言語 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-small-int8-onnx) |
| DolphinAsr-small-onnx-opt | 非ストリーミング | 多言語 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-small-onnx-opt) |
| DolphinAsr-small-int8-onnx-opt | 非ストリーミング | 多言語 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/DolphinAsr-small-int8-onnx-opt) |


---

## v1.0/ja/models/asr/funasr.md

# FunASR シリーズ

## Paraformer 中英モデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| paraformer-large-zh-en-onnx-offline | 非ストリーミング | 中国語(zh), 英語(en) | なし | なし | [huggingface](https://huggingface.co/manyeyes/speech_paraformer-large_asr_nat-zh-cn-16k-common-vocab8404-onnx), [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-en-onnx-offline) |
| paraformer-large-zh-en-timestamp-onnx-offline | 非ストリーミング | 中国語、英語 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-en-timestamp-onnx-offline) |
| paraformer-large-en-onnx-offline | 非ストリーミング | 英語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-en-onnx-offline) |
| paraformer-large-zh-en-onnx-online | ストリーミング | 中国語、英語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-en-onnx-online) |

## Paraformer 粤/中英多言語モデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| paraformer-large-zh-yue-en-timestamp-onnx-offline-dengcunqin-20240805 | 非ストリーミング | 中、広東語、英 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-yue-en-timestamp-onnx-offline-dengcunqin-20240805) |
| paraformer-large-zh-yue-en-onnx-offline-dengcunqin-20240805 | 非ストリーミング | 中、広東語、英 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-yue-en-onnx-offline-dengcunqin-20240805) |
| paraformer-large-zh-yue-en-onnx-online-dengcunqin-20240208 | ストリーミング | 中、広東語、英 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-large-zh-yue-en-onnx-online-dengcunqin-20240208) |

## SeACo-Paraformer ホットワードカスタマイズモデル

SeACoParaformerは、アリババ音声実験室が提案した次世代のホットワードカスタマイズ非自己回帰音声認識モデルです。従来のCLASベースのホットワードカスタマイズ方式と比較して、ホットワードモジュールとASRモデルを分離し、事後確率融合によりホットワードを促進することで、促進プロセスを可視化・制御可能にし、ホットワードの再現率を大幅に向上させています。

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| paraformer-seaco-large-zh-timestamp-onnx-offline | 非ストリーミング | 中国語、ホットワードカスタマイズ対応 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/paraformer-seaco-large-zh-timestamp-onnx-offline) |

## SenseVoice モデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| sensevoice-small-onnx | 非ストリーミング | 中、広東語、英、日、韓 | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/sensevoice-small-onnx) |
| sensevoice-small-int8-onnx | 非ストリーミング | 中、広東語、英、日、韓 | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/sensevoice-small-int8-onnx) |
| sensevoice-small-wenetspeech-yue-onnx | 非ストリーミング | 広東語、中、英、日、韓 | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/sensevoice-small-wenetspeech-yue-onnx) |
| sensevoice-small-wenetspeech-yue-int8-onnx | 非ストリーミング | 広東語、中、英、日、韓 | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/sensevoice-small-wenetspeech-yue-int8-onnx) |
| sensevoice-small-split-embed-onnx | 非ストリーミング | 中、広東語、英、日、韓 | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/sensevoice-small-split-embed-onnx) |


---

## v1.0/ja/models/asr/fun-asr.md

# Fun-ASR シリーズ

> **説明**  
> - モデル背景：通義実験室が発表した**エンドツーエンド音声認識大モデル**。数千万時間の実音声データで事前学習され、強力な文脈理解と業界適応能力を持つ  
> - 機能特性：全シリーズ**非ストリーミング、句読点対応、タイムスタンプ対応**。低遅延リアルタイム書き起こしをサポートし、遠距離・高騒音環境での認識精度は93%に達する  
> - バージョン識別子の説明：  
>   - `int8`：INT8量子化バージョン。サイズが小さく、推論速度が高速で、エッジ展開に適する  
>   - `LLM`：大モデル強化版。文脈理解がより強力で、認識幻覚を抑制  
>   - `CTC`：古典的なCTCアーキテクチャの軽量版。推論が軽量  
>   - `MLT`：多言語汎用版。31言語をカバー  
>   - `split-adaptor`：特徴適応モジュールを分離して展開するバージョン  
> - 言語と能力の説明：  
>   - **Fun-ASR-Nano**：中国語、英語、日本語に対応。7つの方言（呉語、広東語、閩語、客家語、贛語、湘語、晋語）。26の地方訛り（河南、山西、湖北、四川、重慶、雲南、貴州、広東、広西、陝西、河北、山東、安徽、天津、寧夏、遼寧、甘粛、湖南、黒竜江、吉林、内モンゴル、江蘇、浙江、福建、江西、海南）。歌詞認識、ラップ音声認識もサポート  
>   - **Fun-ASR-MLT-Nano**：合計31言語に対応：中国語、英語、広東語、日本語、韓国語、ベトナム語、インドネシア語、タイ語、マレー語、フィリピノ語、アラビア語、ヒンディー語、ブルガリア語、クロアチア語、チェコ語、デンマーク語、オランダ語、エストニア語、フィンランド語、ギリシャ語、ハンガリー語、アイルランド語、ラトビア語、リトアニア語、マルタ語、ポーランド語、ポルトガル語、ルーマニア語、スロバキア語、スロベニア語、スウェーデン語  
> - 業界優位性：教育、金融などの垂直領域で優れた性能を発揮し、専門用語を正確に認識し、幻覚生成や言語混同の問題を効果的に抑制

## Fun-ASR-Nano モデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Fun-ASR-Nano-2512-LLM-onnx | 非ストリーミング | 中・英・日、7方言+26地方訛り、歌詞/ラップ認識を含む | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-LLM-onnx) |
| Fun-ASR-Nano-2512-LLM-int8-onnx | 非ストリーミング | 同上 | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-LLM-int8-onnx) |
| Fun-ASR-Nano-2512-LLM-split-adaptor-onnx | 非ストリーミング | 同上 | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-LLM-split-adaptor-onnx) |
| Fun-ASR-Nano-2512-LLM-split-adaptor-int8-onnx | 非ストリーミング | 同上 | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-LLM-split-adaptor-int8-onnx) |
| Fun-ASR-Nano-2512-CTC-onnx | 非ストリーミング | 同上 | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-CTC-onnx) |
| Fun-ASR-Nano-2512-CTC-int8-onnx | 非ストリーミング | 同上 | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-Nano-2512-CTC-int8-onnx) |

## Fun-ASR-MLT-Nano モデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Fun-ASR-MLT-Nano-2512-onnx | 非ストリーミング | 31言語の多言語 | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-MLT-Nano-2512-onnx) |
| Fun-ASR-MLT-Nano-2512-int8-onnx | 非ストリーミング | 31言語の多言語 | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/Fun-ASR-MLT-Nano-2512-int8-onnx) |


---

## v1.0/ja/models/asr/k2.md

# K2TransducerAsr シリーズ

## ストリーミングモデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| k2transducer-lstm-en-onnx-online-csukuangfj-20220903 | ストリーミング | 英語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-lstm-en-onnx-online-csukuangfj-20220903) |
| k2transducer-lstm-zh-onnx-online-csukuangfj-20221014 | ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-lstm-zh-onnx-online-csukuangfj-20221014) |
| k2transducer-zipformer-en-onnx-online-weijizhuang-20221202 | ストリーミング | 英語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-en-onnx-online-weijizhuang-20221202) |
| k2transducer-zipformer-en-onnx-online-zengwei-20230517 | ストリーミング | 英語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-en-onnx-online-zengwei-20230517) |
| k2transducer-zipformer-multi-zh-hans-onnx-online-20231212 | ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-multi-zh-hans-onnx-online-20231212) |
| k2transducer-zipformer-ko-onnx-online-johnbamma-20240612 | ストリーミング | 韓国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ko-onnx-online-johnbamma-20240612) |
| k2transducer-zipformer-ctc-small-zh-onnx-online-20250401 | ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ctc-small-zh-onnx-online-20250401) |
| k2transducer-zipformer-large-zh-onnx-online-yuekai-20250630 | ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-large-zh-onnx-online-yuekai-20250630) |
| k2transducer-zipformer-xlarge-zh-onnx-online-yuekai-20250630 | ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-xlarge-zh-onnx-online-yuekai-20250630) |
| k2transducer-zipformer-ctc-large-zh-onnx-online-yuekai-20250630 | ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ctc-large-zh-onnx-online-yuekai-20250630) |
| k2transducer-zipformer-ctc-xlarge-zh-onnx-online-yuekai-20250630 | ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ctc-xlarge-zh-onnx-online-yuekai-20250630) |
|k2transducer-zipformer-x-asr-zh-en-160ms-onnx-online-20260601|ストリーミング|中国語・英語|対応|非対応|[modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-x-asr-zh-en-160ms-onnx-online-20260601)|
|k2transducer-zipformer-x-asr-zh-en-480ms-onnx-online-20260601|ストリーミング|中国語・英語|対応|非対応|[modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-x-asr-zh-en-480ms-onnx-online-20260601)|


## 非ストリーミングモデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| k2transducer-conformer-en-onnx-offline-csukuangfj-20220513 | 非ストリーミング | 英語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-conformer-en-onnx-offline-csukuangfj-20220513) |
| k2transducer-conformer-zh-onnx-offline-luomingshuang-20220727 | 非ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-conformer-zh-onnx-offline-luomingshuang-20220727) |
| k2transducer-zipformer-en-onnx-offline-yfyeung-20230417 | 非ストリーミング | 英語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-en-onnx-offline-yfyeung-20230417) |
| k2transducer-zipformer-large-en-onnx-offline-zengwei-20230516 | 非ストリーミング | 英語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-large-en-onnx-offline-zengwei-20230516) |
| k2transducer-zipformer-small-en-onnx-offline-zengwei-20230516 | 非ストリーミング | 英語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-small-en-onnx-offline-zengwei-20230516) |
| k2transducer-zipformer-zh-onnx-offline-wenetspeech-20230615 | 非ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-zh-onnx-offline-wenetspeech-20230615) |
| k2transducer-zipformer-zh-onnx-offline-multi-zh-hans-20230902 | 非ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-zh-onnx-offline-multi-zh-hans-20230902) |
| k2transducer-zipformer-zh-en-onnx-offline-20231122 | 非ストリーミング | 中英語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-zh-en-onnx-offline-20231122) |
| k2transducer-zipformer-cantonese-onnx-offline-20240313 | 非ストリーミング | 広東語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-cantonese-onnx-offline-20240313) |
| k2transducer-zipformer-th-onnx-offline-yfyeung-20240620 | 非ストリーミング | タイ語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-th-onnx-offline-yfyeung-20240620) |
| k2transducer-zipformer-ja-onnx-offline-reazonspeech-20240801 | 非ストリーミング | 日本語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ja-onnx-offline-reazonspeech-20240801) |
| k2transducer-zipformer-ru-onnx-offline-20240918 | 非ストリーミング | ロシア語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ru-onnx-offline-20240918) |
| k2transducer-zipformer-vi-onnx-offline-20250420 | 非ストリーミング | ベトナム語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-vi-onnx-offline-20250420) |
| k2transducer-zipformer-ctc-zh-onnx-offline-20250703 | 非ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ctc-zh-onnx-offline-20250703) [github](https://github.moeyy.xyz/https://github.com/k2-fsa/sherpa-onnx/releases/download/asr-models/sherpa-onnx-zipformer-ctc-zh-int8-2025-07-03.tar.bz2) |
| k2transducer-zipformer-ctc-small-zh-onnx-offline-20250716 | 非ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/k2transducer-zipformer-ctc-small-zh-onnx-offline-20250716) |


---

## v1.0/ja/models/asr/fireredasr.md

# FireRedAsr シリーズ

## FireRedAsr-AED 中英モデル（v1）

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| fireredasr-aed-large-zh-en-onnx-offline-20250124 | 非ストリーミング | 中国語、英語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr-aed-large-zh-en-onnx-offline-20250124) |

## FireRedAsr2-AED 中英モデル（v2）

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| fireredasr2-aed-large-zh-en-onnx-offline-20260212 | 非ストリーミング | 中国語、英語 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr2-aed-large-zh-en-onnx-offline-20260212) |
| fireredasr2-aed-large-zh-en-int8-onnx-offline-20260212 | 非ストリーミング | 中国語、英語 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr2-aed-large-zh-en-int8-onnx-offline-20260212) |
| fireredasr2-aed-large-zh-en-onnx-selfcrosskv-offline-20260212 | 非ストリーミング | 中国語、英語 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr2-aed-large-zh-en-onnx-selfcrosskv-offline-20260212) |
| fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskv-offline-20260212 | 非ストリーミング | 中国語、英語 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskv-offline-20260212) |
| fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskvstack-offline-20260212 | 非ストリーミング | 中国語、英語 | なし | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/fireredasr2-aed-large-zh-en-int8-onnx-selfcrosskvstack-offline-20260212) |


---

## v1.0/ja/models/asr/medasr.md

# MedAsr シリーズ

> **説明**  
> - モデルアーキテクチャ：**Conformer** ベース。Google Health が発表した医療シーン向け音声認識モデル  
> - 適用シーン：放射線科の口述、医師と患者の対話、医学文書の書き起こしなど、医療向けディクテーションタスクに適合  
> - 対応言語：**英語のみ**（主に米国英語）  
> - モデル特徴：約5000時間の医療音声データで事前学習され、医学専門用語の認識に強い。非標準的な薬品名や日時といった構造化データの認識にはばらつきがあるため、業務シーンに合わせた追加のファインチューニングを推奨

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| medasr-onnx | 非ストリーミング | 英語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/medasr-onnx) |


---

## v1.0/ja/models/asr/moonshine.md

# moonshine シリーズ

## moonshine-tiny モデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| moonshine-tiny-onnx | 非ストリーミング | 英語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-onnx) |
| moonshine-tiny-int8-onnx | 非ストリーミング | 英語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-int8-onnx) |
| moonshine-tiny-en-onnx | 非ストリーミング | 英語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-en-onnx) |
| moonshine-tiny-zh-onnx | 非ストリーミング | 中国語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-zh-onnx) |
| moonshine-tiny-zh-int8-onnx | 非ストリーミング | 中国語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-zh-int8-onnx) |
| moonshine-tiny-vi-onnx | 非ストリーミング | ベトナム語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-vi-onnx) |
| moonshine-tiny-vi-int8-onnx | 非ストリーミング | ベトナム語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-vi-int8-onnx) |
| moonshine-tiny-uk-onnx | 非ストリーミング | ウクライナ語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-uk-onnx) |
| moonshine-tiny-uk-int8-onnx | 非ストリーミング | ウクライナ語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-uk-int8-onnx) |
| moonshine-tiny-ko-onnx | 非ストリーミング | 韓国語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ko-onnx) |
| moonshine-tiny-ko-int8-onnx | 非ストリーミング | 韓国語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ko-int8-onnx) |
| moonshine-tiny-ja-onnx | 非ストリーミング | 日本語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ja-onnx) |
| moonshine-tiny-ja-int8-onnx | 非ストリーミング | 日本語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ja-int8-onnx) |
| moonshine-tiny-ar-onnx | 非ストリーミング | アラビア語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ar-onnx) |
| moonshine-tiny-ar-int8-onnx | 非ストリーミング | アラビア語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-ar-int8-onnx) |
| moonshine-tiny-fr-onnx | 非ストリーミング | フランス語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-fr-onnx) |
| moonshine-tiny-fr-int8-onnx | 非ストリーミング | フランス語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-tiny-fr-int8-onnx) |

## moonshine-base モデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| moonshine-base-onnx | 非ストリーミング | 英語 | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/moonshine-base-onnx) |
| moonshine-base-int8-onnx | 非ストリーミング | 英語 | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/moonshine-base-int8-onnx) |
| moonshine-base-en-onnx | 非ストリーミング | 英語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-en-onnx) |
| moonshine-base-zh-onnx | 非ストリーミング | 中国語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-zh-onnx) |
| moonshine-base-zh-int8-onnx | 非ストリーミング | 中国語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-zh-int8-onnx) |
| moonshine-base-vi-onnx | 非ストリーミング | ベトナム語 | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/moonshine-base-vi-onnx) |
| moonshine-base-vi-int8-onnx | 非ストリーミング | ベトナム語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-vi-int8-onnx) |
| moonshine-base-uk-onnx | 非ストリーミング | ウクライナ語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-uk-onnx) |
| moonshine-base-uk-int8-onnx | 非ストリーミング | ウクライナ語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-uk-int8-onnx) |
| moonshine-base-ko-onnx | 非ストリーミング | 韓国語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ko-onnx) |
| moonshine-base-ko-int8-onnx | 非ストリーミング | 韓国語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ko-int8-onnx) |
| moonshine-base-ja-onnx | 非ストリーミング | 日本語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ja-onnx) |
| moonshine-base-ja-int8-onnx | 非ストリーミング | 日本語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ja-int8-onnx) |
| moonshine-base-ar-onnx | 非ストリーミング | アラビア語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ar-onnx) |
| moonshine-base-ar-int8-onnx | 非ストリーミング | アラビア語 | あり | なし | [modelscope](https://modelscope.cn/models/manyeyes/moonshine-base-ar-int8-onnx) |


---

## v1.0/ja/models/asr/parakeet.md

# Parakeet シリーズ

> **一般注記**  
> - `int8` = 量子化版、サイズが小さく推論が高速  
> - `selfcrosskv` / `selfcrosskvstack` = 推論最適化バリアント（Parakeetシリーズには該当なし）  
> - 一部モデルは HuggingFace または GitHub のダウンロードソースを提供、各表を参照

## Parakeet シリーズ

> **注記**  
> - モデルアーキテクチャ：NVIDIA **FastConformer-TDT-CTC**（ハイブリッドアーキテクチャ）  
> - シリーズ構成：  
>   - `tdt-0.6b`：標準 TDT モデル、0.6B パラメータ、句読点・大文字・タイムスタンプをサポート  
>   - `tdt_ctc`：CTC を組み合わせた TDT モデル（110M / 0.6B パラメータ）。110M 英語モデルと 0.6B 日本語モデルは句読点をサポート  
> - バージョン識別子：  
>   - `v2`：英語モデル、句読点・大文字・タイムスタンプをサポート  
>   - `v3` / `multilingual`：多言語モデル、欧州 25 言語をサポート、自動言語検出、句読点・大文字・タイムスタンプをサポート  
> - ライセンス：バージョンと配布経路により異なります。現行の NVIDIA NIM カードでは v2 が **NVIDIA Community Model License**、v3 が **NVIDIA Open Model License**。110M 英語版と 0.6B 日本語版の公式 Hugging Face カードは **CC-BY-4.0**。実際にダウンロードするバージョンの公式カードと ManySpeech モデルページを確認してください  
> - ユースケース：高スループットの音声文字起こし、多言語会話 AI、字幕生成、音声分析など

### 1. Parakeet-TDT 英語モデル（v2）

> **詳細特徴**  
> - **サポート言語**：英語  
> - **句読点と大文字**：句読点と正しい大文字小文字を出力  
> - **タイムスタンプ**：単語レベル、文字レベル、セグメントレベルの正確なタイムスタンプ予測をサポート  
> - **長音声**：フルアテンションにより、最大 24 分の音声を一度に文字起こし可能  
> - **アーキテクチャ**：FastConformer エンコーダ + TDT デコーダ、600M パラメータ  
> - **入力**：16 kHz モノラル .wav または .flac  
> - **出力**：句読点と大文字を含むテキスト文字列  
> - **パフォーマンス**：Hugging Face ASR リーダーボードで RTFx 3386.02（NVIDIA 技術ブログの数値）  
> - **リリース日**：2025-05-01  
> - **ライセンス**：現行の NVIDIA NIM カードは NVIDIA Community Model License。以前の Hugging Face カードは CC-BY-4.0。ダウンロードするバージョンの公式カードを確認してください  

| モデル名 | タイプ | サポート言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| parakeet-tdt-0.6b-v2-en-onnx | 非ストリーミング | 英語 | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt-0.6b-v2-en-onnx) |
| parakeet-tdt-0.6b-v2-en-int8-onnx | 非ストリーミング | 英語 | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt-0.6b-v2-en-int8-onnx) |

### 2. Parakeet-TDT 多言語モデル（v3）

> **詳細特徴**  
> - **サポート言語**（欧州 25 言語）：ブルガリア語 (bg)、クロアチア語 (hr)、チェコ語 (cs)、デンマーク語 (da)、オランダ語 (nl)、英語 (en)、エストニア語 (et)、フィンランド語 (fi)、フランス語 (fr)、ドイツ語 (de)、ギリシャ語 (el)、ハンガリー語 (hu)、イタリア語 (it)、ラトビア語 (lv)、リトアニア語 (lt)、マルタ語 (mt)、ポーランド語 (pl)、ポルトガル語 (pt)、ルーマニア語 (ro)、スロバキア語 (sk)、スロベニア語 (sl)、スペイン語 (es)、スウェーデン語 (sv)、ロシア語 (ru)、ウクライナ語 (uk)  
> - **自動言語検出**：追加プロンプト不要、モデルが音声の言語を自動識別  
> - **句読点と大文字**：句読点と正しい大文字小文字を出力  
> - **タイムスタンプ**：正確な単語レベルおよびセグメントレベルのタイムスタンプをサポート  
> - **長音声**：A100 80GB でフルアテンション使用時 24 分まで、ローカルアテンション使用時 3 時間まで処理可能  
> - **アーキテクチャ**：FastConformer エンコーダ + TDT デコーダ、600M パラメータ、Granary データセット（670,000+ 時間）で学習  
> - **入力**：16 kHz モノラル .wav または .flac  
> - **出力**：句読点と大文字を含むテキスト文字列  
> - **リリース日**：2025-08-14（Hugging Face）  
> - **ライセンス**：NVIDIA Open Model License  

| モデル名 | タイプ | サポート言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| parakeet-tdt-0.6b-v3-multilingual-onnx | 非ストリーミング | 欧州 25 言語（上記参照） | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt-0.6b-v3-multilingual-onnx) |
| parakeet-tdt-0.6b-v3-multilingual-int8-onnx | 非ストリーミング | 欧州 25 言語（上記参照） | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt-0.6b-v3-multilingual-int8-onnx) |

### 3. Parakeet-TDT-CTC 英語モデル（110M）

> **詳細特徴**  
> - **モデル開発**：NVIDIA NeMo と Suno.ai チームの共同開発  
> - **アーキテクチャ**：ハイブリッド FastConformer-TDT-CTC、約 **114M パラメータ**  
> - **サポート言語**：英語  
> - **句読点と大文字**：✅ 句読点と大文字（PnC）をサポート  
> - **タイムスタンプ**：デフォルトの TDT デコーダでタイムスタンプ出力可能。CTC デコーダに切り替えるとテキストのみ（タイムスタンプなし）  
> - **長音声**：フルアテンション、1 パスで最大 **20 分**  
> - **パフォーマンス**：Hugging Face ASR 評価セットでの平均 RTFx ~5300（A100）  
> - **入力**：16 kHz モノラル .wav または .flac  
> - **出力**：句読点と大文字を含むテキスト文字列  
> - **ライセンス**：CC-BY-4.0（NVIDIA Hugging Face 公式モデルカード）  

| モデル名 | タイプ | サポート言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| parakeet-tdt_ctc-110m-en-onnx | 非ストリーミング | 英語 | あり | あり（TDTデコーダ） | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt_ctc-110m-en-onnx) |
| parakeet-tdt_ctc-110m-en-int8-onnx | 非ストリーミング | 英語 | あり | あり（TDTデコーダ） | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt_ctc-110m-en-int8-onnx) |

> **注記**：ONNX エクスポート版はデフォルトで TDT デコーダを使用するため、タイムスタンプをサポートします。CTC デコーダに切り替える場合は、ネイティブの NeMo モデルの使用説明を参照してください。

### 4. Parakeet-TDT-CTC 日本語モデル（0.6B）

> **詳細特徴**  
> - **モデル開発**：NVIDIA NeMo チームによる開発  
> - **アーキテクチャ**：ハイブリッド FastConformer-TDT-CTC、**約 0.6B（600M）パラメータ**  
>   - FastConformer：8 倍の depthwise 分離可能な畳み込みダウンサンプリングを使用し、推論を高速化  
>   - TDT（Token-and-Duration Transducer）：トークンと duration を同時予測することで、ほとんどの blank 予測をスキップ（本モデルの duration 最大 4 フレーム）、推論を大幅に高速化  
> - **サポート言語**：日本語  
> - **句読点**：✅ 句読点をサポート  
> - **タイムスタンプ**：デフォルトの TDT デコーダでタイムスタンプ出力可能  
> - **長音声**：明確な指定なし  
> - **入力**：16 kHz モノラル .wav または .flac  
> - **出力**：句読点を含むテキスト文字列  
> - **ライセンス**：CC-BY-4.0（NVIDIA Hugging Face 公式モデルカード）  

| モデル名 | タイプ | サポート言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| parakeet-tdt_ctc-0.6b-ja-onnx | 非ストリーミング | 日本語 | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt_ctc-0.6b-ja-onnx) |
| parakeet-tdt_ctc-0.6b-ja-int8-onnx | 非ストリーミング | 日本語 | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/parakeet-tdt_ctc-0.6b-ja-int8-onnx) |

---

> **補足説明**  
> - 句読点とタイムスタンプのサポート状況まとめ：  
>   - ✅ **v2 英語モデル**：句読点・大文字・タイムスタンプ  
>   - ✅ **v3 多言語モデル**：句読点・大文字・タイムスタンプ  
>   - ✅ **CTC 110M 英語モデル**：句読点・大文字、タイムスタンプは TDT デコーダ経由  
>   - ✅ **CTC 0.6B 日本語モデル**：句読点、タイムスタンプは TDT デコーダ経由  
> - すべての ONNX モデルはエッジおよびクラウド展開に適しており、int8 バージョンはより小型で高速  
> - ライセンスはバージョンと配布経路で変わります：現行 NIM カードでは v2 が NVIDIA Community Model License、v3 が NVIDIA Open Model License、110M と日本語 0.6B の公式カードは CC-BY-4.0。商用利用前に、ダウンロードするバージョンのモデルカードと ModelScope モデルページを確認してください  
> - 日本語モデルの TDT duration は 4 フレームで、大幅な推論高速化を実現。詳細なパフォーマンス指標は NVIDIA 公式ドキュメントを参照


---

## v1.0/ja/models/asr/wenet.md

# WeNet シリーズ

## ストリーミングモデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| wenet-u2pp-conformer-aishell-onnx-online-20210601 | ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-aishell-onnx-online-20210601) |
| wenet-u2pp-conformer-wenetspeech-onnx-online-20220506 | ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-onnx-online-20220506) |
| wenet-u2pp-conformer-wenetspeech-int8-onnx-online-20220506 | ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-int8-onnx-online-20220506) |
| wenet-u2pp-conformer-gigaspeech-onnx-online-20210728 | ストリーミング | 英語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-gigaspeech-onnx-online-20210728) |

## 非ストリーミングモデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| wenet-u2pp-conformer-aishell-onnx-offline-20210601 | 非ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-aishell-onnx-offline-20210601) |
| wenet-u2pp-conformer-wenetspeech-onnx-offline-20220506 | 非ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-onnx-offline-20220506) |
| wenet-u2pp-conformer-wenetspeech-int8-onnx-offline-20220506 | 非ストリーミング | 中国語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-wenetspeech-int8-onnx-offline-20220506) |
| wenet-u2pp-conformer-gigaspeech-onnx-offline-20210728 | 非ストリーミング | 英語 | なし | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/wenet-u2pp-conformer-gigaspeech-onnx-offline-20210728) |


---

## v1.0/ja/models/asr/whisper.md

# Whisper シリーズ

> **説明**  
> 1. 末尾に `-kv` が付くものは、KV Cache推論高速化を有効にしたバージョン  
> 2. 全シリーズ**句読点対応、タイムスタンプ対応**。デフォルトで段落レベルのタイムスタンプを出力し、パラメータで単語レベルのタイムスタンプも有効化可能  
> 3. 言語範囲：  
>    - 標準多言語版（tiny/small/medium/large-v1/large-v2）：合計 **99言語**（中国語、広東語、英語、日本語、韓国語、ロシア語、アラビア語、ベトナム語、ウクライナ語など世界の主要言語を含む）  
>    - large-v3 / large-v3-turbo シリーズ：99言語に加え低リソース言語を拡張し、合計約 **106言語**。新たに追加されたもの：**ズールー語（zu）、マオリ語（mi）、スワヒリ語（sw）、ハウサ語（ha）** など。言語識別効果が顕著に向上  

## whisper-tiny モデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | KV | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| whisper-tiny-onnx | 非ストリーミング | 99言語の多言語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-tiny-onnx) |
| whisper-tiny-onnx-kv | 非ストリーミング | 99言語の多言語 | あり | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-tiny-onnx-kv) |
| whisper-tiny-en-onnx | 非ストリーミング | 英語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-tiny-en-onnx) |

## whisper-small モデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | KV | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| whisper-small-onnx | 非ストリーミング | 99言語の多言語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-small-onnx) |
| whisper-small-en-onnx | 非ストリーミング | 英語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-small-en-onnx) |
| whisper-small-cantonese-onnx | 非ストリーミング | 広東語、中国語、英語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-small-cantonese-onnx) |

## whisper-medium モデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | KV | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| whisper-medium-onnx | 非ストリーミング | 99言語の多言語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-medium-onnx) |
| whisper-medium-int8-onnx-kv | 非ストリーミング | 99言語の多言語 | あり | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-medium-int8-onnx-kv) |
| whisper-medium-en-onnx | 非ストリーミング | 英語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-medium-en-onnx) |
| whisper-medium-yue-onnx-kv | 非ストリーミング | 広東語 | あり | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-medium-yue-onnx-kv) |
| whisper-medium-yue-int8-onnx-kv | 非ストリーミング | 広東語 | あり | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-medium-yue-int8-onnx-kv) |

## whisper-large モデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | KV | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| whisper-large-v1-onnx | 非ストリーミング | 99言語の多言語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v1-onnx) |
| whisper-large-v2-onnx | 非ストリーミング | 99言語の多言語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v2-onnx) |
| whisper-large-v3-onnx | 非ストリーミング | 約106言語の多言語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v3-onnx) |
| whisper-large-v3-turbo-onnx | 非ストリーミング | 約106言語の多言語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v3-turbo-onnx) |
| whisper-large-v3-turbo-zh-onnx | 非ストリーミング | 中国語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v3-turbo-zh-onnx) |
| whisper-large-v3-turbo-zh-int8-onnx-kv-belle-20241016 | 非ストリーミング | 中国語 | あり | あり | あり | [modelscope](https://www.modelscope.cn/models/manyeyes/whisper-large-v3-turbo-zh-int8-onnx-kv-belle-20241016) |

## Distil-Whisper モデル

| モデル名 | タイプ | 対応言語 | 句読点 | タイムスタンプ | KV | ダウンロード先 |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| distil-whisper-small-en-onnx | 非ストリーミング | 英語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-small-en-onnx) |
| distil-whisper-medium-en-onnx | 非ストリーミング | 英語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-medium-en-onnx) |
| distil-whisper-large-v2-en-onnx | 非ストリーミング | 英語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-large-v2-en-onnx) |
| distil-whisper-large-v3-en-onnx | 非ストリーミング | 英語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-large-v3-en-onnx) |
| distil-whipser-large-v3.5-en-onnx | 非ストリーミング | 英語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whipser-large-v3.5-en-onnx) |
| distil-whisper-large-v2-multi-hans-onnx | 非ストリーミング | 中国語（99言語の多言語互換） | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-large-v2-multi-hans-onnx) |
| distil-whisper-small-cantonese-onnx-alvanlii-20240404 | 非ストリーミング | 広東語、中国語、英語 | あり | あり | なし | [modelscope](https://www.modelscope.cn/models/manyeyes/distil-whisper-small-cantonese-onnx-alvanlii-20240404) |


---

## v1.0/ja/models/vad/index.md

# 音声端点検出（VAD）モデル

VAD（Voice Activity Detection）は、音声内で発話が始まる位置と終わる位置を見つけます。ASR の前処理として無音や無意味なノイズを除くほか、`manyspeech vad` で単独実行して発話区間を出力できます。

## 利用可能なモデル

| モデル | 特徴 | 適したシーン | ドキュメント |
| :--- | :--- | :--- | :--- |
| FSMN-VAD | 精度と速度のバランスが良く、ManySpeech のデフォルト | 会議、講義、静かな録音 | [FSMN-VAD シリーズ](./fsmn-vad) |
| Silero-VAD | 雑音の多い環境でよりロバスト | 電話、屋外、遠隔、複数話者の音声 | [Silero-VAD シリーズ](./silero-vad) |

ASR 内で VAD を切り替えるにはグローバルな `--vad` オプションを使います。例：`manyspeech --vad silero-vad-v6-onnx asr -t online -i mic`。詳細は[モデル選定ガイド](/cli/models/selection-guide/)をご覧ください。


---

## v1.0/ja/models/vad/fsmn-vad.md

# FSMN-VAD シリーズ
> **説明**
> - モデル背景：アリババダモアカデミーが開発した産業レベルの音声活性検出（VAD）モデル。FSMN-Monophone アーキテクチャをベースに設計された、16k 向け中国語汎用 VAD モデルで、FunASR フレームワークおよび Paraformer-large の長音声シナリオにネイティブ対応。
> - 機能特性：FSMN構造によりコンテキスト情報を効果的に活用し、推論速度が速く、遅延を制御可能。Monophone による細分化されたモデリングユニットにより特徴の識別能力を高め、認識エラーを低減。オーディオファイル、URL、バイナリストリーム、オーディオ配列、wav.scp リストなど多様な入力に対応。末尾の無音時間、音声／雑音のしきい値などをカスタマイズ可能。Linux-x86_64、macOS、Windows と互換性があり、ASR や句読点モジュールと自由に組み合わせて使用できる。
> - オープンソースリポジトリ：https://github.com/modelscope/FunASR

## モデル一覧
| モデル名 | 説明 | ダウンロード先 |
| ---- | ---- | ---- |
| alifsmnvad-onnx | 汎用標準版。総合的にバランスが良く、デフォルトで推奨 | [modelscope](https://modelscope.cn/models/manyeyes/alifsmnvad-onnx) |


---

## v1.0/ja/models/vad/silero-vad.md

# Silero-VAD シリーズ
> **説明**
> - モデル背景：オープンソースコミュニティ snakers4 が発表したディープラーニングベースの音声活性検出モデル。主流のオープンソース VAD ソリューションであり、16kHz オーディオ入力に適合。
> - 機能特性：プリエンファシス、フレーム分割、窓関数などの前処理を音声に施した後、ニューラルネットワークで音声特徴を学習し、音声区間と非音声区間を正確に判別。雑音環境に応じて検出しきい値を適応的に調整でき、騒がしいシーンで優れた性能を発揮。反復バージョンにより耐雑音性を継続的に向上。
> - オープンソースリポジトリ：https://github.com/snakers4/silero-vad

## モデル一覧
| モデル名 | 説明 | ダウンロード先 |
| ---- | ---- | ---- |
| silero-vad-onnx | ベースバージョン。一般的な汎用シーン向け | [modelscope](https://modelscope.cn/models/manyeyes/silero-vad-onnx) |
| silero-vad-v5-onnx | V5 反復版。雑音環境への適応能力を最適化 | [modelscope](https://modelscope.cn/models/manyeyes/silero-vad-v5-onnx) |
| silero-vad-v6-onnx | V6 最新バージョン。騒がしい環境での検出性能がさらに向上 | [modelscope](https://modelscope.cn/models/manyeyes/silero-vad-v6-onnx) |


---

## v1.0/ja/models/punc/index.md

# 句読点復元モデル

句読点モデルは ASR 結果や任意のテキストを後処理し、句読点のない連続した文字列を読みやすい文に整えます。ManySpeech は ASR パイプラインで標準的に句読点モデルを有効にし、`manyspeech punc` から単独で呼び出すこともできます。

## 利用可能なモデル

| モデル | 特徴 | ドキュメント |
| :--- | :--- | :--- |
| CT-Transformer | 中英対応の汎用句読点復元、INT8 量子化、ManySpeech のデフォルト | [CT-Transformer シリーズ](./ct-transformer-punc) |
| FireRedPunc | FireRedASR2S の独立した BERT ベース句読点モジュール。中国語・英語の復元に対応 | [FireRedPunc シリーズ](./firered-punc) |

例：`manyspeech punc --text "今天天气不错一起去郊游吧"`。ASR モデル本来の出力を確認したい場合は、ASR コマンドの前に `--punc ""` を渡して後処理を無効にします。詳細は[モデル選定ガイド](/cli/models/selection-guide/)へ。


---

## v1.0/ja/models/punc/firered-punc.md

# FireRedPunc シリーズ
> **説明**
> - モデル背景：FireRedPunc は **FireRedASR2S** 統合音声システムに含まれる独立した句読点予測モジュールです。BERT アーキテクチャをベースに開発され、音声認識の後処理シナリオに特化しており、中英バイリンガルの句読点復元をサポートします。
> - 機能特性：このモデルの総合性能は業界 SOTA 水準に達しており、**平均 F1 スコア 78.90%** を記録。多分野の中英文データセットで優れた性能を発揮し、さまざまなオフライン・リアルタイム音声書き起こし業務に適応します。
> - オープンソースリポジトリ：https://github.com/FireRedTeam/FireRedASR2S

## モデル一覧
| モデル名 | 説明 | ダウンロード先 |
| ---- | ---- | ---- |
| FireRedPunc-zh-en-onnx | 中英語汎用句読点予測モデル。総合精度に優れ、SOTAレベルの性能 | [modelscope](https://modelscope.cn/models/manyeyes/FireRedPunc-zh-en-onnx) |


---

## v1.0/ja/models/punc/ct-transformer-punc.md

# CT-Transformer シリーズ
> **説明**
> - モデル背景：アリババダモアカデミーがオープンソース化した句読点モデル。**Controllable Time-delay Transformer（CT-Transformer）** アーキテクチャをベースに、主に音声認識結果の後処理、テキストへの句読点予測と復元を目的として開発されました。
> - 機能特性：モデルは **Embedding、Encoder、Predictor** の3部分で構成されます。Embedding は単語ベクトルと位置ベクトルを融合。Encoder は Transformer、Conformer など複数のネットワーク構造に対応。Predictor はトークンごとに句読点タイプを予測します。従来の Transformer が抱える推論遅延の高さや句読点結果の頻繁な書き換えといった問題に対し、CT-Transformer は精度を維持しつつ**制御可能な推論遅延**を実現し、リアルタイム業務シナリオに適応します。汎用領域の業務データセットでのテスト結果：適合率 53.8%、再現率 60.0%、F1値 56.5%。学習サンプル総数は約3300万件。
> - オープンソースリポジトリ：https://github.com/modelscope/FunASR

**用語解説**
- `int8`：INT8量子化バージョン。モデルサイズを圧縮し推論速度を向上させるが、わずかな精度低下を伴う
- `mge`：MatMul、Gather、Embed のコアレイヤーに特化した量子化最適化。モデルサイズをさらに縮小し、ロードと推論速度を向上させる。精度はやや低下する可能性がある

## モデル一覧
| モデル名 | 語彙数 | 説明 | ダウンロード先 |
| ---- | ---- | ---- | ---- |
| alicttransformerpunc-zh-en-onnx | 272727 | 標準オリジナル版。中英語汎用句読点モデル | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-zh-en-onnx) |
| alicttransformerpunc-zh-en-int8-onnx | 272727 | 標準版のINT8量子化。サイズ削減、推論高速化 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-zh-en-int8-onnx) |
| alicttransformerpunc-zh-en-mge-int8-onnx | 272727 | 標準版 + コアレイヤーMGE最適化 + INT8量子化。ロード・推論速度がさらに向上。精度はやや低下 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-zh-en-mge-int8-onnx) |
| alicttransformerpunc-large-zh-en-onnx | 471067 | 大パラメータオリジナル版。句読点認識精度がより高い | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-large-zh-en-onnx) |
| alicttransformerpunc-large-zh-en-int8-onnx | 471067 | 大パラメータ版のINT8量子化。精度と推論速度の両立 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-large-zh-en-int8-onnx) |
| alicttransformerpunc-large-zh-en-mge-int8-onnx | 471067 | 大パラメータ版 + コアレイヤーMGE最適化 + INT8量子化。総合的な実行効率が最も高い。精度はやや低下 | [modelscope](https://modelscope.cn/models/manyeyes/alicttransformerpunc-large-zh-en-mge-int8-onnx) |


---

## v1.0/ja/models/tts/index.md

# 音声生成（TTS）

> **現在の状態：計画中。** ManySpeech-CLI の安定したサブコマンドとモデル表は、現時点では音声認識（ASR）、音声端点検出（VAD）、句読点復元（PUNC）が中心です。TTS セクションは将来のテキスト音声合成モデル用のプレースホルダーであり、重み・ONNX エクスポート・CLI パラメータが正式公開されるまでダウンロード可能なモデルは掲載しません。

公開までの間は、以下もご覧ください。

- [音声認識モデル一覧](../asr/index.md)：生成音声の評価用リファレンス転写を作るために
- [モデル選定ガイド](/cli/models/selection-guide/)：ManySpeech のモデル・言語・デプロイ階層の考え方
- [ブログ一覧](/blog/)：既存モデルの論文解説と運用上の境界


---

## v1.0/ja/models/tts/kokoro.md

# Kokoro

TODO: Kokoro のコンテンツを追加してください。


---

## v1.0/ja/models/tts/vits.md

# Vits

TODO: Vits のコンテンツを追加してください。


---

## v1.0/ja/models/tts/indextts.md

# Indextts

TODO: Indextts のコンテンツを追加してください。


---

## v1.0/ja/models/audio-sep/index.md

# 音声分離と強調

> **現在の状態：CLI では計画中。** ManySpeech の .NET エコシステムには音声分離・ノイズ除去・強調のコンポーネント構想がありますが、現行の ManySpeech-CLI モデル表とサブコマンドは ASR・VAD・PUNC が中心で、音声分離は安定機能としてまだ公開されていません。本セクションは将来のためのプレースホルダーで、未公開の ONNX モデルは掲載しません。

音声強調・分離は通常 ASR の前処理です。ノイズを抑えるか対象話者を分離してから認識モデルへ渡します。まず [VAD モデル](../vad/index.md)と[モデル選定ガイド](/cli/models/selection-guide/)の AudioSep 計画をご確認ください。公式のモデルとコマンドが公開され次第、本ページを更新します。


---

## v1.0/ja/models/audio-sep/mossformer.md

# Mossformer

TODO: Mossformer のコンテンツを追加してください。


---

## v1.0/ja/models/audio-sep/splitter-voiceprint-sep.md

# Splitter Voiceprint Sep

TODO: Splitter Voiceprint Sep のコンテンツを追加してください。


---

