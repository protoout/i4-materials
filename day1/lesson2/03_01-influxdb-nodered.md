# 【応用】InfluxDBの温度をDashboard 2.0で表示しよう

## 1. このハンズオンでつくるもの

Dashboard 2.0は、Node-REDからブラウザで開ける画面を作る機能です。  
InfluxDBに保存した温度を読み出し、時刻と温度を使って折れ線グラフを作ります。

> <a href="https://gyazo.com/edcc78c3f681015abcf0d58fefa86cc0"><img src="https://i.gyazo.com/edcc78c3f681015abcf0d58fefa86cc0.jpg" alt="温度の確認ページの全体。25℃と31℃を読み出した折れ線が表示される" width="450px"/></a>

## 2. ハンズオン　「温度の折れ線グラフをつくろう」

### 2-1. InfluxDBから温度を読み出す

温度の書き込みと読み出しができるフローがすでにある場合は、[2-2. 温度を折れ線グラフにする](#2-2-温度を折れ線グラフにする)から始めてください。

[【実践】InfluxDBに温度データを保存しよう（2/3）](./02_02-influxdb.md#2-6-異なる温度の値を送ってみよう)で作った温度の書き込みフローを使います。

`influxdb3 read` にSQLを書き、自分が記録した  
直近5分間の温度を読み出します。パレットに `influxdb3-read`  
が見つからない場合は、`パレットの管理` → `ノードを追加` で  
`node-red-contrib-influxdb3-read` を追加します。

> 参考 [SQLの読み方](../../supplement/grafana-sql.md#2-sqlの読み方)・[読み出しノードの説明](https://flows.nodered.org/node/node-red-contrib-influxdb3-read)

1. 新しいタブを作り、`温度の確認` と名前を付けます。

2. `inject`、`influxdb3-read`、`debug` を左から置き、  
   各ノードの右端の出力を次のノードの左端の入力へつなぎます。`inject`  
   の名前を `温度を読み出す`、`debug` の名前を `温度の読み取り結果` にします。

   > <a href="https://gyazo.com/a94d29c6537d9d211003aad6f5aebbb5"><img src="https://i.gyazo.com/a94d29c6537d9d211003aad6f5aebbb5.png" alt="温度を読み出すinject、influxdb3-read、温度の読み取り結果を左からつなぐ出力端子と入力端子" width="700px"/></a>

3. `influxdb3-read` を開いて設定します。  
   `SQL Query` の `01` は自分の受講者番号に変え、`完了` を押します。

   | 項目 | 設定 | 意味 |
   | --- | --- | --- |
   | `Host` | 接続先一覧のInfluxDBのURL。手元の例は `http://localhost:8181` | 接続するInfluxDBを指定します。 |
   | `Token` | 接続先一覧の読み取り用トークン | データの読み取りに使う認証情報です。 |
   | `Database` | 接続先一覧のデータベース名。例は `iot_training` | どのデータベースから読むかを指定します。 |
   | `SQL Query` | 下のSQL | どの測定値を読み出すかを指定します。 |

   > <a href="https://gyazo.com/723143a5aee9e0a5ec73ad759f565bec"><img src="https://i.gyazo.com/723143a5aee9e0a5ec73ad759f565bec.png" alt="influxdb3-readのHost、Token、Database、SQL Queryの入力欄と完了ボタン。画面例のTokenは空欄" width="450px"/></a>

   ```sql
   SELECT time, temperature AS value, trainee_id FROM sensor_data WHERE trainee_id = '01' AND source = 'synthetic' AND sensor_id = 'temperature' AND time >= now() - INTERVAL '5 minutes' AND time <= now() AND temperature IS NOT NULL ORDER BY time
   ```

   `AS value` で温度を `value` という項目名で受け取ります。  
   読み出す期間は `5 minutes` の部分で指定します。

   > 参考 [InfluxDB 3 Coreの期間指定クエリ](https://docs.influxdata.com/influxdb3/core/query-data/sql/basic-query/)

4. `デプロイ` を押してから `InfluxDB保存` タブを開き、温度を送る2つの `inject` の  
   左端のボタンを、数秒ずつ間を空けて交互に2回ずつ押します。

   > <a href="https://gyazo.com/abed85364a7782436554960718fbdc87"><img src="https://i.gyazo.com/abed85364a7782436554960718fbdc87.jpg" alt="InfluxDB保存タブ。左端の25℃と31℃を送るボタンからInfluxDBへの書き込みまでが見える" width="450px"/></a>

5. `温度の確認` タブに戻り、`温度を読み出す` の左端のボタンを押します。  
   デバッグサイドバーで `msg.payload` の配列を開き、  
   先頭の要素に `time`、`value`、`trainee_id` があることを確認します。

### 2-2. 温度を折れ線グラフにする

パレットに `ダッシュボード2` の `chart` があることを確認します。  
見つからない場合は、Node-REDの右上メニュー  
から `パレットの管理` → `ノードを追加` を開き、  
`@flowfuse/node-red-dashboard` を検索して追加します。

> 参考 [Dashboard 2.0のインストール](https://dashboard.flowfuse.com/getting-started.html#installation)

ここで使うFunctionノードは、InfluxDBの応答をグラフに渡せる形に整えます。  
各測定値の時刻を `time_ms`、温度を `value` として渡すので、  
後の手順ではこの2項目をそれぞれX軸とY軸に指定します。

1. `function` を置いてダブルクリックし、名前を `グラフ用に整形` にします。  
   `コード` タブに次のコードを貼り付け、`完了` を押します。

   > <a href="https://gyazo.com/0ff18572341e4e449d939c2caf5950a6"><img src="https://i.gyazo.com/0ff18572341e4e449d939c2caf5950a6.png" alt="Functionノードの名前とコードの入力欄、完了ボタン" width="550px"/></a>

   ```javascript
   if (!Array.isArray(msg.payload)) {
       node.error("InfluxDBから温度を読み出せませんでした", msg);
       return null;
   }

   const points = msg.payload
       .map(row => {
           const time = String(row.time);
           const timeWithZone = /(?:Z|[+-]\d{2}:?\d{2})$/i.test(time) ? time : time + "Z";
           return {
               time_ms: Date.parse(timeWithZone),
               value: row.value,
               trainee_id: row.trainee_id
           };
       })
       .filter(point => Number.isFinite(point.time_ms) && Number.isFinite(point.value))
       .sort((a, b) => a.time_ms - b.time_ms);

   if (points.length === 0) {
       node.warn("書き込みフローで温度を送ってから、もう一度読み出してください");
       return null;
   }

   msg.payload = points;
   msg.topic = "温度";
   return msg;
   ```

   `time_ms` は測定時刻をミリ秒の数値に変えた値です。  
   InfluxDBの応答にタイムゾーンの表記がないときは、  
   `グラフ用に整形` でUTCを表す `Z` を補います。  
   変換した測定点を時刻順に並べ、`msg.payload` に入れ直します。

2. `influxdb3-read` の右端の出力から、`グラフ用に整形`  
   の左端の入力へ、もう1本配線します。

   > <a href="https://gyazo.com/4d251fdee24f9b9d46286231937c86c9"><img src="https://i.gyazo.com/4d251fdee24f9b9d46286231937c86c9.png" alt="influxdb3-readの右端からグラフ用に整形の左端へ配線を追加し、debugへの配線を残した状態" width="700px"/></a>

3. パレットの `ダッシュボード2` から `chart`（`ui-chart`）を置きます。  
   `グラフ用に整形` の右端の出力から `chart` の左端の入力へつなぎます。

   > <a href="https://gyazo.com/1426c8939d2dd8eb63186f3f8e3df000"><img src="https://i.gyazo.com/1426c8939d2dd8eb63186f3f8e3df000.png" alt="グラフ用に整形の右端の出力と、温度グラフのchartノードの左端の入力をつないだ完成時の配線" width="850px"/></a>

   画面例の `温度グラフ` が `chart` ノードです。

> [!TIP]
> **`chart` の `グループ` でグラフの表示先を選ぶ**
>
> `[温度の確認] 測定値` を選ぶと、`温度の確認` ページの `測定値` グループにグラフが表示されます。  
> 画面・ページ・グループの関係は[3-1. Dashboard 2.0の画面構成](#3-1-dashboard-20の画面構成)で確認できます。

4. `chart` を開きます。初回に作られる `[Page 1] Group 1` を  
   使うときは、`グループ` の右の鉛筆ボタンを押します。レポートなどの画面  
   がすでにある場合は `+` を押し、このワーク用のグループを作ります。  
   名前は `測定値`、種類は `Default`（`default`）にします。

   > <a href="https://gyazo.com/f39f669b7b253576a7bb7535711b60f6"><img src="https://i.gyazo.com/f39f669b7b253576a7bb7535711b60f6.jpg" alt="chart設定にあるGroup 1の選択欄と右横の鉛筆ボタン" width="400px"/></a>

5. グループの `ページ` で、初回に作られたページを使うときは鉛筆ボタン、  
   新しいページを作るときは `+` を押します。名前を `温度の確認`、  
   `パス` を `/temperature` にします。

   > <a href="https://gyazo.com/6cd0178f95d583812d5242fe0bf1ff71"><img src="https://i.gyazo.com/6cd0178f95d583812d5242fe0bf1ff71.jpg" alt="chartからグループ設定を開いた状態。測定値グループ名、ページ選択欄と鉛筆ボタンが見える" width="400px"/></a>

6. ページの `画面` で、このワーク用の画面を設定します。初回に作られた  
   画面を使うときは鉛筆ボタン、新しい画面を作るときは `+` を押します。  
   名前を `温度確認ダッシュボード`、パスを `/dashboard` にし、  
   ページの設定に戻ります。

   > <a href="https://gyazo.com/6bcd0c273e00ff09b1cba6476f930158"><img src="https://i.gyazo.com/6bcd0c273e00ff09b1cba6476f930158.jpg" alt="温度の確認ページで、画面の選択欄とページのパスを設定する場所" width="400px"/></a>
   >
   > <a href="https://gyazo.com/1328fe55d79b761e3fb4901b2182d6f1"><img src="https://i.gyazo.com/1328fe55d79b761e3fb4901b2182d6f1.jpg" alt="ui-baseの設定。画面名とパスを設定する欄" width="400px"/></a>

7. ページの `配置` が `格子`、`テーマ` が `Default Theme`  
   になっていることを確認します。ページ、グループの順に `追加` または  
   `更新` を押してチャートの設定に戻ります。

8. チャートを次のように設定して、`完了` を押します。

   | 項目 | 設定 | 意味 |
   | --- | --- | --- |
   | グループ | `[温度の確認] 測定値` | グラフを表示するページとグループを選びます。 |
   | ラベル | `温度の推移（℃）` | グラフの上に表示する見出しです。 |
   | 種類 | `折れ線グラフ` | 測定点を線でつなぎ、温度の変化を見られるようにします。 |
   | 動作 | `置換` | 読み出すたびに、グラフの点を今回取得したデータに入れ替えます。 |
   | X-軸の種類 | `時間軸` | 横軸を時刻にし、測定の間隔に合わせて点を配置します。 |
   | X-軸の上限 | `直近` に `0` | グラフ側で経過時間による表示制限をかけず、SQLで取得した期間のデータを表示します。 |
   | プロパティのX | 型を `キー` にして `time_ms` | 受け取った各測定データの `time_ms` を横軸の時刻に使います。 |
   | プロパティのY | 型を `キー` にして `value` | 受け取った各測定データの `value` を縦軸の温度（℃）に使います。 |

   > 参考 [Dashboard 2.0のチャート設定](https://dashboard.flowfuse.com/nodes/widgets/ui-chart.html)

   > <a href="https://gyazo.com/7a15c051adf0718a7861b94d8102c86f"><img src="https://i.gyazo.com/7a15c051adf0718a7861b94d8102c86f.jpg" alt="chartの設定欄でプロパティのXをtime_ms、Yをvalueにした状態" width="400px"/></a>

9. `デプロイ` を押し、ブラウザで `localhost:1880/dashboard/temperature` を開きます。

10. Node-REDに戻り、`温度を読み出す` のボタンを押します。  
    画面に温度の推移が表示されることを確認します。

    > <a href="https://gyazo.com/edcc78c3f681015abcf0d58fefa86cc0"><img src="https://i.gyazo.com/edcc78c3f681015abcf0d58fefa86cc0.jpg" alt="温度の確認ページの全体。25℃と31℃を読み出した折れ線が表示される" width="450px"/></a>

> [!TIP]
> **グラフの点が少ないとき**
>
> 書き込みフローのボタンから新しい温度を数件送って、もう一度読み出します。

## 3. Tips

### 3-1. Dashboard 2.0の画面構成

Dashboard 2.0では、**画面 → ページ → グループ → 表示部品**の順に配置します。

> <a href="https://gyazo.com/edcc78c3f681015abcf0d58fefa86cc0"><img src="https://i.gyazo.com/edcc78c3f681015abcf0d58fefa86cc0.jpg" alt="温度の確認ページの測定値グループに折れ線グラフが表示された画面" width="650px"/></a>

この画面の画像でいうと、画面上部の `温度の確認` がページ、白い枠の `測定値` がグループ、その中の折れ線グラフが表示部品です。

- **画面**（`ui-base`）は、ダッシュボード全体の入口です。この実習では `/dashboard` です。
- **ページ**（`ui-page`）は、ダッシュボードの中の1ページです。温度確認のページに `/temperature` を設定すると、`/dashboard/temperature` で開けます。
- **グループ**（`ui-group`）は、ページの中で部品をまとめる枠です。この実習では `測定値` グループにグラフを置きます。
- **表示部品**の `chart`（`ui-chart`）は、受け取った時刻と値を使ってグラフを描くノードです。

グラフに表示する温度は、Node-REDのフローで次の順に渡します。

```text
inject → influxdb3-read → function（整形）→ chart
```

[Node-RED Dashboard 2.0のドキュメント](https://dashboard.flowfuse.com/getting-started)

## 4. チャレンジ

Dashboard2.0のデモページを確認して他にどんな表示や機能を実装できるか確認してみましょう。

[Dashboard2.0のデモ](https://dashboard-demos.flowfuse.cloud/dashboard/audio-example)


## 5. まとめ

InfluxDBから読み出した温度を、Dashboard 2.0で折れ線グラフにしました。

### 完成したフロー

温度確認の完成フローをNode-REDに読み込みます。

[このフローを読み込む](../flows/03_01-influxdb-nodered-complete.flow.json)

`influxdb3-read` に接続先とトークンを入れ、  
SQLの `01` を自分の受講者番号に変えます。デプロイし、ブラウザで `localhost:1880/dashboard/temperature` を開きます。

このページの内容は以上です。

---

[**目次**](../readme.md) に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
