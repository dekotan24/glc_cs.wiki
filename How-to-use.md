# 使い方
## 初回起動時

![image](https://github.com/dekotan24/glc_cs/assets/27037519/e29f3632-929b-4d97-9650-a3d2f12b44bd)

[OK]ボタンを押し、初回起動ダイアログを消します。

## ゲームの追加
ランチャー画面の[追加]ボタンを押します。

![image](https://github.com/dekotan24/glc_cs/assets/27037519/49f3876c-da3b-4850-9e0e-8f5b4834e461)

アイテム追加ダイアログが表示されるので、[..]ボタンを押してファイルを選択 もしくは、エクスプローラから実行ファイルをD&Dします。

![image](https://github.com/dekotan24/glc_cs/assets/27037519/77cba7ba-edb0-42d5-a8af-3350e60c15ad)

![image](https://github.com/dekotan24/glc_cs/assets/27037519/ca690aa5-fbc9-4391-8475-8d3203a0e270)

実行ファイルを選択（D&D）した場合、実行ファイルと同じファイル名の画像ファイルが同じディレクトリ内に存在すれば、画像パスも自動で補填されます。<br>
必要に応じて、他の欄も変更し、[追加]ボタンを押します。

![image](https://github.com/dekotan24/glc_cs/assets/27037519/126f82f0-d642-4d3a-8d4c-8bb8ebb03aff)

ゲームの追加ができました。

## 登録したゲームの編集
ランチャー画面の[編集]ボタンを押します。

![image](https://github.com/dekotan24/glc_cs/assets/27037519/6df90199-018c-4eee-87f7-abec9b263786)

エディタが起動するので、変更したい項目を変更します。<br>
[適用]ボタンを押すと、内容が反映されます。<br>
なお、[キャンセル]ボタンを押すと、変更を破棄します。

## 設定の変更
ランチャー画面の[設定]ボタンを押します。

### 全般タブ

![image](https://github.com/dekotan24/glc_cs/assets/27037519/eb1421d0-571a-4b12-8dc8-e6853fdcd817)

全般タブには、以下の機能があります。<br>
・背景画像の変更<br>
　→ランチャーの背景画像を変更できます。<br>
・グリッドの無効化<br>
　→ランチャー画面のタブにデフォルトで表示される「グリッド」タブを無効にできます。<br>
　　消費メモリ量が減るため、動作が軽くなる場合があります。

### Discord連携タブ

![image](https://github.com/dekotan24/glc_cs/assets/27037519/25aecdf9-ab86-4006-8159-d675d489c849)

機能有効化チェックを有効にすると、Discord連携機能が有効になります。<br>
この機能は、Discordにプレイ中のゲームを表示する機能です。<br>
外部のjarファイルで動作しているため、動作にはJavaが必要になります。<br>
<br>
Discord Connector(dcon)を入手するには、[Get dcon]ボタンを押します。<br>
<br>
デフォルトレーティング設定では、ゲーム追加時のレーティングのデフォルト値を設定しますが、今のところそれによってなにか動作が変わることはありません。<br>
<br>
Discord RPC Application IDには、Discordの[開発者ページ](https://discord.com/developers)で作成したApplication IDを指定することで、dconで使用するApplication IDを上書きすることができます。<br>
この際、Discord RPCのイメージキーとして、ゲーム登録時に設定したイメージキーを使用します。<br>
なお、イメージキーが空欄だったり、Discord RPC Application IDが空欄の場合は、dconデフォルトのID/キーを使用します。

### 棒読み連携タブ

![image](https://github.com/dekotan24/glc_cs/assets/27037519/8d855031-df15-4000-9975-4a6fadafd172)

棒読みちゃんと機能連携ができます。<br>
SocketとHTTP通信が選べます。<br>
<br>
読み上げのタイミングチェックボックスで、読み上げを行うタイミングを指定できます。

### ディレクトリ関係タブ

![image](https://github.com/dekotan24/glc_cs/assets/27037519/90365e2e-d8a4-4526-b211-8c28d53d28c1)

ランチャーデータの保存方法や保存先を設定できます。<br>
以下の選択ができます。<br>
・INIファイル<br>
・SQL Server<br>
・MySQL<br>
<br>
※SQL Serverを使用する場合、[URL]欄に、アドレス＋インスタンス名を入力してください。<br>
URL【192.168.0.2/INSTANCE】<br>
<br>
いずれの保存方法でも、対象への**フルアクセス権**が必要です。<br>
詳しくは[データベース構成](https://github.com/dekotan24/glc_cs/wiki/Database-configuration)をご覧ください。