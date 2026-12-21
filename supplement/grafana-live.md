# 【予備】Grafana Liveで現在値を見よう

データベースにつながらないときに、講師の案内で使う手順です。  
Node-REDから `0` と `1` を直接送り、Grafana Liveで  
画面に点が出ることを確認します。DBに保存した履歴は、  
[Grafanaで温度の履歴をグラフで表示しよう](../day1/lesson2/02_03-grafana.md)で確認します。

> <a href="https://gyazo.com/84dfe112d119ca3253198a4f449c936d"><img src="https://i.gyazo.com/84dfe112d119ca3253198a4f449c936d.png" alt="Grafana Liveが受信した0と1の信号を時刻順に表示したグラフ" width="550px"/></a>

## 1. Node-REDから送信する

1. 講師が案内する、Grafana Liveに送信できるサービス  
   アカウントのトークンを用意します。

2. Node-REDの右上メニューから `読み込み` を開きます。  
   配布フローのJSONを貼り付け、`新規のタブ` を選んで `読み込み` を押します。

   [このフローを読み込む](../day1/flows/0902.flow.json)

   > <img src="https://i.gyazo.com/a9cc9abf3a484a6ed790a0578b686e20.png" alt="フローを読み込むダイアログで、新規のタブの選択と読み込みボタンを赤枠で表示" width="450px"/>

3. `0902 Grafana Live` タブを開きます。

4. `Grafana Live に POST` を開きます。

5. Node-REDとGrafanaが同じ環境にある場合は、URLを  
   `http://localhost:3000/api/live/push/node_red_test` にします。

6. `認証を使用` にチェックが入っていることを確認し、`種別` に `Bearer認証` を  
   選びます。手順1で用意した値を `トークン` に入力し、`完了` を押します。

   > <img src="https://i.gyazo.com/04258720b7d45563e7e85bb32b6f05c3.png" alt="Grafana Liveに送信するHTTPノードのURL、認証を使用、Bearer認証、トークン欄を赤枠で表示" width="450px"/>

7. `デプロイ` を押します。

8. サイドバーの `デバッグメッセージ` を開き、`0 を送る` ノードの左側のボタンを押します。

   > <img src="https://i.gyazo.com/05d97bd4f4eb9b56a1489a19f49338cd.png" alt="0を送るInjectノードの左側にある送信ボタンを赤枠で表示" width="435px"/>

9. `Grafana HTTP ステータス` の `msg.statusCode`  
   に `200` が表示されることを確認します。

   > <img src="https://i.gyazo.com/e3719440d53a139b8c7ebbb223ad9940.png" alt="デバッグメッセージでGrafana HTTP ステータスのmsg.statusCodeが200と表示された画面" width="303px"/>

## 2. Grafanaで受け取る

1. Grafanaで `Dashboards` → `New` → `New dashboard` を選びます。

2. `Add` メニューの `Panel` を押し、パネル中央の `Configure visualization` を選びます。

3. データソースに `-- Grafana --` を選びます。

4. `Query type` を `Live Measurements` にします。

5. `Channel` に `stream/node_red_test/plc_signal` を選びます。  
   候補にない場合は、同じ文字列を入力して `Connect to: stream/node_red_test/plc_signal` を選びます。

   > <a href="https://gyazo.com/3f108c06fcee9a015ddf14df4c6b2def"><img src="https://i.gyazo.com/3f108c06fcee9a015ddf14df4c6b2def.png" alt="GrafanaのQuery typeでLive Measurementsを選び、Channelにstream/node_red_test/plc_signalを指定した画面" width="550px"/></a>

6. 可視化を `Time series` にします。

7. パネルを開いたまま、Node-REDで `0 を送る` と `1 を送る` を  
   数秒ずつ間隔を空けて押します。

8. 送った順に `0` と `1` の点が表示されることを確認します。点を見やすくするには、`Show points` で `Always` を選びます。

## 完成したフロー

完成フローを保存し、Node-REDの `読み込み` で開けます。

[このフローを読み込む](../day1/flows/0902.flow.json)

Grafana Liveの送信先URLとトークンを設定します。

## Grafana Liveの表示範囲

Grafana Liveのパネルには、開いてから受信した点が表示用に一時的に残ります。
画面に残る範囲は、点数の上限（`Max data points`）や  
パネルの時間範囲で変わります。
後から履歴を読み返したいときは、[InfluxDBに温度データを保存しよう](../day1/lesson2/02_02-influxdb.md)の手順で測定値を保存します。

> 参考 [Grafana Liveの公式ドキュメント](https://grafana.com/docs/grafana/latest/setup-grafana/set-up-grafana-live/)・[Max data pointsの説明](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/query-transform-data/#max-data-points)

## GrafanaからOPC UA・MQTT経由のデータを直接接続する場合

Grafanaサーバーから接続先にアクセスできる環境では、  
データソースプラグインで直接接続できます。

- MQTTブローカーのトピックを購読し、パネルを開いている間に届いたデータを表示できます。

  > 参考 [MQTTデータソースの公式ドキュメント](https://grafana.com/docs/plugins/grafana-mqtt-datasource/latest/query-editor/#streaming-behavior)
- OPC UAサーバーに接続し、NodeIdで指定した信号の現在値を読み取れます。

  > 参考 [Simple OPC-UA（コミュニティプラグイン）](https://grafana.com/grafana/plugins/monyskow-simpleopcua-datasource/)

このページの内容は以上です。

---

[**目次**](../readme.md) に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
