# 参考資料一覧

Day 2の制作で、設備からデータを取る方法や、見たい内容に合う表示方法を探すときに参照してください。

## Day 1のハンズオン

| タイトル | タグ | リンク先の内容 |
| --- | --- | --- |
| [Node-REDとGrafanaを開こう](../day1/lesson2/01_02_setup.md) | Node-RED、Grafana | 制作に使う画面を開き、接続先を確認します。 |
| [Node-REDでノードをつなぎ、温度データを作ろう](../day1/lesson2/02_01-nodered.md) | Node-RED | ノードをつなぎ、値が届いているかをデバッグで確認します。 |
| [InfluxDBに温度データを保存しよう](../day1/lesson2/02_02-influxdb.md) | Node-RED、InfluxDB | 受け取った値を書き込み用に整え、時刻とともに保存します。 |
| [Grafanaで温度の履歴をグラフで表示しよう](../day1/lesson2/02_03-grafana.md) | Grafana、InfluxDB | 保存した温度を読み出し、折れ線グラフにします。 |
| [OPC UAで設備の信号を取得しよう（1/2）](../day1/lesson3/02_03-opcua-signals.md) | OPC UA、Node-RED、InfluxDB | 実習機の信号を読み取り、時刻とともに保存します。 |
| [信号の動きをGrafanaで読もう（2/2）](../day1/lesson3/02_04-opcua-grafana.md) | Grafana、InfluxDB | 保存した信号の状態を同じ時間軸に並べます。 |
| [マイコンのセンサーデータをMQTTでSubscribeしよう](../day1/lesson3/03_02-mqtt-signals.md) | MQTT、Node-RED | MQTTで配信された温度や人感センサーの値を受け取ります。 |
| [Decision Modelを使ってカメラで検品し、判定基準を変えてみよう](../day1/lesson4/02_decision-model.md) | 画像判定、Decision Model、Node-RED | カメラで撮影した画像を、指定した質問と判定基準に沿って判定します。 |
| [Grafanaで検品の履歴を見よう](../day1/miseiri/0603-grafana-inspection.md) | 画像判定、InfluxDB、Grafana | 画像の判定結果を保存し、指定した期間の判定OK率を表示します。 |
| [Teachable Machineでシールの色を判定しよう](../day1/lesson4/03_01-teachable-machine.md) | 画像判定、Teachable Machine | 見本画像からモデルを作り、新しく撮影した画像を分類します。 |
| [推論サーバーで画像の異常検知（Anomalib）を動かそう](../day1/lesson4/03_02-anomalib.md) | 画像判定、Anomalib | 正常品の画像を基準に、検査画像のどこが普段と違うかを確かめます。 |
| [InfluxDBの温度をDashboard 2.0で表示しよう](../day1/lesson2/03_01-influxdb-nodered.md) | InfluxDB、Node-RED、Dashboard 2.0 | 保存した温度の履歴をNode-REDの画面で折れ線グラフにします。 |
| [MySQLに製造データの集計結果を保存しよう（1/2）](../day1/lesson5/02_01-mysql-data.md) | MySQL、InfluxDB、Node-RED | 測定値を一定期間ごとに集計し、製造レポートとして保存します。 |
| [製造レポートを閲覧・編集するページをつくろう（2/2）](../day1/lesson5/02_02-mysql-report.md) | MySQL、Node-RED | 保存したレポートを一覧で確認し、コメントを追記します。 |
| [Grafanaで製造レポートを可視化しよう](../day1/lesson5/03_01-mysql-grafana.md) | Grafana、MySQL | 良品率などの推移をグラフで見比べ、表から各回のレポートを確認します。 |
| [設備の変化をTeamsに通知しよう](../day1/miseiri/0704-teams-notification.md) | Teams、Grafana、Node-RED | 温度や設備信号が条件を満たしたときに、Teamsへ通知します。 |

## 補足資料

| タイトル | タグ | リンク先の内容 |
| --- | --- | --- |
| [Grafanaでできる色々な見せ方・グラフの種類](./grafana-visualizations.md) | Grafana、可視化 | 表示例を見ながら、設備データの目的に合うパネルを選べます。 |
| [MQTTの設定](../supplement/mqtt-settings.md) | MQTT | 受け取るトピックの指定方法、ワイルドカード、QoSを確認できます。 |
| [レポートを組み立てるときのコード](../day1/miseiri/0702-report-node-code.md) | Node-RED、MySQL、InfluxDB | レポートを集計・保存し、画面に表示するためのコードを確認できます。 |
| [InfluxDBのテーブル定義](../supplement/influxdb-table.md) | InfluxDB、SQL | `sensor_data` の列名と、実習ごとに保存する値を確認できます。 |
| [Grafana Liveで現在値を見よう](../supplement/grafana-live.md) | Grafana、Node-RED | データベースを経由せず、Node-REDから届いた値を表示する予備手順です。 |
| [Grafanaで使うSQLを生成AIに書かせてみよう](../supplement/grafana-sql.md) | Grafana、SQL、InfluxDB、MySQL | 生成AIに渡すプロンプトと、Grafanaで使うSQLの読み方を確認できます。 |
| [MySQLのテーブル定義と追加方法](../supplement/mysql-table-design.md) | MySQL、SQL | 製造レポートの列名と、制作に使うテーブルの追加方法を確認できます。 |
| [実習設備のOPC UAノード一覧表](../supplement/opcua-node-list.md) | OPC UA | 実習機で取得できる信号と、その信号を指定するNodeIdを確認できます。 |

## 制作に役立つ公式資料

| タイトル | タグ | リンク先の内容 |
| --- | --- | --- |
| [Grafanaの可視化の種類と選び方](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/) | Grafana、可視化 | 値の推移を見る `Time series`、状態の切り替わりを見る `State timeline`、現在値を大きく示す `Stat`、範囲の中で値の位置を示す `Gauge` などを見比べられます。 |
| [GrafanaのInfluxDBクエリエディター](https://grafana.com/docs/grafana/latest/datasources/influxdb/query-editor/) | Grafana、InfluxDB、SQL | パネルでInfluxDBのデータを読み出すクエリの書き方を確認できます。 |
| [GrafanaのMySQLクエリエディター](https://grafana.com/docs/grafana/latest/datasources/mysql/query-editor/) | Grafana、MySQL、SQL | MySQLのデータを表や時系列グラフにするときの出力形式とSQLの例を確認できます。 |
| [Node-RED Cookbook](https://cookbook.nodered.org/) | Node-RED、MQTT、HTTP | メッセージの整形、条件分岐、MQTTやHTTPの送受信を、短いフロー例で確認できます。 |
| [Dashboard 2.0のチャート設定](https://dashboard.flowfuse.com/nodes/widgets/ui-chart.html) | Node-RED、Dashboard 2.0、可視化 | `ui-chart` で折れ線や棒グラフを作るときの設定と、ノードに渡すデータの例を確認できます。 |

[Day 2の目次](./readme.md) に戻る
