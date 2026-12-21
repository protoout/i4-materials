# Grafanaで温度の履歴をグラフで表示しよう（3/3）

前回までのハンズオンでは、Node-REDを使って温度データを送り、送信時刻と一緒にInfluxDBに保存することができました。  
今回は、いよいよ最後の工程となる、温度の履歴をグラフで表示する仕組みを作っていきます。

1. 温度データを送る
2. 温度データを保存する
3. **温度の履歴をグラフで表示する**

Grafanaは、保存したデータをグラフなどで可視化できるツールです。  
InfluxDBに保存した200℃と180℃の温度データをグラフに表示し、温度がいつ変化したのかを確認してみましょう。

## 1. このパートで作る仕組み

InfluxDBに保存した温度データを使って、Grafanaで折れ線グラフを作ります。  
横軸に測定時刻、縦軸に温度を表示します。

> <img src="https://i.gyazo.com/419d055b6d9a5206ce7d9a81a19dd84d.png" alt="200℃と180℃の測定値を表示した疑似温度の折れ線グラフ" width="450" />

## 2. ハンズオン「Grafanaで温度の履歴をグラフで表示しよう」

### 2-1. InfluxDBの接続先を追加しよう

InfluxDBに保存した温度データをGrafanaから読み込めるように、データソースを追加します。

1. Grafanaを開きます。  
   以下のようなホーム画面が表示されていたらOKです。

   > <img src="https://i.gyazo.com/52872ab5f6a17584796473dfcafe7a3b.png" alt="Grafanaのホーム画面" width="450" />

2. 左側のメニューで `Connections` を開き、`Data sources` を選びます。

   > <img src="https://i.gyazo.com/c559ecbd46a4429c74c7bfcf91b7e47e.png" alt="ConnectionsとData sourcesの位置" width="450" />

3. 右上の `Add new data source` ボタンを押します。

   > <img src="https://i.gyazo.com/a52676498a6f62507f81ecaad3f37cfc.png" alt="Add new data sourceボタンの位置" width="450" />

4. 検索欄に `InfluxDB` と入力し、表示された `InfluxDB` を選びます。

   > <img src="https://i.gyazo.com/b22ae714d353c746dbc6cfc6167b307e.png" alt="検索欄と検索結果に表示されたInfluxDB" width="450" />

5. `Query language` に `SQL` を選びます。  
   「自分が送った温度のうち、直近5分間の記録を取得する」などの、  
   データベースへの問い合わせを「Query（クエリ）」と呼びます。

   > <img src="https://i.gyazo.com/468145b25d1930d8fc73b157fc75f55f.png" alt="Query languageでSQLを選んだ画面" width="450" />

6. 次に、GrafanaからInfluxDBに接続できるよう、接続先の情報を設定していきます。  
   Grafanaの `HTTP` にある `URL` 欄に、  
   接続先一覧シートのInfluxDB欄の `Host` に記載している情報を  
   コピーして貼り付けます。

   > <img src="https://i.gyazo.com/478f7787682ff3fe264eb419f781318d.png" alt="URLの入力値を濃いグレーで隠した画面" width="450" />

7. `InfluxDB Details` に以下の情報を入力し、`Save & test` ボタンを押します。

   - `Database`：接続先一覧シートから情報をコピーして貼り付ける
   - `Token`：接続先一覧シートから情報をコピーして貼り付ける
   - `Insecure Connection`：`オン`

   > <img src="https://i.gyazo.com/ad36fa7f3d6f0e3e61ff6dc621ef097a.png" alt="DatabaseとTokenの入力値を伏せ、Insecure Connectionをオンにした画面" width="450" />

8. 以下のように `OK` と表示されているか確認しましょう。

   > <img src="https://i.gyazo.com/7012e88bed9718aa84f7f3cb8a9806b3.png" alt="Save &amp; testを押した後にOKが表示された画面" width="450" />

### 2-2. 温度を表示するパネルを作ろう

Grafanaでは、ダッシュボードにパネルを追加して、データをグラフなどで表示することができます。  
ここでは、温度の履歴を折れ線グラフで表示するためのパネルを作っていきます。

1. 左側のメニューで `Dashboards` を開き、右上の `New` → `New dashboard` を選びます。

   > <img src="https://i.gyazo.com/cfc26ab2546edc929d6d7f79b5a23a02.png" alt="Dashboards、New、New dashboardの位置" width="450" />

2. 新しいダッシュボードが開いたら、右側の `Add` にある  
   `Panel` のカード（青い `＋` が付いたグラフ）をクリックします。

   > <img src="https://i.gyazo.com/afa49a2c694f366149bb5683716c2c25.png" alt="右側のAddにあるPanelカードの位置" width="450" />

3. パネル中央の `Configure visualization` をクリックします。

   > <img src="https://i.gyazo.com/17b8d831fcc38776beeb20acd6040e61.png" alt="Configure visualizationボタンの位置" width="450" />

4. 画面下部の `Queries` で `Data source` の一覧を開き、2-1で追加した `influxdb` を選びます。

   > <img src="https://i.gyazo.com/6286ee504e2e7bbc93cfc743efd5113a.png" alt="Data sourceにinfluxdbが選択された画面" width="450" />

5. `Queries` タブ内の `Format` をプルダウンで変更します。  
   `Time series` を選びます。  
   Time series（時系列）は、時刻とともに変化するデータを扱う形式で、  
   今回は温度の変化を時刻順に表示します。

   > <img src="https://i.gyazo.com/3bbdb4f61ab29bd1e7b46345645a947a.jpg" alt="Image from Gyazo" width="450"/>

6. データの見せ方を選択します。  
   画面右側の `All visualizations` タブをクリックし、  
   `Time series` をクリックします。

   > <img src="https://i.gyazo.com/59788f0a421b4191ac2827c0f256672f.png" alt="All visualizationsタブとTime seriesの位置" width="450" />

ここまでで、データを表示するための準備ができました。  
次の手順では、データを選択してグラフとして表示します。

### 2-3. Builderで温度のグラフを作ろう

InfluxDBに保存されたデータの中から、自分が送った温度データだけを取り出し、  
グラフに表示できるように設定していきます。  
画面上で項目や条件を選び、データの取り出し方を設定できる  
Builder（ビルダー）という機能を使って、グラフを作っていきます。

1. 先ほどと同様に、画面下部の `Queries` タブ内を見ていきます。  
   青い `Run query` ボタンの右側に `Builder` と `Code` の切り替えがあるので、  
   `Builder` が選択されていることを確認します。  
   `Builder` タブの `Table` で、`sensor_data` をプルダウンから選択しましょう。

   > <img src="https://i.gyazo.com/bb869236c00a03988acc5ab272e47d25.png" alt="BuilderのTableでsensor_dataを選んだ画面" width="450" />

2. `Column` で測定時刻の `time` を選びます。  
   Column（カラム）は、保存したデータを表にしたときの、  
   時刻や温度などの各項目（列）を表しています。

   > <img src="https://i.gyazo.com/c0aa1e7ff713362c10279eb6c12c0c0b.png" alt="Columnでtimeを選んだ画面" width="450" />

3. `Column` の行の左下、`Preview` のすぐ上にある `＋` を押します。

   > <img src="https://i.gyazo.com/2087a0bac9666dd208221404a24c4895.png" alt="温度の列を追加するプラスボタンの位置" width="450" />

4. 追加された行の `Column` で `temperature` を選びます。  
   ※ `Data operations` の `mean` は平均値を求める設定です。  
   今回は送った温度をそのまま表示するため、`Data operations` は空欄のまま使用します。

   > <img src="https://i.gyazo.com/8375745d839159bf849b0c23adf62c41.png" alt="追加したColumnでtemperatureを選んだ画面" width="450" />

5. `Format` の右側にある `Filter` をオンにします。  
   Filter（フィルター）は、指定した条件に合うデータだけを取り出す機能で、  
   今回は自分が送った疑似温度データだけに絞るために使用しています。

   > <img src="https://i.gyazo.com/c1b05790f1e4dc748e7f1e33be325a4c.png" alt="Filterスイッチをオンにした画面" width="450" />

6. `Filter by column value` の左上にある `＋` を押して、条件の行を追加します。

   > <img src="https://i.gyazo.com/f9b161770b183e0da4e2a10a9a0ecec2.png" alt="Filter by column valueの条件追加ボタンの位置" width="450" />

#### 2-3-1. データを絞り込み、時刻順を指定する設定を行う

InfluxDBに保存された記録の中から、  
自分が送った疑似温度データだけを取り出し、時刻が古い順に並べます。  
Builderで条件と並び順を選ぶと、Grafanaがその設定をもとに、  
InfluxDBに送る指示（SQL）を作ります。

1. 1行目は、左から `source`、`==` を選択し、`synthetic` を入力します。  
   この条件で、疑似データ（synthetic）だけを取り出すことができます。

   > <img src="https://i.gyazo.com/7f2272e4768faf3dc53c09ea8f9ed997.png" alt="1行目にsource、等号、syntheticを設定した画面" width="450" />

2. `＋` を押して2行目を追加し、  
   左から `sensor_id`、`==` を選択し、`temperature` を入力します。  
   条件のつなぎ方は、`AND` になっていればOKです。  
   `AND` は、複数の条件すべてに合うデータを取り出す指定で、  
   今回は疑似データかつ温度データに絞るために使用しています。

   > <img src="https://i.gyazo.com/34f292bd3a460bb985b10a4dc828e4de.png" alt="2行目にsensor_idとtemperatureを設定した画面" width="450" />

3. もう一度 `＋` を押して3行目を追加し、  
   左から `trainee_id`、`==`、自分の受講者番号を設定します。  

   > <img src="https://i.gyazo.com/bacb1642a3da44b957a4a90c1c402efd.png" alt="3行目のtrainee_idを設定し、受講者番号をグレーで伏せた画面" width="450" />

4. `Order` をオンにし、`Order by` で `time` を選びます。  
   左の上向き矢印を押して昇順にし、`Limit` は空欄のままにしましょう。  
   Orderは、取り出したデータの並び順を指定する機能で、  
   今回は時刻順に並べるために使用しています。

   > <img src="https://i.gyazo.com/bd91d3f747b6b869b9f7be25a9a0cf7c.png" alt="Orderスイッチをオンにした画面" width="450" />

   > <img src="https://i.gyazo.com/28bd049c3f4e209b96f153859f75eabf.png" alt="Order byにtimeを選び、左の上向き矢印で昇順にした画面" width="450" />

#### 2-3-2. 取り出した温度をグラフで確認する

1. 画面上部の時間範囲メニューを開き、`Last 1 hour` を選びます。

   > <img src="https://i.gyazo.com/8fb48a272a6cbb962daeddb2931c77c3.png" alt="Image from Gyazo" width="450"/>

2. `Run query` を押し、200℃と180℃の点が表示されていることを確認できたら成功です。  
   うまく表示されない場合は、右上の `Refresh` ボタンを押して確認してください。

   > <img src="https://i.gyazo.com/035c304f07896ed6d3eaf940183cc5ae.png" alt="Run queryボタンを赤枠で示した画面" width="450" />

   > <img src="https://i.gyazo.com/419d055b6d9a5206ce7d9a81a19dd84d.png" alt="200℃と180℃の測定値を表示した疑似温度の折れ線グラフ" width="450" />

<br>

> [!TIP]
> **表示設定を変更して、単位（℃）をつけてみよう**
>
> 表示設定を変更し、数字の末尾に℃をつけます。
>
> 右側の設定パネルをかなり下にスクロールし、`Standard options` 欄を見つけましょう。  
> `Unit` 欄で `Celsius` を検索し、`Temperature / Celsius (°C)` を選びます。
>
> <img src="https://i.gyazo.com/17bb5ff720ffc9caebcbc8d322a761f2.png" alt="Unit欄でTemperature / Celsius (°C)を選ぶ画面" width="250" />

<br>

### 2-4. ダッシュボードを保存しよう

1. 右側の設定パネルにある `Panel options` の `Title` に `疑似温度` と入力します。

   > <img src="https://i.gyazo.com/48fe50d16740e4340e0d73c90f012924.png" alt="Title欄に疑似温度と入力した画面" width="250" />

2. 右上の `Save` ボタンをクリックします。

   > <img src="https://i.gyazo.com/332608f5b3329f93d805f3649ba2d072.png" alt="パネル編集画面の右上にあるSaveボタンを赤枠で示した画面" width="450" />

3. `Save dashboard` 画面の `Title` に `疑似温度ダッシュボード` と入力します。  
   左下の `Save` ボタンをクリックします。

   > <img src="https://i.gyazo.com/4aeae5efa94d0c0503d377004724eead.png" alt="疑似温度ダッシュボードの保存画面" width="250" />

ここまで3つのハンズオンを通して、Node-REDから送った温度データをInfluxDBに保存し、Grafanaでグラフとして可視化することができました。

## 3. Tips

### 3-1. グラフにデータが出ない場合の確認ポイント

- 時間範囲に、200℃と180℃を送った時刻が含まれているか確認する
- 送った時刻が範囲外なら、時間範囲を広げる
- 右上の `Refresh` ボタンを押して確認する
- 表示されない場合は、Node-REDから200℃と180℃をもう一度送信し、Grafanaで再度確認する
- `trainee_id` が受講者番号と一致しているか確認する

### 3-2. Builderの設定をSQLで確認しよう

パネルを編集して `Code` に切り替えると、Builderで選んだテーブル・列・条件をSQLで確認することができます。  
下のQueryを試す場合は、`trainee_id` の `'01'` を自分の受講者番号に変えてから `Run query` を押します。

```sql
SELECT time, temperature
FROM sensor_data
WHERE $__timeFilter(time)
  AND source = 'synthetic'
  AND sensor_id = 'temperature'
  AND trainee_id = '01'
ORDER BY time
```

> <img src="https://i.gyazo.com/e24dca5f30d6faed503d5566b5dbb239.jpg" alt="GrafanaのCodeで温度の履歴を取得するSQLを入力した例" width="450" />

### 3-3. 作ったフローに名前をつけよう

作成したフローに名前をつけることができます。  
フローが増えてくると、どのフローか分かりにくくなるため、内容が分かる名前をつけておくと便利です。

> <img src="https://i.gyazo.com/b7a10f3fbe472582a1d15647e35c932e.png" width="450" alt="名前を付けたフローのタブ" />

<details>
<summary>手順はこちら</summary>

1. 画面上部の `フロー 1` タブをダブルクリックして、プロパティを開きます。

> <img src="https://i.gyazo.com/17ac571d79609687c578653dbb1655f2.png" width="450" alt="フローの編集画面にある名前欄と完了ボタン" />

2. `名前` 欄に `疑似データ` と入力し、右上の `完了` ボタンを押します。

> <img src="https://i.gyazo.com/ab777647b1ec4f965be6519df65ddad3.png" width="450" alt="名前欄に疑似データと入力した画面" />

3. タブ名が `疑似データ` に変わったことを確認し、右上の `デプロイ` ボタンを押しましょう。

> <img src="https://i.gyazo.com/b7a10f3fbe472582a1d15647e35c932e.png" width="450" alt="名前を付けたタブとデプロイボタン" />

</details>

### 3-4. 作ったフローの書き出し・読み込み

完成したフローはJSONファイルとして書き出すことができ、別のタブでも再利用できます。  
書き出したJSONファイルは、Node-REDで読み込むこともできます。  
それぞれの手順を見ながら、試してみましょう。

※ 書き出したJSONファイルには、トークンなどの接続情報が含まれる場合があります。  
共有する際は、トークンなどの接続情報を削除してから共有しましょう。

> <img src="https://i.gyazo.com/a3d389d97fb20951077b720448105da4.png" width="250" alt="Node-REDで現在のフローをJSONファイルとして書き出す画面" /> <img src="https://i.gyazo.com/92df9f0af92529f22c7afe447ab6ab49.png" width="250" alt="JSON形式のフローデータを読み込む画面" />

<details>
<summary>書き出し手順はこちら</summary>

1. 右上の三本線のメニューボタンを押し、`書き出し` を選びます。  
※ フロー上で変更が残っている場合は、右上の `デプロイ` ボタンを押してください。

> <img src="https://i.gyazo.com/1acf4b75a7100f3922521a947c49868d.png" width="450" alt="右上のメニューにある書き出し項目" />

2. `フローを書き出し` 画面で `現在のタブ` を選び、`ダウンロード` ボタンを押すとJSONファイルとして保存されます。  
   `インデントなし` は改行や字下げを省いた形式、`インデント付き` は改行や字下げがあり読みやすい形式です。  
   どちらも保存されるデータの内容は同じです。

> <img src="https://i.gyazo.com/a3d389d97fb20951077b720448105da4.png" width="250" alt="現在のタブを選んだ書き出し画面とダウンロードボタン" />

3. 書き出したJSONファイルを開くと、以下のようにフローの情報が保存されていることを確認できます。

> <img src="https://i.gyazo.com/ce1fe19a873dc7d219752f0e63428bc8.png" width="350" alt="書き出したJSONファイルの中身" />

</details>

<details>
<summary>読み込み手順はこちら</summary>

1. 右上の三本線のメニューボタンを押し、`読み込み` を選びます。

> <img src="https://i.gyazo.com/5296979936ffbe67a3adb23cb4015a5a.png" width="450" alt="右上のメニューにある読み込み項目" />

2. `フローを読み込み` 画面で `読み込むファイルを選択` を押し、保存したJSONファイルを選びます。  
   JSON形式のフローデータを直接貼り付けることもできます。  
   読み込み先を選び、右下の `読み込み` ボタンを押します。

> <img src="https://i.gyazo.com/92df9f0af92529f22c7afe447ab6ab49.png" width="350" alt="JSON形式のフローデータを読み込み、読み込み先を選ぶ画面" />

3. 以下のようにフローが表示されたら、読み込み成功です。

> <img src="https://i.gyazo.com/3449821228e878498a3ddf4c0ef48fb9.png" width="450" alt="新しいタブに読み込んだフローが表示された画面" />

</details>

## 4. チャレンジ

### 4-1. 手動送信と繰り返し送信を試そう

Node-REDで200℃と180℃を手動で送り、送る順番や間隔を変えるとグラフがどう変わるか試してみましょう。  
また、`inject` ノードの繰り返しを設定し、一定間隔で送ったときのグラフと見比べてみましょう。

### 4-2. 温度が変わった時刻を業務に活かそう

グラフの200℃と180℃の点にカーソルを合わせ、それぞれの時刻を確認しましょう。  

設備の温度が下がった時刻がわかると、どんな作業の確認に役立つでしょうか。   
自分の業務に当てはめて考えてみましょう。

### 4-3. 温度データの送信とグラフの更新の自動化

動作確認では、手動でデータを送り、グラフに反映されるか確認してみてください。   
業務で温度を継続的に監視する場合は、データ送信とグラフ更新の自動化も検討していきましょう。

- Grafanaの `Refresh` を `Auto` にすると、グラフが自動で更新されます。

> <img src="https://i.gyazo.com/3c32cb4d4e1956346d6393d4c7ded4e1.png" alt="Grafanaの自動更新メニュー" width="250" />

- Node-REDの `inject` ノードで繰り返し間隔を1秒にすると、疑似温度を毎秒送信することができます。

> <img src="https://i.gyazo.com/9d8bb45a566b5a056a619ecf94a823e8.png" alt="Node-REDの1秒間隔の繰り返し設定" width="250" />


## 5. まとめ

今回は、InfluxDBに保存した温度データをGrafanaの折れ線グラフで表示し、温度が変化した時刻を確認することができました。  
3つのハンズオンを通して、Node-REDで温度データを送り、InfluxDBに保存し、Grafanaで可視化する仕組みを作ることができました。     

業務では、設備の温度が下がった時刻を運転記録や作業記録と照らし合わせ、点検や異常時の振り返りに活かすことも考えられます。  
自分の現場ではどんなデータを記録し、どの場面で活用できるか考えてみてください。

---

このページの内容は以上です。  
[◀ 目次ページ](../readme.md)に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
