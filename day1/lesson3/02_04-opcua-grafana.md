# 信号の動きをGrafanaで読もう（2/2）

## 1. このハンズオンでつくるもの

[OPC UAで設備の信号を取得しよう](./02_03-opcua-signals.md) の続きです。

Grafanaで、検知状態の変化を1本の帯で表示します。

このように設備の動きをタイムラインで表示することで、
設備が特定の動作で停止していたり遅れていたりといった不具合を見つけるのに役立ちます。

> <a href="https://gyazo.com/713117e080fa9a992d1b3ffb748f6225"><img src="https://i.gyazo.com/713117e080fa9a992d1b3ffb748f6225.png" alt="このハンズオンで作る、コンベア左側の搬送物検知のタイムライン" width="450px"/></a>

## 2. ハンズオン　「信号の動きをGrafanaで読もう」

### 2-1. Grafanaでコンベア左側のセンサーの状態を帯で見よう

#### 2-1-1. State timelineのパネルを追加する

1. Grafanaの左メニューで `Dashboards` を開き、`New` → `New dashboard` を選びます。

   > <img src="https://i.gyazo.com/d703f5811ad20ca59fdd209b115848eb.png" alt="Grafanaの全体画面でDashboardsを開いて新規ダッシュボードを作る場所" width="450px"/>

   > <img src="https://i.gyazo.com/c39c21ef6d49e6b2d67197780aa93429.png" alt="DashboardsのNewメニューからNew dashboardを選ぶ場所" width="450px"/>

2. 右側の `Add` メニューで `Panel` を押し、追加されたパネルで  
   `Configure visualization` を選びます。

   > <img src="https://i.gyazo.com/84acb732378947ffaeb94f764dfd716d.png" alt="右側のAddメニューでPanelを追加する場所" width="450px"/>

   > <img src="https://i.gyazo.com/d001624d418578e5d60299cc6d0ba508.png" alt="新しく追加したパネルのConfigure visualizationボタン" width="450px"/>

3. 下部の `Data source` で、Node-REDの書き込み先と同じ  
   `iot_training` を参照するデータソース（画面例では  
   `influxdb`）を選びます。

   > <img src="https://i.gyazo.com/57665aa6615960a8a141d5e430530940.png" alt="Data sourceの一覧からinfluxdbを選ぶ場所" width="450px"/>

   ※ InfluxDBの候補が複数ある場合は、別のタブでGrafanaを開き、左メニューの `Connections` → `Data sources` で各候補の設定を確認します。Node-REDの書き込み先と同じホスト・データベース `iot_training` を参照し、クエリ言語が `SQL` のものを選びます。

   > <img src="https://i.gyazo.com/75a1882a06a3948447789fb52dc9820b.png" alt="Grafanaの左メニューでData sourcesを開く場所とデータソース一覧" width="450px"/>

4. 右側で `All visualizations` → `State timeline` を選びます。  
   可視化の候補が閉じているときは、`Change` を押して開きます。

   > <img src="https://i.gyazo.com/d3f97ac339db876551049e30cbddcb13.png" alt="All visualizationsでState timelineを選ぶ画面" width="450px"/>

5. 右側の `Panel options` を開き、`Title` に  
   `クリスマスケーキ工場のライン` と入力します。

   > <img src="https://i.gyazo.com/44d38ef56947931a4723bc9a7b75d0b9.png" alt="Panel optionsのTitleにクリスマスケーキ工場のラインを入力する場所" width="450px"/>

#### 2-1-2. 保存した信号を取り出すクエリを設定する

1. 同じパネルの `Queries` で、クエリAの `Format` を `Table` にし、`Code` を選びます。
2. 次のSQLを貼り付け、`trainee_id` の `'01'` をNode-REDで設定した自分の受講者番号に変えます。  
   クエリはデータベースへの問い合わせです。`AS` の後ろに付けた名前が、Grafanaで帯の名前になります。

   ```sql
   SELECT time, value AS "コンベア左側で搬送物を検知"
   FROM sensor_data
   WHERE trainee_id = '01'
     AND source = 'opcua-direct'
     AND sensor_id = 'ns=2;s=X0B'
     AND $__timeFilter(time)
   ORDER BY time
   ```

   > <img src="https://i.gyazo.com/50f4d10cda7741b71567a4ad7c53c9f4.png" alt="QueriesでFormatをTableにしてCodeを選び、X0BのSQLを入力する場所とRun queryボタン" width="450px"/>

#### 2-1-3. 時間範囲を設定して帯を表示する

1. 画面上部の時間範囲で `Last 5 minutes` を選びます。  
   `Refresh` の右にある矢印から `Auto` を選び、直近5分を自動更新します。

   > <img src="https://i.gyazo.com/e0e1a3521dacd2115f454a816918ca6e.png" alt="Grafanaの時間範囲メニューでLast 5 minutesを選ぶ場所" width="450px"/>

   > <img src="https://i.gyazo.com/8ba08abaf6f4647bf1f76a444c4b5dbf.png" alt="Grafanaの更新間隔メニューでAutoを選ぶ場所" width="450px"/>

2. `Run query` を押し、コンベア左側の搬送物検知（X0B）の帯が1本表示されることを確認します。

   > <a href="https://gyazo.com/7385bc563b122c4a1d4a5ad60b9d0f46"><img src="https://i.gyazo.com/7385bc563b122c4a1d4a5ad60b9d0f46.png" alt="X0Bの検知状態が、0と1の値を持つグレーの帯1本で表示された画面" width="450px"/></a>

   直近5分にデータがない場合は、記録した時刻が含まれるように時間範囲を広げます。

#### 2-1-4. 帯の読み方を確認し、ダッシュボードを保存する

1. 帯の値 `1` はコンベア左側で搬送物を検知している状態、`0` は検知していない状態です。帯にカーソルを重ね、開始時刻・終了時刻・継続時間（`Duration`）を確認します。

2. `Save` を押します。  
   初回はダッシュボードの `Title` に  
   `自分の名前_クリスマスケーキ工場` と入力し、`Save` を押します。

   > <img src="https://i.gyazo.com/9c2f2e8df92f778f0459246f8b2b2af2.png" alt="初回のSave dashboard画面でTitleを入力する場所とSaveボタン" width="450px"/>

   保存済みのダッシュボードで時間範囲と更新間隔を既定にする場合は、`Update default time range` と `Update default refresh value` にチェックを入れてから `Save` を押します。

   > <img src="https://i.gyazo.com/3cad00d5eb08a8671e924fc09bf68f00.png" alt="保存済みダッシュボードの保存画面にある時間範囲と更新間隔のチェック欄とSaveボタン" width="450px"/>

> <a href="https://gyazo.com/7385bc563b122c4a1d4a5ad60b9d0f46"><img src="https://i.gyazo.com/7385bc563b122c4a1d4a5ad60b9d0f46.png" alt="コンベア左側のセンサーの検知状態を1本の帯で表示したタイムライン" width="450px"/></a>

**コンベア左側のセンサーの状態を確認できるタイムラインができました。**

## 3. Tips

### 3-1. Grafanaにデータが出ない場合

- Node-REDのデバッグ欄に `書き込み後のメッセージ` が出ているか確認する。
- Grafanaの時間範囲に、信号を記録した時刻が含まれているか確認する。
- SQLの `trainee_id` と `sensor_id` が、Node-REDで確認した値と一致しているか確認する。
- `Run query` または画面上部の `Refresh` で表示を更新する。

## 4. チャレンジ

### 4-1. Grafanaで複数の信号を並べ、設備の動きを見比べる

[前編の「部分フローを読み込んで購読する信号を増やす」](./02_03-opcua-signals.md#4-2-部分フローを読み込んで購読する信号を増やす) の続きです。

1. 本編で作ったパネルの編集画面で、`Duplicate query` を使ってX0Bのクエリを2つ複製します。

   > <a href="https://gyazo.com/8aefb6a193f6293db2c06af8363c5b40"><img src="https://i.gyazo.com/8aefb6a193f6293db2c06af8363c5b40.png" alt="クエリAのDuplicate queryの位置と、複製してできたクエリBとC" width="450px"/></a>

2. 複製したクエリの `AS` の表示名と `sensor_id` を、次のように変更します。元のX0Bのクエリも使います。

   | 表示名 | `sensor_id` |
   | --- | --- |
   | 回転台を右に旋回させる指令 | `ns=2;s=Y28` |
   | 回転台右端到達 | `ns=2;s=X0D` |

3. `Run query` を押し、同じ時間軸に3本の帯が表示されることを確認します。
4. 右旋回指令（`Y28`）の値が `1` になってから右端到達（`X0D`）の値が `1` になるまでの時間を、異なる区間で比べます。

   > <a href="https://gyazo.com/6c5f12d8acdcbad061aa1c176bd62d8c"><img src="https://i.gyazo.com/6c5f12d8acdcbad061aa1c176bd62d8c.png" alt="搬送物検知、右旋回指令、右端到達の3信号を同じ時間軸に並べたState timeline" width="450px"/></a>

### 4-2. 表示する信号を入れ替えてみる

[実習設備のOPC UAノード一覧表](../../supplement/opcua-node-list.md)で使いたい信号のNodeIdと型を確認します。

**Injectノードを設定します。**  
購読する信号を入れ替えるときは、先に `購読を停止` を押してから、対象のInjectノードの名前と `msg.topic` を変えます。コンベア右側の搬送物検知を選ぶ場合は、`msg.topic` に `ns=2;s=X0A;datatype=Boolean` を設定します。

`変更したフロー` でデプロイし、使う信号の開始ボタンをそれぞれ押します。デバッグ欄の `書き込み後のメッセージ` で `tags` を展開して `sensor_id` を確認し、Grafanaのクエリの `AS` と `sensor_id` をその信号に合わせて変更します。確認が終わったら、Node-REDで `購読を停止` の左の四角を押します。

### 4-3. 帯の色と表示を調整する

本編で作ったパネルの編集画面を開きます。

1. 右側の `Standard options` で `Color scheme` を  
   `Single color` にします。

   > <img src="https://i.gyazo.com/7e1044823373ec8b9e2f62e37fcabdb5.png" alt="Standard optionsのColor schemeでSingle colorを選ぶ場所" width="450px"/>

2. `Value mappings` で `Add value mappings` を押します。  
   `Condition` に `0`、`Display text` に `OFF` を入れ、  
   `Set color` でグレーを選びます。

   > <img src="https://i.gyazo.com/0cfd2317b25ae284c77132dd616ed57a.png" alt="Value mappingsのAdd value mappingsボタン" width="450px"/>

3. `Add a new mapping` → `Value` で、  
   `1` に `ON` と緑を設定して `Update` を押します。

   > <img src="https://i.gyazo.com/6a9244dcebf1011be49f1a6f9b83eb35.png" alt="0をOFFと灰色、1をONと緑に設定したValue mappingsとUpdateボタン" width="450px"/>

4. 右側の `State timeline` で  
   `Merge equal consecutive values` をオンにして、  
   同じ状態が続く区間を1本の帯にまとめます。

   > <img src="https://i.gyazo.com/0fd42e41530c2931ac517ef8065495a4.png" alt="State timelineでMerge equal consecutive valuesをオンにする場所" width="450px"/>

5. 帯では `ON` が緑、`OFF` がグレーで表示されることを確認します。画面例の時間範囲は `Last 1 hour` です。

   > <img src="https://i.gyazo.com/b5e93f4fc33ea1f2442b4663f4bca4dd.png" alt="Last 1 hourでX0Bの帯にカーソルを重ね、開始時刻・終了時刻・Durationを確認する画面" width="450px"/>

6. `Save` を押します。

## 5. まとめ

実習機からコンベア左側の信号を取得してInfluxDBに保存し、Grafanaで1本の帯として表示できました。

---

**[目次](../readme.md)** に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
