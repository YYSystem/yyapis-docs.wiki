# 音声認識サービス(RecognizeStream)について

gRPC 双方向ストリーミング通信のリアルタイム音声認識サービスを提供します。

音声認識の開始方法については、各言語のサンプルコードを参照してください。

## 1. 言語コード一覧

`StreamingConfig.language_code`で使用する

| 値  | 項目                              | 説明                   |
| --- | --------------------------------- | ---------------------- |
| 0   | 指定なし                          | 日本語（日本）になる。 |
| 1   | 🇺🇸 英語（米国）                   |                        |
| 2   | 🇨🇳 中国語（簡体字、中国本土）     | \*1                    |
| 3   | 🇧🇷 ポルトガル語（ブラジル）       |                        |
| 4   | 🇯🇵 日本語（日本）                 |                        |
| 5   | 🇻🇳 ベトナム語（ベトナム）         |                        |
| 6   | 🇪🇸 スペイン語（スペイン）         |                        |
| 7   | 🇵🇭 フィリピン語（フィリピン）     | \*1                    |
| 8   | 🇮🇳 ベンガル語（インド）           |                        |
| 9   | 🇮🇩 インドネシア語（インドネシア） |                        |
| 10  | 🇬🇧 英語（英国）                   |                        |
| 11  | 🇹🇼 中国語（繁体字、台湾）         | \*1                    |
| 12  | 🇰🇷 韓国語（韓国）                 |                        |
| 13  | 🇩🇪 ドイツ語（ドイツ）             |                        |
| 14  | 🇫🇷 フランス語（フランス）         |                        |
| 15  | 🇮🇹 イタリア語（イタリア）         |                        |
| 16  | 🇺🇦 ウクライナ語（ウクライナ）     |                        |
| 17  | 🇲🇾 マレー語（マレーシア）         | \*1                    |
| 18  | 🇱🇦 ラオ語（ラオス）               | \*1                    |
| 19  | 🇹🇷 トルコ語（トルコ）             |                        |
| 20  | 🇳🇵 ネパール語（ネパール）         | \*1                    |
| 21  | 🇵🇹 ポルトガル語（ポルトガル）     |                        |
| 22  | 🇹🇭 タイ語（タイ）                 |                        |
| 23  | 🇲🇲 ビルマ語（ミャンマー）         | \*1                    |
| 24  | 🇮🇳 英語（インド）                 |                        |
| 25  | 🇺🇿 ウズベク語（ウズベキスタン）   | \*1                    |
| 26  | 🇱🇰 シンハラ語（スリランカ）       | \*1                    |
| 27  | 🇰🇭 クメール語（カンボジア）       | \*1                    |
| 28  | 🇭🇰 広東語（香港）                 | \*1                    |
| 29  | 🇫🇮 フィンランド語（フィンランド） |                        |
| 30  | 🇨🇿 チェコ語（チェコ）             |                      |
| 31  | 🇩🇰 デンマーク語（デンマーク）     |                        |
| 32  | 🇷🇺 ロシア語（ロシア）             |                        |
| 33  | 🇦🇪 アラビア語（アラブ首長国連邦） |                        |

\*1 model: 1 (latest_long) では 使えない。

## 2. 翻訳対応言語一覧

`StreamingConfig.translate_to`で使用する

| 値    | 言語                                         |
| ----- | -------------------------------------------- |
| bn    | ベンガル語 Bengali                           |
| zh    | 簡体中国語 ChineseSimplified                 |
| zh-TW | 中国語繁体字 ChineseTraditional              |
| en    | 英語 English                                 |
| fil   | フィリピン語 Filipino                        |
| fr    | フランス語 French                            |
| de    | ドイツ語 German                              |
| it    | イタリア語 Italian                           |
| id    | インドネシア語 Indonesian                    |
| ja    | 日本語 Japanese                              |
| ko    | 韓国語 Korean                                |
| lo    | ラオス語 Lao                                 |
| ms    | マレー語 Malay                               |
| ne    | ネパール語 Nepali                            |
| pt    | ポルトガル語 (ブラジル) PortugueseBrazil     |
| pt-PT | ポルトガル語 (ポルトガル) PortuguesePortugal |
| es    | スペイン語 Spanish                           |
| th    | タイ語 Thai                                  |
| tr    | トルコ語 Turkish                             |
| uk    | ウクライナ語 Ukrainian                       |
| vi    | ベトナム語 Vietnamese                        |
| my    | ミャンマー語 Myanmar                         |
| uz    | ウズベク語 Uzbek                             |
| si    | シンハラ語 Sinhala                           |
| km    | クメール語 Khmer                             |
| yue   | 広東語 Cantonese                             |
| fi    | フィンランド語 Finnish                       |
| cs    | チェコ語 Czech                                    |
| da    | デンマーク語 Danish                               |
| ru    | ロシア語 Russian                                  |
| ar    | アラビア語 Arabic                                 |

## 3. 音声認識結果の例


```javascript
StreamResponse {
  request_id: "2c9eae64-a3a9-4329-8f85-93689585863a",
  result: StreamResult {
		result_id: "3a400b9e-d84e-42c9-9a07-1b3d87cf92ad"
    transcript: "音声認識のテストをしています。",
    is_final: true
  }
}
```

## 4. 音声認識のフローチャート

![alt text](assets/images/FlowChart.RecognizeStream.png)

## 5. セッション辞書のリクエスト

### 5.1. Dictionary の形式

**辞書タイプ reading（読み辞書）の場合:**

`WordInfo` の `reading` を参照して、 `reading` の文字列が一致するときに辞書を適用する

```javascript
{
  word: "bananas", // 辞書適用後の単語を指定
  reading: "ばなな", // 辞書を適用する読みをひらがなで指定
  disabled: false, // デフォルト値 false
  type: "reading" // DictionaryContext の type よりも優先される
}
```

**辞書タイプ string_replacement（文字列置換辞書）の場合:**

`transcript` の中で `pattern` の文字列と一致するときに辞書を適用する

```javascript
{
  word: "ブドウ",  // 辞書適用後の単語を指定
  reading: "ぶどう", // 辞書の読みをひらがなで指定
  pattern: "葡萄", // 辞書が適用される文字列を指定
  disabled: false, // デフォルト値 false
  type: "string_replacement" // DictionaryContext の type よりも優先される
}
```

**辞書タイプ regex_replacement（正規表現置換辞書）の場合:**

`transcript` の中で `pattern` の正規表現と一致するときに辞書を適用する

```javascript
{
  word: "パイナップル", // 辞書適用後の単語を指定
  reading: "ぱいなっぷる", // 辞書の読みをひらがなで指定
  pattern: "(ファ|サ)インアップル", // 辞書が適用される正規表現パターンを指定
  disabled: false, // デフォルト値 false
  type: "regex_replacement" // DictionaryContext の type よりも優先される
}
```

**辞書タイプ regex_search_replacement（正規表現検索置換辞書）の場合:**

`transcript` の中で、`pattern` の正規表現とマッチした文字列のうち、 `search_word` に一致する箇所に辞書を適用する

```javascript
{
  word: "林檎",  // 辞書適用後の単語を指定
  reading: "りんご", // 辞書の読みをひらがなで指定
  pattern: "(?<=漢字の)リンゴ", // 辞書が適用される正規表現パターンを指定
  search_word: "リンゴ", // patern の正規表現にマッチした文字列から、ここで指定した文字列を検索して置換
  disabled: false, // デフォルト値 false
  type: "regex_replacement" // DictionaryContext の type よりも優先される
}
```

**辞書タイプ oneline の場合:**

指定のフォーマットを満たす `reading` を記述することで、さまざまなタイプの辞書を適用する

読み辞書を使う場合:

```javascript
{
  "word": "bananas", // 辞書適用後の単語を指定
  "reading": "ばなな", // 辞書が適用される読みを指定
  "disabled": false, // デフォルト値 false
  "type": "oneline" // DictionaryContext の type よりも優先される
}
```

文字列置換辞書を使う場合:

```javascript
{
  "word": "ブドウ", // 辞書適用後の単語を指定
  "reading": "[葡萄]", // 辞書が適用されるパターンを指定。[] で囲む
  "disabled": false, // 指定しない場合、デフォルトで false になる
  "type": "oneline" // DictionaryContext の type よりも優先される
}
```

正規表現置換辞書を使う場合:

```javascript
{
  "word": "[パイナップル]", // 辞書適用後の単語を指定。[]で囲む
  "reading": "(ファ|サ)インアップル", // 辞書が適用されるパターンを指定。[] で囲む
  "disabled": false, // デフォルト値 false
  "type": "oneline" // DictionaryContext の type よりも優先される
}
```

正規表現検索置換辞書を使う場合:

```javascript
{
  "word": "{林檎}", // 辞書適用後の単語を指定。{}で囲む
  "reading": "[(?<=漢字の)リンゴ]>[りんご]", // 辞書が適用されるパターンと検索語を指定。[pattern]>[search_word] の形式で指定。
  "disabled": false, // デフォルト値 false
  "type": "oneline" // DictionaryContext の type よりも優先される
}
```

## 5.2. リクエストの例

**辞書の初期化:**

dictionary_contexts を含めた StreamingConfig をリクエストする

```javascript
StreamRequest {
  StreamingConfig {
  // ...,
  dictionary_contexts: [
    DictionaryContext {
      dictionaries: [
        Dictionary {
          word: "bananas",
          reading: "ばなな"
        },
        // ...
      ],
      type: "reading"
    },
  DictionaryContext {
    dictionaries: [
      Dictionary {
       word: "ブドウ",
       reading: "ぶどう",
       pattern: "葡萄"
      },
      ...
    ],
    type: "string_replacement"
  },
}
```

**辞書の更新:**

セッション内でも dictionary_context のみを含めた StreamingConfig をリクエストすることによって、辞書を更新する

```javascript
StreamRequest {
  StreamingConfig {
    dictionary_contexts: [
      DictionaryContext {
        dictionaries: [
          Dictionary {
            word: "bananas",
            reading: "ばなな",
            disabled: true
          },
          ...
        ],
        type: "reading"
      },
    ]
  }
}
```

## 6. テキスト修正

音声認識結果のテキストを自動修正する機能を利用することができます。

### 6.1. 前提

- RecognizeStream は双方向ストリームです。クライアントは `StreamRequest` を送信し、サーバーは `StreamResponse` を返します。
- 最初のメッセージで `streaming_config` を送り、続くメッセージで `audiobytes`（音声データ）を送る運用が一般的です。
- テキスト修正の結果は、音声認識結果（`event_type: SPEECH_RECOGNIZED`）の後に、別の `StreamResponse` として届きます。

### 6.2. 概要

音声認識結果を校正し、`event_type: TEXT_REVISED` で修正後のテキストを返します。

### 6.3. リクエスト方法

`StreamingConfig` に次を指定します。

| フィールド | 型 | 説明 |
|------------|-----|------|
| `revise_texts` | `bool` | `true` にするとテキスト修正を有効にする |

### 6.4. リクエスト例

```json
{
  "streaming_config": {
    "encoding": "LINEAR16",
    "sample_rate_hertz": 16000,
    "language_code": 4,
    "revise_texts": true
  }
}
```

### 6.5. レスポンス例

音声認識が完了すると、まず `SPEECH_RECOGNIZED` が返ります。

```json
{
  "request_id": "call-id-xxx",
  "result_id": "result-id-zzz",
  "event_type": "SPEECH_RECOGNIZED",
  "result": {
    "is_final": true,
    "transcript": "コンチャいい天気っすね。"
  }
}
```

続けて修正結果が `TEXT_REVISED` で返ります。`result_id` は上記の認識結果と同じです。

```json
{
  "request_id": "call-id-xxx",
  "result_id": "result-id-zzz",
  "event_type": "TEXT_REVISED",
  "result": {
    "transcript": "こんにちは。いい天気ですね。"
  }
}
```

`result.transcript` が修正後のテキストです。元の認識結果と対応づける場合は `result_id` を使ってください。


### 6.6. 関連する proto 定義

- `StreamRequest` … `audiobytes`, `streaming_config`
- `StreamingConfig` … `revise_texts`
- `StreamResponse` … `event_type`, `result`, `result_id`
- `StreamResult` … `transcript`
- `YYSpeechEventType` … `SPEECH_RECOGNIZED`, `TEXT_REVISED`

詳細は `yysystem.proto` を参照してください。

## 7. その他参考

- [クイックスタート](QuickStart)
- [API リファレンス](ApiReference)
