# MySQLに製造データの集計結果を保存しよう（1/2）

## 1. このハンズオンでつくるもの

クリスマスケーキ工場の疑似データを生成し、InfluxDBに保存します。  
そこから1分間の測定値を集計し、1回分の製造レポートをMySQLに1行保存します。

### 1-1. 完成イメージ

後編（2/2）でつくるページでは、製造レポートを一覧で確認し、  
レポートごとにコメントを追加・編集できます。

> <a href="https://gyazo.com/06a49095f6df934d9d176442bbc70403"><img src="https://i.gyazo.com/06a49095f6df934d9d176442bbc70403.png" alt="平均オーブン温度、平均在庫数、良品率、OEE、コメントが並ぶクリスマスケーキ製造レポート" width="450px"/></a>

前編（1/2）では、一覧に表示するレポートを自動発行するフローをNode-REDで組み立てます。  
上のグループは5秒ごとに測定値を保存します。  
下のグループは1分ごとに測定値を読み出し、集計結果をMySQLに保存します。

> <a href="https://gyazo.com/4dd0e322e883f8c9a5912840bda8f7e2"><img src="https://i.gyazo.com/4dd0e322e883f8c9a5912840bda8f7e2.png" alt="疑似データの保存と、1分ごとの集計・MySQLへの保存を行う2つのグループ" width="450px"/></a>

### 1-2. 事前準備

- 接続先一覧で、InfluxDBのURL・データベース名・読み取り用トークンと、  
  MySQLのホスト・ポート・データベース名・書き込み用ユーザーを確認します。
- MySQLには講師が用意した[製造レポート用のテーブル](../../supplement/mysql-table-design.md)  
  `daily_reports` を使います。
- 同じ疑似データを生成するフローをすでに動かしている場合は、そちらを停止します。

## 2. ハンズオン

### 2-1. 疑似データを準備してInfluxDBに保存する

1. **パレットの管理を開きます。**  
   パレットに `influxdb3-write` がある場合は、手順4に進みます。  
   ない場合は、Node-REDの右上のメニューから `パレットの管理` を開きます。

   > <a href="https://gyazo.com/43f9b818b30a6029cc8a4c6c6557ac26"><img src="https://i.gyazo.com/43f9b818b30a6029cc8a4c6c6557ac26.png" alt="Node-REDの右上のメニューから「パレットの管理」を開く場所" width="350px"/></a>

2. **InfluxDBの書き込みノードを検索します。**  
   `ノードを追加` タブで `node-red-contrib-influxdb3` を検索します。  
   名前の末尾に `-read` が付いていない方の `ノードを追加` を押します。

   > <a href="https://gyazo.com/5b4699fd19d4b79c56cfaed7ec87a738"><img src="https://i.gyazo.com/5b4699fd19d4b79c56cfaed7ec87a738.png" alt="書き込み用のnode-red-contrib-influxdb3と読み出し用の候補が並ぶ検索結果" width="350px"/></a>

3. **書き込みノードを追加します。**  
   確認画面に `node-red-contrib-influxdb3` と表示されていることを確認し、  
   `追加` を押します。追加が終わったら、パレットの管理を閉じます。

   > <a href="https://gyazo.com/baff32f139f34ede9327ac5214ede0f8"><img src="https://i.gyazo.com/baff32f139f34ede9327ac5214ede0f8.png" alt="書き込み用パッケージの名前と「追加」ボタンを確認する画面" width="350px"/></a>

4. **フローを読み込むタブを用意します。**  
   タブの右側にある `+` を押し、新しいタブをダブルクリックします。  
   名前を `レポート発行` に変更して `完了` を押します。  
   下のリンクからJSONファイルを保存し、右上のメニューから `読み込み` を開きます。

   [このフローを読み込む](../flows/02_01-mysql-data-2-1.flow.json)

   > <a href="https://gyazo.com/c08768863845d9c7d4d740a820472fcb"><img src="https://i.gyazo.com/c08768863845d9c7d4d740a820472fcb.png" alt="Node-REDの右上のメニューから「読み込み」を開く場所" width="350px"/></a>

5. **疑似データ生成のフローを配置します。**  
   `読み込むファイルを選択` で保存したJSONファイルを選びます。  
   読み込み先を `現在のタブ` にして `読み込み` を押します。

   > <a href="https://gyazo.com/07a87d30c703f91900ff9cbbd8f6a5dd"><img src="https://i.gyazo.com/07a87d30c703f91900ff9cbbd8f6a5dd.png" alt="読み込むファイルを選び、読み込み先を「現在のタブ」にして読み込む" width="450px"/></a>

   読み込んだフローを配置します。  
   このフローは5秒ごとに測定値をつくってInfluxDBに書きこむためのものです。

   > <a href="https://gyazo.com/81332a884a226699d79ce2d30425dde5"><img src="https://i.gyazo.com/81332a884a226699d79ce2d30425dde5.png" alt="レポート発行タブに配置した「疑似データの生成と保存」グループ" width="450px"/></a>

6. **フローの環境変数を設定します。**  
   `レポート発行` タブをダブルクリックし、`環境変数` を開きます。

   > <a href="https://gyazo.com/3bd5d93615e5723a8c984f2c42371662"><img src="https://i.gyazo.com/3bd5d93615e5723a8c984f2c42371662.png" alt="レポート発行タブから環境変数の設定を開く操作" width="450px"/></a>

   入力欄を1行追加し、名前を `TRAINEE_ID`、型を文字列にします。  
   値に自分の受講者番号を `01` のように先頭のゼロも含めて入力し、`完了` を押します。

   > <a href="https://gyazo.com/20a083a3bf867015c18ac71ccece0e96"><img src="https://i.gyazo.com/20a083a3bf867015c18ac71ccece0e96.png" alt="タブの環境変数にTRAINEE_IDを文字列で設定した例" width="350px"/></a>

7. **InfluxDBの書き込みノードの設定をします。**  
   `疑似データをInfluxDBへ書き込む`（`influxdb3-write`）を開き、  
   `Connection` で[以前に作った書き込み用接続](../lesson2/02_02-influxdb.md#2-3-書き込みノードをつないで設定しよう)を選びます。  
   接続がなければ、リンク先の手順で作成します。  
   `Database` と `Measurement` は空欄のまま `完了` を押します。  
   データベース名は接続の設定を使い、テーブル名 `sensor_data` はフローから渡します。

   > <a href="https://gyazo.com/dda182a24bcb4bb6514df2a4852e0efb"><img src="https://i.gyazo.com/dda182a24bcb4bb6514df2a4852e0efb.png" alt="書き込み用の接続を選び、MeasurementとDatabaseを空欄にした設定" width="350px"/></a>

8. **疑似データが保存されることを確認します。**  
   `デプロイ` を押すと、`5秒ごとに測定する` が自動で動きます。  
   右側のデバッグ欄を開いて、次の測定を待ちます。  
   書き込みノードの下に `written`、デバッグ欄の  
   `測定データの書き込み結果` に `array[6]` が表示されます。  
   これは、同じ時刻に記録したオーブン温度や在庫数など、6種類の測定値です。

   > <a href="https://gyazo.com/4242dceb0c7efd0526278c5efedc9d3a"><img src="https://i.gyazo.com/4242dceb0c7efd0526278c5efedc9d3a.png" alt="デバッグ欄に表示された測定データの書き込み結果とarray[6]" width="450px"/></a>

### 2-2. 集計する期間の測定値を読み出す

1分ごとに、測定が終わった直近の1分間のデータをInfluxDBから読み出すようにします。

1. **InfluxDBの読み出しノードを追加します。**  
   パレットに `influxdb3-read` がなければ、`パレットの管理` → `ノードを追加` で  
   `node-red-contrib-influxdb3-read` を検索して追加します。  
   書き込み用と違い、名前の末尾に `-read` が付きます。

   > <a href="https://gyazo.com/425f567b38cb3d0b7e2c07a292a7be35"><img src="https://i.gyazo.com/425f567b38cb3d0b7e2c07a292a7be35.png" alt="読み出し用のnode-red-contrib-influxdb3-readを検索した結果と追加ボタン" width="350px"/></a>

   > [!CAUTION]
   > `influxdb3-read` の設定画面では、`Token` に入力した値がそのまま表示されます。  
   > このノードを書き出すと、JSONにもトークンが含まれます。  
   > 画面共有やスクリーンショットの撮影時はトークンを隠し、  
   > JSONを共有するときは、共有用のコピーからトークンの値を削除してください。

2. **製造レポートの集計フローを配置します。**  
   `レポート発行` タブを開いたまま、先ほどと同じ手順で  
   読み込み先に `現在のタブ` を選び、`読み込み` を押します。

   [このフローを読み込む](../flows/02_01-mysql-data-2-2.flow.json)

   > <a href="https://gyazo.com/47da1b7a22f33b1d803c88e8b025f2ea"><img src="https://i.gyazo.com/47da1b7a22f33b1d803c88e8b025f2ea.png" alt="製造レポートの集計フローの読み込み先に「現在のタブ」を選ぶ画面" width="450px"/></a>

   `製造レポートの集計と保存` グループを疑似データの下に置きます。  
   読み出しと集計までの配線は接続済みです。

   > <a href="https://gyazo.com/addd558047bffd79c6b6500b65f9fa38"><img src="https://i.gyazo.com/addd558047bffd79c6b6500b65f9fa38.png" alt="疑似データの下に追加した「製造レポートの集計と保存」グループ" width="450px"/></a>

3. **InfluxDBの読み出しノードの設定をします。**  
   `influxdb3-read` を開き、次の項目を入力して `完了` を押します。  
   画像では `Token` を空欄にしています。実習では読み取り用トークンを入力します。

   | 項目 | 設定 |
   | --- | --- |
   | `Host` | 接続先一覧のInfluxDBのURL。手元の例は `http://localhost:8181`。 |
   | `Token` | 読み取り用トークン。 |
   | `Database` | 接続先一覧のデータベース名。例は `iot_training`。 |
   | `SQL Query` | 空欄。実行するSQLはFunctionノードから `msg.query` で届きます。 |

   > <a href="https://gyazo.com/ef31129afed3d658a0e508f5399d60d5"><img src="https://i.gyazo.com/ef31129afed3d658a0e508f5399d60d5.png" alt="読み出し用のHost、Token、Databaseと、空欄のSQL Query" width="350px"/></a>

4. **読み出した測定値を確認します。**  
   `デプロイ` を押し、デバッグ欄に `InfluxDBの集計結果` が出るまで待ちます。  
   `array[5]` の左の三角を押し、中の項目を1つ開きます。  
   `sample_count` は集計に使った測定回数です。  
   5秒ごとに記録した1分間の測定値がそろうと、5項目それぞれが `12` になります。

   > <a href="https://gyazo.com/63e3fbffc77c1bfb329517c5c32f0f4e"><img src="https://i.gyazo.com/63e3fbffc77c1bfb329517c5c32f0f4e.png" alt="InfluxDBの集計結果を展開し、5項目のうち1つでsample_countが12になった例" width="450px"/></a>

   たとえば10:00:40に測定を始めると、10:00〜10:01の測定値は12回分そろいません。  
   その場合は測定を止めずに、10:01〜10:02の集計結果を待ちます。

### 2-3. 集計結果をMySQLに保存する

1. **MySQLノードを追加します。**  
   パレットに `mysql` がなければ、`パレットの管理` → `ノードを追加` で  
   `node-red-node-mysql` を検索して追加します。

   > <a href="https://gyazo.com/8b0febe70e3bb73de1cfc185e17b628b"><img src="https://i.gyazo.com/8b0febe70e3bb73de1cfc185e17b628b.png" alt="node-red-node-mysqlの検索結果と追加ボタン" width="350px"/></a>

2. **保存用のMySQLノードを配置します。**  
   集計グループ内で、`レポートの集計値をまとめる` と  
   `MySQLの保存結果` の間に、パレットから `mysql` を1個置きます。

   > <a href="https://gyazo.com/dc01ebed4dcc382a95f4e718474d1f45"><img src="https://i.gyazo.com/dc01ebed4dcc382a95f4e718474d1f45.png" alt="集計用のFunctionノードと保存結果のデバッグノードの間に置いたmysqlノード" width="450px"/></a>

3. **フローをつなぎます。**  
   次の順に、各ノードの右端の出力を次のノードの左端の入力へつなぎます。

   ```text
   レポートの集計値をまとめる → mysql → MySQLの保存結果
   ```

   > <a href="https://gyazo.com/1ddfe369f288f5e7943ee95820d5f0fa"><img src="https://i.gyazo.com/1ddfe369f288f5e7943ee95820d5f0fa.png" alt="レポートの集計値をまとめるノードからmysqlを経てMySQLの保存結果へつなぐ2本の配線" width="450px"/></a>

4. **MySQLノードの設定をします。**  
   `mysql` を開きます。`データベース` に書き込み用の接続があれば選び、  
   `完了` を押します。接続を作る場合は `データベース` の右の `+` を押して次に進みます。

   > <a href="https://gyazo.com/c67b11288a105ea1699b8095dd5f779b"><img src="https://i.gyazo.com/c67b11288a105ea1699b8095dd5f779b.png" alt="MySQLの接続を選ぶ欄と、新しい接続を追加する＋ボタン" width="350px"/></a>

5. **MySQLの接続先を設定します。**  
   接続を新しく作る場合は、次の項目を入力します。画像で空欄になっている  
   `ユーザー` と `パスワード` も入力します。`追加` を押し、  
   MySQLノードの設定画面に戻ったら `完了` を押します。

   | 項目 | 設定 |
   | --- | --- |
   | `ホスト`・`ポート`・`データベース` | 接続先一覧の値。手元の例は `localhost`・`3306`・`iot_db`。 |
   | `ユーザー`・`パスワード` | 接続先一覧の書き込み用ユーザー名とパスワード。 |
   | `タイムゾーン` | `Z` を入力して、協定世界時（UTC）を指定します。UTCは日本時間より9時間遅れています。Grafanaで表示するタイムゾーンを自由に選べるよう、レポートの開始・終了時刻はUTCで保存します。 |

   > <a href="https://gyazo.com/6dff857d858e2904aef5609f1b5d337a"><img src="https://i.gyazo.com/6dff857d858e2904aef5609f1b5d337a.png" alt="MySQLのホスト、ポート、データベース、タイムゾーンと追加ボタン" width="350px"/></a>

### 2-4. レポートが1分ごとに保存されることを確認する

1. **完成したフローをデプロイします。**  
   `デプロイ` を押します。疑似データの書き込みは5秒ごとに、  
   レポートの発行は1分ごとにそれぞれ動きます。  
   Injectノードのボタンを押さずに、次の自動発行を待ちます。

2. **レポートが保存されることを確認します。**  
   デバッグ欄の `MySQLの保存結果` に `1` が表示されれば、  
   1分間の測定値をまとめたレポートが1行保存されています。  
   `MySQLの保存結果` には、SQLが処理した行数が表示されます。

   > <a href="https://gyazo.com/dd5f969f4f4707e4e80235f481a521f4"><img src="https://i.gyazo.com/dd5f969f4f4707e4e80235f481a521f4.png" alt="1分ごとの発行と、MySQLの保存結果に表示された処理行数1" width="450px"/></a>

> [!TIP]
> **集計結果がMySQLに保存される仕組み**  
> `レポートの集計値をまとめる` は、レポートを1行追加するSQL（`INSERT` 文）を `msg.topic` に入れます。  
> 平均温度や生産数などの値は、SQLの `?` に対応する順番で `msg.payload` に入れます。  
> `mysql` ノードは、これらの値を使ってSQLを実行し、結果を `msg.payload` に入れます。
>
> - `INSERT` 文では、処理した行数を `msg.payload.affectedRows` で確認できます。  
>   デバッグ欄の `MySQLの保存結果` に表示された `1` がこの行数です。
> - `SELECT` 文では、読み出した行が配列で返ります。

## 3. Tips

### 3-1. InfluxDBに保存する測定データ

`iot_training` の `sensor_data` に、  
5秒ごとの測定時刻（`time`）と測定値（`value`）を書き込みます。  
`trainee_id` で受講者、`source` の `hourly-synthetic`  
でこのフローの疑似データ、`sensor_id` で測定項目を識別します。  
測定項目を追加するときは `sensor_id` に新しい値を使います。

> 参考 [InfluxDB 3 Coreの書き込み形式](https://docs.influxdata.com/influxdb3/core/get-started/write/)

<details>
<summary><strong>保存する測定項目を見る</strong></summary>

| `sensor_id` | `value` に入る測定値 |
| --- | --- |
| `stock_quantity` | 測定時点の在庫数（個） |
| `oven_temperature` | オーブン温度（℃） |
| `waste_rate` | 直近15秒の不良率（%） |
| `run_seconds` | 測定間隔内に設備が稼働した時間（秒） |
| `production_count` | 測定間隔内の生産数（個） |
| `reject_count` | 測定間隔内の不良数（個） |

レポート発行時は、対象期間の測定値を集計してMySQLに保存します。  
[【応用】Grafanaで製造レポートを可視化しよう](./03_01-mysql-grafana.md)では、このレポートに記録した平均在庫数、平均オーブン温度、  
良品率、OEEなどをGrafanaで確認します。

</details>

### 3-2. データが表示されない場合

- `測定データの書き込み結果` が出なければ、デバッグ出力がオンになっているか確認します。  
  書き込みノードに `written` が出なければ `Connection` を確認し、修正後に `デプロイ` を押します。
- `InfluxDBの集計結果` が出なければ、読み出しノードの `Host`、`Token`、  
  `Database` を確認します。集計に必要な測定値が欠けた期間は飛ばし、次の期間を集計します。
- 集計結果は出るのに `MySQLの保存結果` が出ない場合は、  
  `sample_count` が各項目で `12` になっているか、MySQLの接続先が合っているかを確認します。

## 4. チャレンジ

### 4-1. 発行間隔を変えてレポートを作る

1. **発行間隔と集計時間を2分に設定します。**  
   `1分ごとにレポートを発行` を開き、`msg.payload` を数値の `2` に変えます。  
   `msg.payload` は集計する期間の長さ、`繰り返し` は発行の間隔です。  
   `時間間隔` を `2`、単位を `分` にし、名前を `2分ごとにレポートを発行` に変えて、  
   `完了` を押します。測定の間隔は5秒のままにします。

   > <a href="https://gyazo.com/df4fc051e3b73ca997d7785e4f94ad03"><img src="https://i.gyazo.com/df4fc051e3b73ca997d7785e4f94ad03.png" alt="Injectの名前、数値のmsg.payload、繰り返しの時間間隔を2分にした例" width="350px"/></a>

2. **2分ごとのレポート発行を確認します。**  
   `デプロイ` を押し、デバッグ欄で `InfluxDBの集計結果` を開きます。  
   2分間の測定値がそろうと各項目の `sample_count` は `24` になります。  
   `MySQLの保存結果` に `1` が出たら、次のハンズオンで  
   1分のレポートと2分のレポートの集計期間を見比べます。

   切り替え直後は、以前のレポートと開始時刻が重なり、保存されないことがあります。  
   そのまま次の発行を待ちます。

## 5. まとめ

疑似データを5秒ごとにInfluxDBへ保存し、その記録を1分ごとに集計してMySQLに保存しました。  
後編では、ここで作成した `レポート発行` タブとMySQLの接続を引き続き使います。

### 5-1. 完成したフロー

読み込んだら、タブの `TRAINEE_ID` とInfluxDB・MySQLの接続を設定し、デプロイします。  
同じ受講者番号で動いている疑似データのフローがあれば、先に停止します。

[このフローを読み込む](../flows/02_01-mysql-data-complete.flow.json)

次は [製造レポートを閲覧・編集するページをつくろう](./02_02-mysql-report.md) に進みます。

---

[**目次**](../readme.md) に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
