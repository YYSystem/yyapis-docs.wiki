# 音響分類サービスについて

gRPC 双方向ストリーミング通信のリアルタイムの音響分類サービスを提供します。

音響分類モデルはユースケースに合わせてトレーニングが可能です。

## サンプルデータを利用してモデルをトレーニング、デプロイをする

まず [<u>開発者コンソール</u>](http※s://api-web.yysystem2021.com) から、`サンプルデータ` と `yysystem.audioclassification.proto`のダウンロードと `APIキー` を取得してください。
 
### サンプルデータのダウンロード
サンプルデータは、サイドバーの `ダウンロード` からダウンロードしてください。  
※サンプルデータは下記のようなクラスになっています。

|クラス名| クラスID|
|:----|:----|
|silent| 0|
|typing| 1|
|knock| 2|
|cleaner| 3|
|clapping| 4|
|air_conditioner|5|

### yysystem.audioclassification.protoのダウンロード
yysystem.audioclassification.protoはサイドバーの `ダウンロード` からダウンロードしてください

![download proto file](assets/images/DownloadProto.ClassifyStream.gif)


### APIキーの取得
APIキーはサイドバーの `音響分類サービス (gRPC)` の `APIキーの管理` から取得してください。  
まだAPIキーを発行していない場合は右上の + ボタンから発行してください

![get api key](assets/images/GetApiKey.ClassifyStream.gif)


### サンプルデータのアップロード

サイドバーの `音響分類サービス (gRPC)` の `データセット` を開き、右上の + ボタンからサンプルデータをアップロードしてください。

![upload sample data](assets/images/Upload.ClassifyStream.gif)


### トレーニング

サイドバーの `音響分類サービス (gRPC)` の `トレーニング` を開き、右上の + ボタンからアップしたデータセットを選択するとトレーニングが開始します。
状態にチェックアイコンがつけばトレーニングが完了です。
![training](assets/images/Train.ClassifyStream.gif)


### デプロイ

サイドバーの `音響分類サービス (gRPC)` の `トレーニング` を開き、右上の + ボタンを押します。
トレーニングが完了したモデルの一覧が表示されるので、一覧からデプロイをするモデルを選択し `デプロイ` ボタンでデプロイできます。
![deploy](assets/images/Deploy.ClassifyStream.gif)


デプロイIDはエンドポイント一覧に表示されているUUIDで、クリックするとコピーできます。


## 参考

- [クイックスタート](QuickStart)
- [API リファレンス](ApiReference)
