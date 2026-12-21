# 【実践】マイコンのセンサーデータをMQTTでSubscribeしよう

## 1. このハンズオンでつくるもの

講師PCが計測値（または疑似データ）をPublishし、  
受講者PCがそのトピックをSubscribeします。  
デバッグ欄でトピックとJSONの中身を確認します。

   > <img src="https://i.gyazo.com/8b98e1e91ee7c59c8f81a1464add785d.jpg" alt="USB接続したM5Stack Grayの画面に温度27.5℃、人感検出なし、遮光なしが表示されている" width="450px"/>

講師PCから、M5Stackの実測データと、3か所の疑似データをPublishします。

チャレンジでは、受け取った温度をInfluxDBに保存し、  
Grafanaで過去の変化をたどります。  
自分のNode-REDから温度をPublishする練習もできます。

### 1-1. データの通り道

マイコンまたは疑似データ → 講師PCのNode-RED → Mosquitto → 受講者PCのNode-RED

## 2. ハンズオン「センサーデータをSubscribeするフローをつくろう」

### 2-1. パレットからノードを置いてつなぐ

1. Node-REDのフロータブの右側にある `＋` を押して、新しいフローを作ります。

   > <img src="https://i.gyazo.com/fb67452d7e1ec2cb5489611cb3ecd368.png" alt="フロータブの右側にあるフローを追加する＋ボタン" width="250px"/>

2. 左の `パレット` の `ノードを検索` 欄で `mqtt in` を探し、  
   中央のキャンバスにドラッグ＆ドロップします。  
   キャンバス上では `mqtt` と表示されます。  
   パレットが閉じている場合は、画面左下の `パレット` を押して表示します。

   > <img src="https://i.gyazo.com/5bc9f195ded6f6fb705e9eb5728460cc.png" alt="パレットでmqtt inを検索し、中央のキャンバスにドラッグ＆ドロップした画面" width="450px"/>

3. 同じ欄で `debug` を探し、間を空けて `mqtt` の右にドラッグ＆ドロップします。

   > <img src="https://i.gyazo.com/3e6ff79455a282d904f84960110ee172.png" alt="パレットでdebugを検索し、mqttノードの右に置いた画面" width="450px"/>

4. `mqtt` の右端の出力端子から `debug` の左端の入力端子へドラッグしてつなぎます。

   > <img src="https://i.gyazo.com/499433bf802a0a7d6fb486eee5236071.png" alt="mqttの出力端子とdebugの入力端子をつないだ画面。2つの端子を赤丸で表示" width="450px"/>

### 2-2. `mqtt in` を設定する

1. キャンバスの `mqtt` ノードをダブルクリックして、`mqtt in` の編集画面を開きます。

2. `サーバ`（`Server`）欄で、講師PCと同じブローカーの接続設定を選びます。  
   該当する設定があれば、手順7へ進みます。

3. 新しく接続設定を作る場合は、`サーバ` 欄の右にある `＋` を押します。

   > <img src="https://i.gyazo.com/04f88116f517436779969dab5ba5a808.png" alt="mqtt inのサーバ欄にある接続設定を追加する＋ボタン" width="450px"/>

4. `接続` タブの `サーバ` と `ポート` に、講師が案内した値を入力します。

   > <img src="https://i.gyazo.com/7b43d903d2fc940c9d10fed24c7d0343.png" alt="mqtt-brokerの接続タブにあるサーバ欄とポート欄" width="450px"/>

5. 認証情報が案内されている場合は、`セキュリティ` タブの `ユーザ名`  
   と `パスワード` に入力します。

   > <img src="https://i.gyazo.com/ebd749e4d06baf3207ad97ac89e7d15e.png" alt="mqtt-brokerのセキュリティタブにあるユーザ名欄、パスワード欄と右上の追加ボタン" width="450px"/>

6. `追加` を押して `mqtt in` の編集画面に戻ります。

7. 次のとおり設定します。

   | 項目 | 設定値 |
   | --- | --- |
   | `トピック`（`Topic`） | 講師が案内したトピック。例は `training/environment/+/+` |
   | `QoS` | `0` |
   | `出力` | `JSONオブジェクト` |
   | `名前` | `センサーデータをSubscribe` |

   > <img src="https://i.gyazo.com/73d6c8230d3d0f56fd5af5a4fca4e368.png" alt="mqtt inでトピック、QoS、JSONオブジェクト出力、ノード名を設定した例" width="450px"/>

8. `完了` を押します。

### 2-3. `debug` を設定してデプロイする

1. `debug` をダブルクリックして編集画面を開きます。

2. `対象` で `msgオブジェクト全体` を選びます。  
   これで `msg.topic` と `msg.payload` の両方を確認できます。

3. `名前` に `Subscribeの結果（トピックと計測値）` と入力し、`完了` を押します。

   > <img src="https://i.gyazo.com/ad50c4d7dd72f5b6b2e0a1c27dfb1ed4.png" alt="debugノードの対象をmsgオブジェクト全体に設定し、名前を入力した画面" width="350px"/>

4. 右上の `デプロイ` を押します。

   > <img src="https://i.gyazo.com/f60d8ab598ccff8474027c6e36ac28ef.png" alt="Node-REDの右上にあるデプロイボタンを赤枠で表示" width="250px"/>

5. `センサーデータをSubscribe` ノードの下に `接続済` と表示されることを確認します。

   > <img src="https://i.gyazo.com/bb9e58f45933f136d88af3628feb88a6.png" alt="センサーデータをSubscribeノードの下に緑の接続済ステータスが出ている" width="250px"/>

### 2-4. Subscribeで届いたデータを読む

1. 右サイドバーで虫のアイコンをクリックし、`デバッグメッセージ` を開きます。

    > <img src="https://i.gyazo.com/d421c0703b4fc9d1b57558b624e79c59.png" alt="右サイドバーのデバッグメッセージを開く虫のアイコンを赤枠で表示" width="250px"/>

2. 講師がPublishしたら、  
   `Subscribeの結果（トピックと計測値）` のメッセージを展開します。

3. `msg.topic` で、どのトピックから届いたかを確認します。

4. `msg.payload` を開き、データに含まれる項目を確認します。

   > <img src="https://i.gyazo.com/949f4f6411ab7945e830ff41e5cb6517.png" alt="Node-REDのデバッグメッセージで、手順3のtopicと手順4のpayloadを赤枠で示した実測データの受信例" width="450px"/>

   この実習では、**場所ごとにトピックを分けて**います。  
   `training/environment/+/+` をSubscribeすると、  
   次の実測データと疑似データをまとめて受け取れます。

   **実測データ（M5Stack）**

   ```text
   training/
   └── environment/
       └── usb/
           └── production-line
   ```

   | トピックの末尾 | 場所 | 受信時の `msg.topic` |
   | --- | --- | --- |
   | `production-line` | 生産ライン | `training/environment/usb/production-line` |

   トピックは `production-line` までです。  
   温度・人感・遮光の3つの値は、同じ `msg.payload` に入っています。

   ```text
   msg.payload（抜粋）
   ├── temperature       温度（℃）
   ├── motion_detected   人感センサーが動きを検知すると true
   └── beam_blocked      遮光センサーの光を遮ると true
   ```

   > <img src="https://i.gyazo.com/8b98e1e91ee7c59c8f81a1464add785d.jpg" alt="USB接続したM5Stack Grayの画面に温度27.5℃、人感検出なし、遮光なしが表示されている" width="450px"/>

   M5Stackには温度・人感・遮光の3つのセンサーがつながっています。  
   人感と遮光の状態が変わらない間は、  
   M5Stackが約5秒ごとに温度を測り、3つの値をまとめてUSBで講師PCに送ります。  
   人感か遮光の状態が切り替わったときも、3つの値をすぐに送ります。  
   講師PCのNode-REDが受け取ったデータをMQTTブローカーにPublishします。

   **疑似データ**

   講師PCのNode-REDが、次の3か所の温度と湿度を想定したデータを作ります。

   ```text
   training/
   └── environment/
       └── simulated/
           ├── storage
           ├── production-line
           └── dispatch
   ```

   | トピックの末尾 | 場所 | 受信時の `msg.topic` |
   | --- | --- | --- |
   | `storage` | 保管庫 | `training/environment/simulated/storage` |
   | `production-line` | 生産ライン | `training/environment/simulated/production-line` |
   | `dispatch` | 出荷場 | `training/environment/simulated/dispatch` |

   どの場所でも、`msg.payload` で次の値を確認できます。

   ```text
   msg.payload（抜粋）
   ├── temperature         温度（℃）
   ├── humidity            相対湿度（%RH）
   └── temperature_state   温度の判定結果
   ```

   `temperature_state` は、設定範囲内なら `normal`、  
   上限を超えると `above_limit`、下限を下回ると `below_limit` になります。

5. 講師が値を変えたら、デバッグ欄で前後の `msg.payload` を見比べます。

   - M5Stackでは、講師が人感センサーの前で手を動かしたときと、  
     遮光センサーの光を遮ったときに、どの項目が `true` に変わったかを確認します。
   - 疑似データでは、上限超えと下限割れのときに `temperature`  
     と `temperature_state` を確認します。

   > <img src="https://i.gyazo.com/bb7bdc08c1fbdc25ea1a8e62c8ff794f.png" alt="左は人感だけを検出した例でmotion_detectedがtrue、右は遮光だけを検出した例でbeam_blockedがtrue" width="450px"/>

   左は人感センサーが反応したとき、右は光を遮ったときの受信例です。

## 3. Tips

### 3-1. MQTTの設定をくわしく知る

`Topic` の指定や `QoS` の意味は、[【補足資料】MQTTの設定](../../supplement/mqtt-settings.md)で確認できます。

## 4. チャレンジ

> [!CAUTION]  
> チャレンジでは、本編の `センサーデータをSubscribe` のトピックを変えます。  
> 本編のフローを残したい場合は、新しいタブにフロー全体をコピーしてから試してください。

### 4-1. Subscribeするトピックを変える

講師の疑似データが届いている状態で、  
ワイルドカードを変えると届く範囲がどう変わるか確かめます。  
[ワイルドカードの書き方](../../supplement/mqtt-settings.md#1-2-複数のトピックをまとめて受取るためにつかえるワイルドカード)

1. `センサーデータをSubscribe` の `トピック`（`Topic`）を  
   `training/environment/+/storage` に変えます。

    > <img src="https://i.gyazo.com/6b8585e5e4dbff5a7b6b68245937dd7c.png" alt="トピック欄にtraining/environment/+/storageを入力した例" width="350px"/>

2. `デプロイ` を押します。

3. デバッグ欄で、設定を変えたあとに届くトピックが  
   `training/environment/simulated/storage` であることを確認します。

   > <a href="https://gyazo.com/cc5d749bc82b522f449a1dfea6386d07"><img src="https://i.gyazo.com/cc5d749bc82b522f449a1dfea6386d07.jpg" alt="Node-REDのデバッグ欄で、保管庫のトピックだけが届いている箇所を赤枠で表示" width="450px"/></a>

4. 同じ `トピック` を `training/environment/simulated/#` に変えます。

    > <img src="https://i.gyazo.com/4e29d37990fa3ce6dfc9622a6a5475e8.png" alt="トピック欄にtraining/environment/simulated/#を入力した例" width="350px"/>

5. `デプロイ` を押します。

6. デバッグ欄で、新たに届くトピックの末尾が `storage`、  
   `production-line`、`dispatch` の3種類になることを確認します。

   > <a href="https://gyazo.com/7b29b4f15d406ea6f4e501481cb6ef40"><img src="https://i.gyazo.com/7b29b4f15d406ea6f4e501481cb6ef40.jpg" alt="Node-REDのデバッグ欄で、生産ライン・出荷場・保管庫の3種類の受信トピックを赤枠で表示" width="450px"/></a>

### 4-2. 保管庫の温度を蓄積し、Grafanaで変化を見よう

デバッグ欄では、今届いた温度を確認できます。  
温度がいつ変わったかを後から調べられるように、  
受け取った値をInfluxDBに保存して、温度のグラフにしましょう。

#### 4-2-1. Node-REDで保存する

1. `センサーデータをSubscribe` の `トピック` を  
   `training/environment/simulated/storage` に変えます。  
   `出力` は `JSONオブジェクト` のままにします。

2. `センサーデータをSubscribe` の出力から線を分けて  
   `function` につなぎます。  
   `名前` に `InfluxDB用に整形` と入力し、次のコードを貼り付けます。  
   `01` は自分の受講者番号に変えます。

   ```javascript
   const traineeId = "01";
   const temperature = msg.payload?.temperature;
   if (!Number.isFinite(temperature)) {
       return null;
   }

   msg.measurement = "sensor_data";
   msg.payload = {
       timestamp: Date.now(),
       fields: { temperature },
       tags: {
           trainee_id: traineeId,
           sensor_id: msg.topic,
           source: "mqtt"
       }
   };
   return msg;
   ```

   `msg.payload.temperature` から温度だけを取り出し、  
   Node-REDで受け取った時刻と一緒に保存する形に整えています。  
   `sensor_id` にはトピックを入れ、どの場所の記録か区別します。

3. `function` の出力を `influxdb3 write` につなぎます。  
   `Connection` では、温度データの保存で使った  
   `InfluxDB 3 Core` を選びます。  
   操作は[書き込みノードをつないで設定する手順](../lesson2/02_02-influxdb.md#2-3-書き込みノードをつないで設定しよう)で確認できます。

4. `デプロイ` を押します。講師のデータが届くと、  
   書き込みノードの下に `written` が表示されます。

   > <a href="https://gyazo.com/f427837f68033ead0280201beefdeb0f"><img src="https://i.gyazo.com/f427837f68033ead0280201beefdeb0f.png" alt="Subscribeノードの出力がDebugとFunctionに分岐し、InfluxDB書き込みノードの下にwrittenが表示された画面" width="450px"/></a>

#### 4-2-2. Grafanaで温度の変化を見る

スクリーンショットはクリックすると拡大できます。

1. GrafanaでDashboardを開きます。以前作ったものに追加してもOKです。

   > <a href="https://gyazo.com/d001624d418578e5d60299cc6d0ba508"><img src="https://i.gyazo.com/d001624d418578e5d60299cc6d0ba508.png" alt="Grafanaを開いたときの画面" width="450px"/></a>

2. `Time series` のパネルを追加します。  
   データソースは、温度のグラフで追加した `influxdb` を選びます。  
   操作は[温度を表示するパネルを作る手順](../lesson2/02_03-grafana.md#2-2-温度を表示するパネルを作ろう)で確認できます。

3. `Builder` で下の設定にします。  
   操作は[Builderで温度のグラフを作る手順](../lesson2/02_03-grafana.md#2-3-builderで温度のグラフを作ろう)で確認できます。

   | 項目 | 設定値 |
   | --- | --- |
   | `Format` | `Time series` |
   | `Table` | `sensor_data` |
   | `Column` | `time`、`temperature`（`Data operations` は空欄） |
   | `Filter by column value` | `source == mqtt`、`sensor_id == training/environment/simulated/storage`、`trainee_id == 自分の受講者番号` を `AND` でつなぐ |
   | `Order by` | `time` を昇順 |

   前に作った温度パネルとの違いは、  
   `source` と `sensor_id` でデータの出どころを絞る条件です。

   > <a href="https://gyazo.com/d5f796a795e5951276a9493d6e318d44"><img src="https://i.gyazo.com/d5f796a795e5951276a9493d6e318d44.png" alt="Grafanaのパネル編集全体で、データソース、Builder、Table、2つのColumnの位置を赤枠で表示" width="450px"/></a>

   > <a href="https://gyazo.com/23fd646d4509d10bbd5940f9f2c68bc5"><img src="https://i.gyazo.com/23fd646d4509d10bbd5940f9f2c68bc5.png" alt="Grafanaのパネル編集全体で、3つの絞り込み条件とOrder byの位置を赤枠で表示" width="450px"/></a>

4. 時間範囲を `Last 15 minutes` にし、`Run query` を押します。  
   測定値が複数届くと、保管庫の温度の変化を折れ線で確認できます。  
   表示されないときは、`written` の表示、受講者番号とトピック、  
   データが届いた時刻がグラフの時間範囲に入っているかを確かめます。

   > <a href="https://gyazo.com/4a2281baad7e56268dbe890b75a78873"><img src="https://i.gyazo.com/4a2281baad7e56268dbe890b75a78873.png" alt="保管庫の温度が折れ線で表示されたGrafanaのパネル編集全体。時間範囲とRun queryを赤枠で表示" width="450px"/></a>

出荷場の温度を表示するには、  
Node-REDとGrafanaのどの設定を変えればよいでしょうか。  
デバッグ欄に表示される `msg.topic` を手がかりに試してみましょう。

### 4-3. 自分で温度データをPublishしてみよう

`inject → mqtt out` の2つのノードで、  
ボタンを押したときに温度を1回だけPublishします。  
講師が案内する、PublishとSubscribeができる練習用トピックを使います。

[このフローを読み込む](../flows/03_02-mqtt-signals-4-3.flow.json)  
読み込み方は、[作ったフローの書き出し・読み込み](../lesson2/02_03-grafana.md#3-4-作ったフローの書き出し読み込み)で確認できます。

1. 読み込んだフローの `練習用トピックへPublish` を開き、  
   `サーバ` で練習用のブローカーを選びます。  
   `トピック` は空欄のままにすると、`inject` の `msg.topic` が使われます。

2. `練習用の温度を送る` を開き、`msg.topic` に  
   講師から案内された練習用トピックを入力します。  
   `msg.payload` にはJSONで `{"temperature":22.5}` が入っています。

   > <a href="https://gyazo.com/7fc128bc4d9a53759503bfda695642d8"><img src="https://i.gyazo.com/7fc128bc4d9a53759503bfda695642d8.png" alt="Injectノードの編集画面で、温度のJSONを入力するmsg.payloadと練習用トピックを入力するmsg.topicを赤枠で表示" width="450px"/></a>

3. 配信を確かめるため、本編の `mqtt in` と `debug` をコピーし、  
   Publish練習用のタブに貼り付けます。  
   複製した `mqtt in` の `名前` を `練習用トピックをSubscribe` に変え、  
   Publish側と同じ `サーバ` と練習用トピックを設定します。  
   `出力` は `JSONオブジェクト` にします。

4. `デプロイ` を押し、複製した `mqtt in` と  
   `mqtt out` の下に `接続済` が表示されることを確認します。

5. `練習用の温度を送る` の左端のボタンを押します。  
   デバッグ欄に `msg.topic` と `msg.payload.temperature` の `22.5` が  
   表示されれば、ブローカーを経由して自分のデータを受け取れています。

   > <a href="https://gyazo.com/f01c135b3ce1ef11415f691419cc2165"><img src="https://i.gyazo.com/f01c135b3ce1ef11415f691419cc2165.png" alt="温度をPublishするInjectボタンと、Subscribeしたトピックおよび温度22.5が入ったデバッグ結果を赤枠で表示" width="450px"/></a>

6. `inject` の温度を変えてから、もう一度デプロイしてPublishします。  
   デバッグ欄に届く値がどう変わったかを見比べます。

## 5. まとめ

本編では、講師がPublishしたセンサーデータをトピックを指定してSubscribeし、デバッグ欄でトピックと計測値を確認しました。  
チャレンジでは、受け取った温度をInfluxDBに保存してGrafanaで変化をたどり、自分のNode-REDからのPublishも試しました。

### 5-1. 完成したフロー

#### 本編の完成フロー

講師がPublishしたセンサーデータをSubscribeし、  
デバッグ欄でトピックと計測値を確認するフローです。

[このフローを読み込む](../flows/03_02-mqtt-signals-complete.flow.json)

#### チャレンジの完成フロー

読み込むと、保管庫の温度をInfluxDBに保存するタブと、  
練習用の温度をPublishして自分で受け取るタブが追加されます。

[このフローを読み込む](../flows/03_02-mqtt-signals-4-complete.flow.json)

- 保存のタブでは、講師と同じMQTTブローカーと  
  `InfluxDB 3 Core` の接続を選び、`InfluxDB用に整形` の受講者番号を変えます。
- Publishのタブでは、`mqtt out` と `mqtt in` に同じブローカーを選び、  
  `inject` の `msg.topic` と `mqtt in` のトピックを  
  同じ練習用トピックに設定します。

グラフは[手順4-2](#4-2-保管庫の温度を蓄積しgrafanaで変化を見よう)の設定でGrafanaに表示します。

---

このページの内容は以上です。  
[◀ 目次ページ](../readme.md)に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
