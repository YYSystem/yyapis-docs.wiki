# Protocol Documentation
<a name="top"></a>

## Table of Contents

- [yysystem.audioclassification.proto](#yysystem-audioclassification-proto)
    - [ClassifyStreamRequest](#yysystem-audioclassification-ClassifyStreamRequest)
    - [ClassifyStreamResponse](#yysystem-audioclassification-ClassifyStreamResponse)
    - [Config](#yysystem-audioclassification-Config)
    - [Result](#yysystem-audioclassification-Result)
    - [StreamingConfig](#yysystem-audioclassification-StreamingConfig)
  
    - [YYAudioClassification](#yysystem-audioclassification-YYAudioClassification)
  
- [yysystem.proto](#yysystem-proto)
    - [Dictionary](#yysystem-Dictionary)
    - [DictionaryContext](#yysystem-DictionaryContext)
    - [Phrase](#yysystem-Phrase)
    - [PhraseContext](#yysystem-PhraseContext)
    - [RubyInfo](#yysystem-RubyInfo)
    - [ShortenTextsDetails](#yysystem-ShortenTextsDetails)
    - [Status](#yysystem-Status)
    - [StreamRequest](#yysystem-StreamRequest)
    - [StreamResponse](#yysystem-StreamResponse)
    - [StreamResult](#yysystem-StreamResult)
    - [StreamingConfig](#yysystem-StreamingConfig)
    - [TranslationResult](#yysystem-TranslationResult)
    - [WordInfo](#yysystem-WordInfo)
  
    - [YYSpeechEventType](#yysystem-YYSpeechEventType)
  
    - [YYSpeech](#yysystem-YYSpeech)
  
- [Scalar Value Types](#scalar-value-types)



<a name="yysystem-audioclassification-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## yysystem.audioclassification.proto



<a name="yysystem-audioclassification-ClassifyStreamRequest"></a>

### ClassifyStreamRequest
音響分類サーバへのリクエスト


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| streaming_config | [StreamingConfig](#yysystem-audioclassification-StreamingConfig) |  | リクエストの設定 |
| audiobytes | [bytes](#bytes) |  | 音声バッファデータ 音声の長さの推奨値: 100[ms] |






<a name="yysystem-audioclassification-ClassifyStreamResponse"></a>

### ClassifyStreamResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| custom_results | [Result](#yysystem-audioclassification-Result) | repeated | カスタム音響分類モデルの結果 |
| default_results | [Result](#yysystem-audioclassification-Result) | repeated | デフォルト音響分類モデルの結果 |
| duration | [int32](#int32) |  | 判定の間隔（秒） 未実装 |
| session_id | [string](#string) |  | セッションID |






<a name="yysystem-audioclassification-Config"></a>

### Config
音響分類モデルの結果の設定


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| top_n | [int32](#int32) |  | 取得結果の件数を指定 |






<a name="yysystem-audioclassification-Result"></a>

### Result
分類結果


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| class_name | [string](#string) |  | クラス名 |
| confidence | [float](#float) |  | そのクラスと判定した確率 |
| class_id | [int32](#int32) |  | クラスに割り当てられているID |






<a name="yysystem-audioclassification-StreamingConfig"></a>

### StreamingConfig
カスタム音響モデルのレスポンス


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| custom_config | [Config](#yysystem-audioclassification-Config) |  | カスタム音響分類モデルの結果の設定 |
| default_config | [Config](#yysystem-audioclassification-Config) |  | デフォルト音響分類モデルの結果の設定 |
| use_default_results | [bool](#bool) |  | カスタム音響分類モデルに加えて、デフォルト音響分類モデルの結果も利用するかどうか デフォルト値: false true: 利用する false: 利用しない |
| user_id | [string](#string) |  | ユーザID 未実装 |
| endpoint_id | [string](#string) |  | エンドポイントID |





 

 

 


<a name="yysystem-audioclassification-YYAudioClassification"></a>

### YYAudioClassification
音響分類サービス

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| ClassifyStream | [ClassifyStreamRequest](#yysystem-audioclassification-ClassifyStreamRequest) stream | [ClassifyStreamResponse](#yysystem-audioclassification-ClassifyStreamResponse) stream | 双方向ストリーミング音響分類 |

 



<a name="yysystem-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## yysystem.proto



<a name="yysystem-Dictionary"></a>

### Dictionary
辞書


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| word | [string](#string) |  | 単語 |
| reading | [string](#string) |  | 読み oneline: 読み reading 辞書が適用される読みを指定します。 読み辞書を使う場合は ひらがな を使います。文字列置換辞書を使う場合は [] で囲います。 正規表現検索置換辞書を使う場合は [pattern]&gt;[search_word] の形式で指定します。 例. ばなな [葡萄] [(?&lt;=漢字の)リンゴ]&gt;[リンゴ] |
| disabled | [bool](#bool) |  | 無効化 true: この辞書を無効化して辞書を適用しない false: 無効化しない。デフォルト値 |
| type | [string](#string) |  | 辞書タイプ DictionaryContextのタイプよりも優先される |
| pattern | [string](#string) |  | パターン string_search_replacement: 辞書が適用される文字列を指定 regex_replacement, regex_search_replacement: 辞書が適用される正規表現パターンを指定 |
| search_word | [string](#string) |  | regex_search_replacement: paternの正規表現にマッチした文字列から、ここで指定した文字列を検索して置換 |






<a name="yysystem-DictionaryContext"></a>

### DictionaryContext
セッション辞書


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| dictionaries | [Dictionary](#yysystem-Dictionary) | repeated | 辞書 Dictionary配列 |
| type | [string](#string) |  | 辞書タイプ readings, string_replacement, regex_replacement, regex_search_replacement のいずれか1つ |






<a name="yysystem-Phrase"></a>

### Phrase
フレーズ


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| value | [string](#string) |  | フレーズの値 例: &#34;医道&#34; |
| boost | [float](#float) |  | [not implemented] ブースト値 |






<a name="yysystem-PhraseContext"></a>

### PhraseContext
フレーズコンテキスト


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| phrases | [Phrase](#yysystem-Phrase) | repeated | フレーズリスト 優先的に表示したい語句（フレーズ）のリスト |
| boost | [float](#float) |  | [not implemented] ブースト値 |






<a name="yysystem-RubyInfo"></a>

### RubyInfo
[not implemented] ルビ情報


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| start_index | [int32](#int32) |  | 開始地点 transcriptの1文字目を0として何文字目から始まるかを示す値 |
| end_index | [int32](#int32) |  | 終了地点 transcriptの1文字目を0として何文字目で終わるかを示す値 |
| rb | [string](#string) |  | transcriptに含まれているルビを振る単語 |
| rt | [string](#string) |  | rbの読み |
| pronunciation | [string](#string) |  | rbの発音 |
| other_readings | [string](#string) | repeated | 読みが複数ある場合に格納される読みの配列 |






<a name="yysystem-ShortenTextsDetails"></a>

### ShortenTextsDetails
[deprecated] 短縮テキスト詳細


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| silence_byte_size | [int32](#int32) |  | サーバーが追加した無音時間のバイトサイズ |






<a name="yysystem-Status"></a>

### Status
ステータス


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| code | [int32](#int32) |  | コード |
| message | [string](#string) |  | メッセージ |
| details | [string](#string) |  | 詳細 |






<a name="yysystem-StreamRequest"></a>

### StreamRequest
RecognizeStreamのリクエストデータ

音声バッファデータ
gRPC通信接続時のmetadata、
またはリクエストmessageのstreaming_configで
送信する音声データとencoding, sample_rate_hertz, audio_channel_countを合わせること。


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| audiobytes | [bytes](#bytes) |  | バッファサイズの推奨値 3200 〜 8192 bytes (encoding=LINEAR16, sample_rate_hertz =16000, audio_channel_count = 1の場合) リクエストの時間間隔を指定する必要がある場合は、100msを推奨します。 （参考）ミリ秒[ms]とバッファサイズ[bytes]の関係式（LINEAR16の場合） &lt;BUFFER_SIZE&gt; [bytes] = 16 [bit (per frame)] / 8 [bit / bytes] * 16000 [Hz] / 1000 [ms / s] * &lt;MILLI_SECONDS&gt; [ms] * 1 [number of audio channels] |
| streaming_config | [StreamingConfig](#yysystem-StreamingConfig) |  | ストリーミング設定値 |






<a name="yysystem-StreamResponse"></a>

### StreamResponse
RecognizeStreamのレスポンスデータ


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| error | [Status](#yysystem-Status) |  | エラー情報 |
| result | [StreamResult](#yysystem-StreamResult) |  | 音声認識結果 |
| streaming_config | [StreamingConfig](#yysystem-StreamingConfig) |  | [deprecated] ストリーミング設定値 |
| request_id | [string](#string) |  | リクエストID gRPC接続時に生成されるユニークなID |
| event_type | [YYSpeechEventType](#yysystem-YYSpeechEventType) |  | イベントタイプ |
| result_id | [string](#string) |  | 音声認識結果のID 最終結果ごとに更新されるユニークなID |






<a name="yysystem-StreamResult"></a>

### StreamResult
音声認識結果


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| is_final | [bool](#bool) |  | 最終結果の判定 true: 最終結果 false: 途中結果 |
| transcript | [string](#string) |  | 文字起こし結果 |
| words | [WordInfo](#yysystem-WordInfo) | repeated | 単語情報 |
| translations | [TranslationResult](#yysystem-TranslationResult) | repeated | 翻訳結果 |
| rubies | [RubyInfo](#yysystem-RubyInfo) | repeated | [not implemented] ルビの情報 |
| result_id | [string](#string) |  | [deprecated] 結果のID 途中結果と最終結果を紐づけるID |
| speaker_id | [string](#string) |  | 話者ID model = 11 の時のみ有効 例: Unknown, Guest-1, Guest-2, ... |
| detected_language_code | [int32](#int32) |  | 自動言語検出で識別された言語コード |
| shorten_texts_details | [ShortenTextsDetails](#yysystem-ShortenTextsDetails) |  | [deprecated] 短文切り出しの詳細 YYSpeechEventTypeがTEXT_SHORTENEDの場合のみ使用 |






<a name="yysystem-StreamingConfig"></a>

### StreamingConfig
RecognizeStreamの設定値


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| encoding | [string](#string) | optional | 音声データのエンコード デフォルト値: LINEAR16 LINEAR16: 16ビットリニアPCM |
| sample_rate_hertz | [int32](#int32) | optional | 音声データのサンプリングレート デフォルト直: 16000 |
| language_code | [int32](#int32) | optional | 言語コード デフォルト値: 4 language_codeの項を参照 |
| enable_word | [bool](#bool) | optional | 最終結果のレスポンスデータに単語情報を含める設定 デフォルト値: false true：最終結果に単語情報を含める false：最終結果に単語情報を含めない |
| model | [int32](#int32) | optional | 音声認識モデル 10: 最新モデル 11: 会話モデル 1: 旧モデル |
| enable_interim_results | [bool](#bool) | optional | 音声認識の途中結果を返す設定 デフォルト値: false true：途中結果を返す false：途中結果を返さない |
| translate_to | [string](#string) | repeated | [not implemented] 翻訳言語 デフォルト値: [] 空配列 |
| enable_ruby | [bool](#bool) | optional | [not implemented] レスポンスデータにルビ情報を含める設定 デフォルト値: false true：最終結果にルビ情報を含める false：最終結果にルビ情報を含めない |
| audio_channel_count | [int32](#int32) | optional | 音声データのチャンネル数 デフォルト値: 1 |
| segmentation_silence_timeout_ms | [int32](#int32) | optional | 最終けかを返す前の無音区間[ms] デフォルト値: 500 設定範囲: 100 - 2500 model = 10, 11 の時のみ有効 |
| dictionary_contexts | [DictionaryContext](#yysystem-DictionaryContext) | repeated | セッション辞書リスト デフォルト値: [] 空配列 |
| phrase_contexts | [PhraseContext](#yysystem-PhraseContext) | repeated | 優先語句リスト [] 空配列 |
| auto_detect_language_codes | [int32](#int32) | repeated | 自動言語検出 デフォルト値: なし model = 10, 11 の時のみ有効 例: 英語と日本語が話される可能性があるとき [1, 4] |
| enable_translation | [bool](#bool) | optional | [not implemented] 翻訳のレスポンスを有効にする デフォルト値: true true：最終結果に翻訳結果を含める false：最終結果に翻訳結果を含めない translate_toが設定されている場合のみ機能する 翻訳結果のレスポンスは |
| shorten_texts | [bool](#bool) | optional | [deprecated] 短文切り出し model = 10, 11 の時のみ有効 language_code = 4 の時のみ有効 デフォルト: false true：短文切り出しする false: 短文切り出ししない |
| revise_texts | [bool](#bool) | optional | テキスト修正のレスポンスを有効にする デフォルト値: false true：テキスト修正を有効にする false：テキスト修正を無効にする |
| enable_auto_detect_language | [bool](#bool) | optional | 自動言語識別を有効にする auto_detect_language_codesが設定されている場合のみ機能する デフォルト値: true true：自動言語識別を有効にする false：自動言語識別を無効にする model = 10, 11 の時のみ有効 |






<a name="yysystem-TranslationResult"></a>

### TranslationResult
翻訳結果


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| to | [string](#string) |  | 翻訳先言語 |
| text | [string](#string) |  | 翻訳結果 |






<a name="yysystem-WordInfo"></a>

### WordInfo
単語情報


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| start_time | [double](#double) |  | 開始時間[ms] |
| end_time | [double](#double) |  | 終了時間[ms] |
| word | [string](#string) |  | 単語 |
| reading | [string](#string) |  | 読み |
| part_of_speech | [string](#string) |  | 品詞 |
| pronunciation | [string](#string) |  | 発音 |





 


<a name="yysystem-YYSpeechEventType"></a>

### YYSpeechEventType
イベントタイプ

| Name | Number | Description |
| ---- | ------ | ----------- |
| UNKNOWN | 0 | プロトファイルのバージョンの不一致がある場合に返されることがある |
| ERROR | 1 | セッション継続可能なエラーレスポンス |
| SPEECH_RECOGNIZED | 2 | 音声認識結果のレスポンス |
| TEXT_SHORTENED | 3 | [deprecated] 短文切り出し結果 |
| TEXT_REVISED | 4 | テキスト修正結果 |
| TEXT_TRANSLATED | 5 | 翻訳結果 |


 

 


<a name="yysystem-YYSpeech"></a>

### YYSpeech
音声認識サービス

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| RecognizeStream | [StreamRequest](#yysystem-StreamRequest) stream | [StreamResponse](#yysystem-StreamResponse) stream | 双方向ストリーミング音声認識 |

 



## Scalar Value Types

| .proto Type | Notes | C++ | Java | Python | Go | C# | PHP | Ruby |
| ----------- | ----- | --- | ---- | ------ | -- | -- | --- | ---- |
| <a name="double" /> double |  | double | double | float | float64 | double | float | Float |
| <a name="float" /> float |  | float | float | float | float32 | float | float | Float |
| <a name="int32" /> int32 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="int64" /> int64 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="uint32" /> uint32 | Uses variable-length encoding. | uint32 | int | int/long | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="uint64" /> uint64 | Uses variable-length encoding. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum or Fixnum (as required) |
| <a name="sint32" /> sint32 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sint64" /> sint64 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="fixed32" /> fixed32 | Always four bytes. More efficient than uint32 if values are often greater than 2^28. | uint32 | int | int | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="fixed64" /> fixed64 | Always eight bytes. More efficient than uint64 if values are often greater than 2^56. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum |
| <a name="sfixed32" /> sfixed32 | Always four bytes. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sfixed64" /> sfixed64 | Always eight bytes. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="bool" /> bool |  | bool | boolean | boolean | bool | bool | boolean | TrueClass/FalseClass |
| <a name="string" /> string | A string must always contain UTF-8 encoded or 7-bit ASCII text. | string | String | str/unicode | string | string | string | String (UTF-8) |
| <a name="bytes" /> bytes | May contain any arbitrary sequence of bytes. | string | ByteString | str | []byte | ByteString | string | String (ASCII-8BIT) |

