# DAY1　

## ■ オープニング 10:00-10:20

### 諸注意

- [授業における肖像権・著作権の取り扱い](../important.md)

### 研修の進め方と自己紹介 10:00-10:20

- [オープニング](https://canva.link/8keffq4sog82n2s)
  - アイスブレイク: テーブル内で自己紹介
  - [ワークシート](https://protoout-my.sharepoint.com/:x:/g/personal/office_protoout_onmicrosoft_com/cQr6bBONWHMjRrGQItvGOKj8EgUD0ok4gTWYS7M46f4FOxH_dg)
- [受講の心構えと準備](../orientation.md)

## ■ 1. 研修の全体像を把握する 10:20-10:40

### 1-1. 本研修で学ぶ領域の全体像

- [【座学】スマートファクトリーの全体像と本研修で扱う題材について](./lesson1/01_overview.md)

### 1-2. 本研修で利用する技術の全体像

- [【座学】スマートファクトリーで必要な技術要素と研修で利用する技術について](./lesson1/02_tools.md)

## ■ 2. データ連携の基礎 10:40-12:00

まずは必要なツールの動作を確認し、受講環境を整えます。  
次に、練習用の温度データを使い、Node-REDでの連携、InfluxDBでの蓄積、Grafanaでの可視化を体験します。実機からの収集は第3章で扱います。

### 2-1. データパイプラインの全体像と環境準備

- [【座学】データパイプラインの仕組みと使う技術](./lesson2/01_01_data-pipeline-overview.md)
- [【環境準備】Node-REDとGrafanaを立ち上げよう](./lesson2/01_02_setup.md)

### 2-2. データ連携のフローを作る

- 3つのステップに分けてハンズオンを実施します
  - 1: [Node-REDでノードをつなぎ、値を確認しよう](./lesson2/02_01-nodered.md)
  - 2: [InfluxDBにデータを保存しよう](./lesson2/02_02-influxdb.md)
  - 3: [Grafanaで温度の履歴を見よう](./lesson2/02_03-grafana.md)

### 2-3. 応用ハンズオン

基本実習を早く終えた方は、時間に余裕があれば取り組んでみましょう。

- [【応用】InfluxDBの温度をDashboard 2.0で表示しよう](./lesson2/03_01-influxdb-nodered.md)

---

昼食 12:00-13:00

---

## ■ 3. 実際に機器の信号を取ろう 13:00-14:20

PLCや外部センサーなどから取得したデータの通信プロトコルを知り、実際にデータを可視化することで設備の稼働状況や周辺環境の状態を確認できるようになります。

### 3-1. 通信プロトコルの全体像

- [【座学】通信プロトコルと具体的なプロトコルの比較について](./lesson3/01_01-protocol-overview.md)

### 3-2. OPC UAで設備の信号を収集し、蓄積・可視化する

- 座学
  - 1: [【座学】OPC UAについて](./lesson3/02_01-about-opcua.md)
  - 2: [設備の動きを知る方法と本研修で使用する機器](./lesson3/02_02-about-device.md)
- ハンズオン
  - [OPC UAで設備の信号を取得しよう](./lesson3/02_03-opcua-signals.md)
  - [信号の動きをGrafanaで読もう](./lesson3/02_04-opcua-grafana.md)

### 3-3. MQTTで配信されたセンサーデータを受け取る

- 座学
  - [【座学】MQTTについて](./lesson3/03_01-about-mqtt.md)
- ハンズオン
  - [マイコンのセンサーデータをMQTTでSubscribeしよう](./lesson3/03_02-mqtt-signals.md)

### 3-4. 応用ハンズオン

- [【応用】設備の変化をTeamsに通知しよう](./lesson3/04_teams-notification.md)

---

## ■ 4. カメラで撮影した画像を判定して検品してみよう 14:20-15:25

工場の検品を題材に、製品の状態をカメラ画像から判定する仕組みを作り、画像認識や異常検知がどんな場面で役立つかを理解します。

### 4-1. 画像判定の方法

- [【座学】画像を使った製品の品質判定について](./lesson4/01_image-recognition-overview.md)

### 4-2. Decision Modelでの画像判定

- [Decision Modelを使ってカメラで検品し判定基準を変えてみよう](./lesson4/02_decision-model.md)

### 4-3. 応用ハンズオン

- 1: [【応用】Teachable Machineでシールの色を判定しよう](./lesson4/03_01-teachable-machine.md)
- 2: [【応用】推論サーバーで画像の異常検知（Anomalib）を体験しよう](./lesson4/03_02-anomalib.md)

---

## ■ 5. MySQLに製造レポートを保存しよう 15:25-16:20

データベース管理システムごとの特徴を理解し、データの活用目的に応じて使い分けます。

### 5-1. データを蓄積する方法

- [【座学】データの用途に応じたデータベースの使い分け](./lesson5/01_database-overview.md)

### 5-2. MySQLでのデータ蓄積

- [MySQLに製造データの集計結果を保存しよう](./lesson5/02_01-mysql-data.md)
- [製造レポートを閲覧・編集するページをつくろう](./lesson5/02_02-mysql-report.md)

### 5-3. 応用ハンズオン

- [【応用】Grafanaで製造レポートを可視化しよう](./lesson5/03_01-mysql-grafana.md)

---

## ■ クロージング 16:30-17:00

今日作った仕組みを例に、どこでデータを集め、どう記録し、画面から何が読み取れたかを振り返ります。Day2では、チームで「誰が何を知りたいか」を決め、必要なデータと表示方法を選びます。

- クロージング: 今日のまとめと明日のワークについて
- アンケート

## ■ 補足資料

- [【補足資料】実習設備のOPC UAノード一覧表](../supplement/opcua-node-list.md)
- [【補足資料】MQTTの設定](../supplement/mqtt-settings.md)
- [【補足資料】InfluxDBのテーブル定義](../supplement/influxdb-table.md)
- [【補足資料】MySQLのテーブル定義と追加方法](../supplement/mysql-table-design.md)
- [【補足資料】Grafanaで使うSQLを生成AIに書かせてみよう](../supplement/grafana-sql.md)
- [【予備】Grafana Liveで現在値を見よう](../supplement/grafana-live.md)。データベースに接続できない場合に、講師の案内で使います。
- [obniz x Node-REDマニュアル（プロトアウト授業補助教材）](https://zenn.dev/protoout/books/07_node-red-obniz/viewer/nodered-core-node)

---

<img src="https://i.gyazo.com/02a72ab01c1a57356e459676c4fb4d6d.png" alt="dotstudio" width="70px"/>

© 2026 dotstudio inc All Rights Reserved.
