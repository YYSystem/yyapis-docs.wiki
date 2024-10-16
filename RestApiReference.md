# Rest API Reference

## 目次

- [サービスエンドポイント](#service-endpoint)
- [リソース](#resources)
- [メソッド: Translate](#translate) - テキスト翻訳 API
  - [リクエスト Header](#translate-request-header)
  - [リクエスト Body](#translate-request-body)
  - [レスポンス Body](#translate-response-body)
- [型](#types)
  - [TranslationResponse](#type-translation-response)
  - [Translation](#type-translation)

<a id="service-endpoint"></a>

## サービスエンドポイント

https://api-grpc.yysystem2021.com

<a id="resources"></a>

## リソース

<table>
  <tr>
    <th colspan="2">メソッド</th>
  </tr>
  <tr>
    <td><a href="#translate">translate</a></td>
    <td>POST /v1/translation/translate</td>
  </tr>
</table>

<a id="translate"></a>

## メソッド: Translate

テキスト翻訳 API

POST
https://api-grpc.yysystem2021.com/v1/translation/translate

<a id="translate-request-header"></a>

### リクエスト Header

JSON format

```javascript
{
  “api-key”: string
}
```

| Field   | Required | Description         |
| ------- | -------- | ------------------- |
| api-key | ✔        | API key for YYAPIs. |

<a id="translate-request-body"></a>

### リクエスト Body

JSON format

```javascript
{
  “texts”: [string],
  “to”: [string],
  “from”: string
}
```

| Field   | Type   | Required | Description                                                                                                  |
| ------- | ------ | -------- | ------------------------------------------------------------------------------------------------------------ |
| texts[] | string | ✔        | 文字列形式の入力テキスト。                                                                                   |
| to[]    | string | ✔︎       | 翻訳先の BCP-47 言語コード                                                                                   |
| from    | string |          | 入力テキストの BCP-47 言語コード。指定しない場合自動的に判別し、レスポンス Body で detectedLanguage を返す。 |

<a id="translate-response-body"></a>

### レスポンス Body

リクエストに成功した場合、レスポンス body に [TranslationResponse](#translation-response) を返す。

<a id="types"></a>

## 型

<a id="type-translation-response"></a>

### TranslationResponse

JSON format

```javascript
{
  “detectedLanguage”: string,
  “translations”: [{ object (Translation) }]
}
```

| Field            | Type                                      | Description                                                                         |
| ---------------- | ----------------------------------------- | ----------------------------------------------------------------------------------- |
| detectedLanguage | string                                    | 自動判別された言語コード。 リクエスト Body で `from` が渡されなかった時に存在する。 |
| translations[]   | object ([Translation](#type-translation)) | 翻訳結果の配列。                                                                    |

<a id="type-translation"></a>

### Translation

JSON format

```javascript
{
  “to”: string,
  “text”: string
}
```

| Field | Type   | Description                               |
| ----- | ------ | ----------------------------------------- |
| to    | string | 翻訳された言語の BCP-47 言語コード。      |
| text  | string | `to` の言語で翻訳された翻訳結果のテキスト |
