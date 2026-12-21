# 【環境準備】Node-REDとGrafanaを開こう

実装授業で使うツール、Node-REDとGrafanaを開いていきましょう。

## 1. Node-REDを開こう

1. デスクトップの `acuser` フォルダーを開きます。

   > <img src="https://i.gyazo.com/dc9adce1c138e04aa08e6eba24c297bd.png" alt="Windowsデスクトップの左上にあるacuserフォルダー" width="450" />

2. `IoTTraining` フォルダーを開きます。

   > <img src="https://i.gyazo.com/1b4842beb01f385e150b46dddcd8fd64.png" alt="acuserフォルダー内のIoTTrainingフォルダー" width="450" />

3. `StartNodeRED.ps1` を右クリックします。  
   `PowerShell で実行` を選びます。

   > <img src="https://i.gyazo.com/a2dcd986762a6e11fd7d577fac7d6340.png" alt="StartNodeRED.ps1の右クリックメニューにあるPowerShell で実行" width="450" />

4. PowerShellが開き、Node-REDの起動ログが表示されます。  
   実習中はPowerShellを開いたままにしましょう。

   > <img src="https://i.gyazo.com/7d9c68ac2d43714c27a22afd9a2edc54.png" alt="PowerShellが開き、Node-REDの起動ログが表示された画面" width="450" />

5. 起動ログに `Server now running at` が表示されるまで待ちます。  
   その後ろに表示されたURLをコピーします。

   > <img src="https://i.gyazo.com/fe93a802033af7b6563e596dac7d3d7b.png" alt="PowerShellの起動ログに表示されたNode-REDのURL" width="450" />

6. Chromeを開きます。  
   コピーしたURLをアドレスバーに貼り付けます。  
   `Enter` キーを押します。

   > <img src="https://i.gyazo.com/e93653ff4e59624bcc0513b533260144.png" alt="ChromeのアドレスバーにNode-REDのURLを入力した画面" width="450" />

7. `更新の通知を有効化` が表示されたら、右下の `いいえ、通知を有効にしません` をクリックします。

   > <img src="https://i.gyazo.com/5a787f256833d7ee75a42aa777f578d6.png" alt="Node-REDの初回起動時に表示される更新通知の設定画面" width="450" />

8. サービスの案内が表示された場合は、案内の右上にある `×` ボタンをクリックします。

   > <img src="https://i.gyazo.com/556f4545556a428d67fe7cc74c9e8825.png" alt="Node-REDの初回案内と右上の閉じるボタン" width="450" />

9. Node-REDのエディターが表示されたことを確認します。

   > <img src="https://i.gyazo.com/a4f63466583bed312b921500574a0b06.png" width="450" alt="Node-REDの初期画面" />

## 2. Grafanaを開こう

1. 以下のURLをコピーして、Chromeの別タブに貼り付けてエンターキーを押します。

   [http://localhost:3000/](http://localhost:3000/)

2. 「Welcome to Grafana」が表示されたら、`Email or username` と `Password` の両方に `admin` と入力します。  
   `Log in` をクリックします。

   > <img src="https://i.gyazo.com/a3ead239fe5ad009e7ae1c40e7be03d0.png" width="450" alt="Grafanaのログイン画面" />

3. パスワード変更画面の左下に **Skip** が表示されたら、**Skipをクリック**します。  
   Grafanaのホーム画面が表示されたらOKです。

   > <img src="https://i.gyazo.com/52872ab5f6a17584796473dfcafe7a3b.png" alt="Grafanaのホーム画面" width="450" />

Node-REDとGrafanaを開けたら準備完了です。必要なノードは、使うハンズオンの中で追加します。

---

このページの内容は以上です。  
[◀ 目次ページ](../readme.md)に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
