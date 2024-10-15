# YYAPIs 開発者コンソールについて

YYAPIs を利用するために、YYAPIs 開発者アカウントの作成と API キーの発行が必要です。

これらの操作は、[<u>YYAPIs 管理者コンソール</u>](http://api-web.yysystem2021.com)で行います。

推奨ブラウザ： Google Chrome

## はじめに

### アカウントの作成

1. [YYAPIs 管理者コンソール](http://api-web.yysystem2021.com)にアクセスします。

2. 右上の**ログインボタン**を選択します。

3. ログイン画面の下方にある、**YYAPIs の開発は初めてですか？** を選択して、アカウント作成画面を表示します。

4. 必要な情報を入力して、**登録**ボタンを選択します。

5. アカウント作成に成功すると、登録したメールアドレスに確認メールが送信され、確認コード入力画面が表示されます。

6. メール内の確認コードを入力して**検証する**ボタンを選択します。

7. 確認コードの検証に成功すると、アカウントを作成が完了します。

### API キーの管理

#### 新しい API キーの発行

左側ドロワーから利用したいサービスについて、 **API キーの管理** を選択して管理画面を表示します。

<img src="./assets/images/CreateAPIKey.DeveloperConsole.jpg" style="width:6.26772in;" />

① **＋**ボタンを選択して、新しい API キーを発行します。

#### API キーの各種操作

<img src="./assets/images/ManageAPIKey.DeveloperConsole.jpg" style="width:6.26772in;" />

① 更新ボタン: API キーの値を変更したい場合に使用します。

② 有効期限: 無料ユーザーの場合、API キーの有効期限が表示されます。

② コピーボタン: API キーをクリップボードにコピーして利用できます。

④ 利用停止スイッチ: API の利用を停止する場合にこのスイッチを有効にします。 停止された API キーはこのスイッチを無効にすることで、再度有効にすることができます。

API キーは大切な情報であるため、取り扱いに注意してください。

## 次のステップ

呼び出しサービスごとのドキュメント:

- [音声認識サービス](RecognizeStream)
- [翻訳サービス](Translate)
- [音響分類サービス()](ClassifyStream)

各種開発言語ごとの YYAPIs を利用するための サンプルコード集:

- [Android](https://github.com/YYSystem/yyapis-android)
- [C++](https://github.com/YYSystem/yyapis-cpp)
- [C#](https://github.com/YYSystem/yyapis-csharp)
- [iOS](https://github.com/YYSystem/yyapis-ios)
- [Node.js](https://github.com/YYSystem/yyapis-node)
- [Python](https://github.com/YYSystem/yyapis-python)
