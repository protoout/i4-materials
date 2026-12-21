
# 【応用】設備の変化をTeamsに通知しよう

## 1. このハンズオンでつくるもの

> [!CAUTION]
> Microsoft 365のアカウントやTeamsの権限、  
> 所属組織の設定によっては、Teamsへの通知を利用できない場合があります。  
> 演習を始める前に、Webhookを利用できるか確認してください。

[Grafanaで温度の履歴をグラフで表示しよう](../lesson2/02_03-grafana.md)で表示した疑似温度をGrafanaで監視し、  
最新の温度が28℃を超えたらTeamsのテスト用チャネルに通知します。  
後半では、[OPC UAで設備の信号を取得しよう](../lesson3/02_03-opcua-signals.md)で最初に読み取ったコンベア左側の搬送物検知（PLCアドレス `X0B`）を使います。  
信号がオフからオンに変わったときに、Node-REDからTeamsに通知します。

模擬信号を使って、Teamsに通知が届いた例です。

> <a href="https://gyazo.com/04fda6a091ca72ae09e22ef728a5b20e"><img src="https://i.gyazo.com/04fda6a091ca72ae09e22ef728a5b20e.png" alt="Teamsに届いた設備通知カード。模擬信号の値と時刻が表示されている" width="550px"/></a>

## 2. ハンズオン　「設備の変化をTeamsに知らせる仕組みをつくろう」

### 2-1. 完成したフロー

1. Teams通知の完成フローを保存し、Node-REDの `読み込み` で開きます。

   [このフローを読み込む](../flows/0704.flow.json)

2. `0704 Teams通知` タブを開き、OPC UAの接続先を設定します。

Teamsへ送信するときはWebhook URLを入力し、  
`TeamsへPOST` を有効にします。

> <img src="https://i.gyazo.com/256cd9a3ee999aa6d9beb063e521389a.png" alt="購読値を整形から分岐したTeams通知の配線" width="450px"/>

### 2-2. 事前準備：TeamsでWebhook URLを作成する

Teamsのテスト用チャネルに通知を届けるため、各自で `ワークフロー` を作成します。  
作成したワークフローのWebhook URLを、次のGrafana  
とNode-REDの設定で使います。

1. Teamsでテスト用チャネルの横にある `…` を開き、`ワークフロー` を選びます。

2. 検索欄に `webhook` と入力します。

   > <img src="https://i.gyazo.com/daaafaa1f9478b30f3e25ce926fba841.png" alt="Teamsのワークフローでwebhookを検索した画面" width="450px"/>

3. `Webhook アラートをチャネルに送信する` を選びます。  
   検索結果に見つからない場合は、一覧をスクロールするか `テンプレートを探す` から探します。  
   この演習では、講師が許可したテスト環境で、作成画面に  
   `すべてのユーザーからの Webhook アラートを…に送信します`  
   と表示されるテンプレートを使用します。

4. 通知する会話の種類に `チャネル` を選びます。

5. `チーム` と `チャネル` に、通知を届けたいテスト先を指定します。  

6. `保存` を押します。

   > <img src="https://i.gyazo.com/b17d30d98d17a523e446d681a1bfc43a.png" alt="テスト用チャネルを選択して保存する画面" width="450px"/>

7. 保存後に開く `ワークフローの詳細` で `Webhook リンクをコピー` を押します。

   > <img src="https://i.gyazo.com/b3b8e76c665c9de29a1925840faaa3c6.png" alt="ワークフローの詳細にあるWebhook リンクをコピーの場所" width="450px"/>

> [!IMPORTANT]
> このテンプレートではURLを知っている人が通知を送れます。  
> コピーしたURLは自分のGrafanaやNode-REDの設定欄にだけ入力し、  
> 画面共有・チャット・配布用JSONへの貼り付けを避けてください。

> 参考：[TeamsでWebhookを作成する手順](https://support.microsoft.com/ja-jp/workflows/send-messages-in-teams-using-incoming-webhooks)

**GrafanaからTeamsに通知する**

### 2-3. Teamsの通知先を登録する

1. `localhost:3000` を開き、左メニューで `Alerting` を選びます。  
   画面上段中央の `Contact points` にある  
   `Manage contact points` を押します。

   > <img src="https://i.gyazo.com/99e1d7235ab05ba1546f11fa1871b844.png" alt="GrafanaのAlerting画面の上段中央にあるManage contact pointsリンク" width="450px"/>

2. `Contact points` 画面で `New contact point` を押します。

3. `Name` に `受講者01_Teams通知` など、自分の受講者番号が分かる名前を入れます。

4. `Integration` で `Microsoft Teams` を選び、  
   `URL` にコピーしたWebhook URLを貼り付けます。

   > <img src="https://i.gyazo.com/19c6e85e2aac370fad1539df211d9357.jpg" alt="通知先作成フォームのName、Microsoft Teams、Webhook URL、Test、Save contact pointの位置" width="450px"/>

5. 通知先を先に試す場合は、`Test` を押し、表示された画面からテスト通知を送ります。  
   Teamsのテスト用チャネルの `投稿` にテストカードが届くことを確認します。

6. `Save contact point` を押します。

### 2-4. 温度が28℃を超えたら通知するルールを作る

1. 左メニューの `Alerting` → `Alert rules` を開き、  
   `New alert rule` を押します。  
   名前に `受講者01_温度が28℃を超えた` などと入力します。

2. `Define query and alert condition` で、  
   [Grafanaで温度の履歴をグラフで表示しよう](../lesson2/02_03-grafana.md)で疑似温度を表示したInfluxDBデータソースを選びます。  
   `Format` は `Time series`、エディターは `Code` を選び、  
   次のSQLを貼り付けます。  
   共有DBを使う場合は `trainee_id` の `01` を自分の受講者番号に変えます。

   ```sql
   SELECT time, temperature
   FROM sensor_data
   WHERE trainee_id = '01'
     AND source = 'synthetic'
     AND sensor_id = 'temperature'
     AND $__timeFilter(time)
   ORDER BY time
   ```

3. `Options` の取得範囲を `10m to now` にします。

4. `Alert condition` を `Last`、`Is above`、`28` にします。  
   直近10分のうち、最後に記録された温度が28℃を超えたら条件を満たします。

   > <img src="https://i.gyazo.com/a3b470da1b9037ea207ee39132c2763a.jpg" alt="InfluxDBのSQLを時系列として取得し、Last、Is above、28に設定したAlert condition" width="450px"/>

5. [InfluxDBに温度データを保存しよう](../lesson2/02_02-influxdb.md#2-6-異なる温度の値を送ってみよう)で作ったNode-REDフローを開きます。  
   温度を送る `inject` ノードの `msg.payload` を数値の `25` に変更し、  
   デプロイして1回送ります。Grafanaで `Preview alert rule condition` を押し、  
   最新の値が取れることと、条件を満たさないことを確認します。

   `sensor_data` が見つからない場合は、Grafanaの `Connections` → `Data sources` を開きます。  
   InfluxDBの接続先と `Database` が、[InfluxDBに温度データを保存しよう](../lesson2/02_02-influxdb.md#2-3-書き込みノードをつないで設定しよう)の書き込み設定と同じか確認します。  
   データが0件なら、温度を送り直し、SQLの受講者番号も確認します。

6. `Add folder and labels` で `+ New folder` ボタンを押します。  
   `Folder name` に `設備アラート` と入力し、`Create` を押します。

   > <img src="https://i.gyazo.com/e86877f7776690f074fa79732f0f1a6a.png" alt="New folder画面でフォルダー名を入力してCreateを押す場所" width="450px"/>

   作成したフォルダーを保存先に指定します。

   > <img src="https://i.gyazo.com/aeea33c406fe74f6dd5f59b72d157098.png" alt="Add folder and labelsで作成したフォルダーを選択した画面" width="450px"/>

7. `Set evaluation behavior` で  
   `+ New evaluation group` ボタンを押します。

   > <img src="https://i.gyazo.com/bb8e1144338ec3f6ccd607a6e55bff92.png" alt="Set evaluation behaviorの右側にあるNew evaluation groupボタン" width="450px"/>

   `Evaluation group name` に `温度監視`、  
   `Evaluation interval` に `1m` を指定し、`Create` を押します。

   > <img src="https://i.gyazo.com/084d7f7c9427913478798e45666f7a7c.png" alt="評価グループ名と評価間隔1mを設定しCreateを押す画面" width="450px"/>

   作成した評価グループを指定します。  
   この演習では `Pending period` を `None` にします。

8. `Configure no data and error handling` を開き、  
   `Alert state if no data or all values are null` を  
   `Normal` にします。  
   疑似温度を送らない時間が続いても、データがないことによる通知を送りません。

9. `Configure notifications` の `Contact point` で、  
   2-3で登録した通知先を選びます。  
   `Save` を押します。

   > <img src="https://i.gyazo.com/6a60287b1d1a98ab798da93d697616e3.jpg" alt="アラートルールのConfigure notificationsにあるContact pointの選択欄" width="450px"/>

### 2-5. Teamsで受信を確認する

1. 同じ `inject` ノードの `msg.payload` を数値の `31` に変更し、  
   デプロイして1回送ります。Grafanaの `Alert rules` でルールが  
   `Firing` になることを確認します。  
   判定は評価間隔ごとに行われます。

   **`Firing` になってから、Teamsに通知が届くまで2〜3分かかる場合があります。**

2. 設定したTeamsチャネルの `投稿` を開き、作成したルール名の通知が届くことを確認します。  
   `Firing` でも届かない場合は、通知の待機時間を確認したうえで、ルールの  
   `Contact point` とPower Automateの実行履歴を確認します。

3. 演習が終わったら、作成したルールを開きます。  
   右上の `More` を開き、`Pause evaluation` を選びます。

   > <img src="https://i.gyazo.com/b0e20ba2798300731097b2b0611d6c81.png" alt="GrafanaでMoreを開きPause evaluationを選ぶ位置" width="450px"/>

> 参考 [Grafana公式のMicrosoft Teams連携手順](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/manage-contact-points/integrations/configure-teams/)

### 2-6. Node-REDから信号が変化した瞬間だけ通知する

配線は `購読値を整形` → `条件を満たしたらTeamsへ` →  
`TeamsへPOST` → `Teamsの応答コード` の順です。

1. 手順2-1で読み込んだ `0704 Teams通知` タブを開きます。  
   `Subscribeを開始` を開き、`msg.topic` を  
   `ns=2;s=X0B;datatype=Boolean` に変更して `完了` を押します。

2. `購読値を整形` の出力が `条件を満たしたらTeamsへ` の  
   入力につながっていることを確認します。

3. Functionノードの `条件を満たしたらTeamsへ` を開き、  
   値が `0` から `1` に変わったときに通知を作る処理を確認します。

   ```javascript
   const threshold = 0;
   const { value, signal, recorded_at } = msg.payload;
   const isAbove = value > threshold;
   const wasAbove = context.get("wasAbove");
   context.set("wasAbove", isAbove);
   if (wasAbove !== false || !isAbove) return null;

   return {
       headers: { "Content-Type": "application/json" },
       payload: {
           type: "message",
           attachments: [{
               contentType: "application/vnd.microsoft.card.adaptive",
               contentUrl: null,
               content: {
                   $schema: "http://adaptivecards.io/schemas/adaptive-card.json",
                   type: "AdaptiveCard",
                   version: "1.2",
                   body: [{
                       type: "TextBlock",
                       text: `設備通知｜${signal} がしきい値 ${threshold} を超えました（値 ${value}、時刻 ${recorded_at}）`,
                       wrap: true
                   }]
               }
           }]
       }
   };
   ```

4. `条件を満たしたらTeamsへ` の出力が `TeamsへPOST` の  
   入力につながっていることを確認します。

5. `TeamsへPOST`（`http request`）を開きます。

6. `Method` が `POST` になっていることを確認します。

7. `URL` に[2-2. 事前準備：TeamsでWebhook URLを作成する](#2-2-事前準備teamsでwebhook-urlを作成する)  
   でコピーしたWebhook URLを貼り付けます。  
   Microsoftアカウントの認証トークンは設定しません。

8. `TeamsへPOST` を有効にして `完了` を押します。

9. `TeamsへPOST` の出力につながる `Teamsの応答コード`（`debug`）を開き、  
   出力対象が `msg.statusCode` であることを確認します。

10. `デプロイ` を押します。

### 2-7. Node-REDから送った通知をTeamsで確認する

1. `Subscribeを開始` を押します。

2. 指定した信号が一度 `0` になり、続いて `1` になるのを待ちます。  
   購読直後の値が `1` の場合は、いったん `0` になるのを待ちます。

3. Node-REDのデバッグ欄で `Teamsの応答コード` を確認します。  
   `202` はWebhookがリクエストを受け付けたことを示します。

4. Teamsで設定先チャネルの `投稿` を開き、`設備通知` で始まる  
   カードが1件届いたことを確認します。

   > <img src="https://i.gyazo.com/2d0a79f38c2e62dcab59a9711fc83662.png" alt="テスト部屋Aで投稿タブを開く場所" width="450px"/>

5. 信号が `1` のままで通知が増えないことを確認します。

6. 終了したら `TeamsへPOST` を無効にします。

7. `TeamsへPOST` の `URL` 欄を空にします。

8. `デプロイ` を押します。

`202` が出てもカードが届かない場合は、ワークフローの投稿先と  
Power Automateの実行履歴を確認します。  

## 3. Tips

Webhookを発行できない場合は、Functionの出力を `debug` につなぎ、  
条件を満たしたときに表示される `msg.payload` でカードの内容を確認します。


## 4. まとめ

Grafanaで監視しているデータがしきい値を超えた時にTeamsで通知することができました。


---

[**目次**](../readme.md) に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
