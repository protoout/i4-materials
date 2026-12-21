# InfluxDBに温度データを保存しよう（2/3）

前回のハンズオンでは、Node-REDを使って温度データと送信時刻をまとめて送ることができました。  
今回は、3つの工程のうち、2つ目の温度データを保存する仕組みを作っていきます。

1. 温度データを送る
2. **温度データを保存する**
3. 温度の履歴をグラフで表示する

InfluxDBは、温度のように時間とともに変化するデータを時刻と一緒に保存し、必要な時間帯のデータを取り出すことができる時系列データベースです。  
前回作ったフローにデータを保存する処理を追加し、温度データを保存してみましょう。

## 1. 作る仕組み

温度データを送ると、InfluxDBに1件ずつ保存され、保存したデータを読み込んで確認できる仕組み

> <img src="https://i.gyazo.com/74f41a34b31a2e433f670e1600ff6732.png" width="250" alt="InfluxDBから読み込んだ時刻と温度データ" />

### 1-1. 全体のフロー

> <img src="https://i.gyazo.com/b51c3d48f184ae4a8ecf9b662eee1958.png" width="450" alt="温度データをInfluxDBに保存し、読み込み結果を確認する完成フロー" />

## 2. ハンズオン「InfluxDBに温度データを保存しよう」

### 2-1. データを保存するための処理を追加しよう

前回作った温度データをInfluxDBに保存できるよう、`function` ノードを使って、送るデータの形式を整えていきます。

1. 左の `パレット` の検索欄に `function` と入力します。

   > <img src="https://i.gyazo.com/9037b53ce02d9a627309122d71fe0e14.png" width="450" alt="Node-REDのパレットでfunctionノードを検索した画面" />

2. `function` ノードをキャンバスにドラッグ＆ドロップします。

   > <img src="https://i.gyazo.com/42a1a798b7d9e045fc509f1190395810.png" width="450" alt="キャンバスにfunctionノードを置いた画面" />

3. `疑似データを作る` ノードの右端にある出力端子から線を引っ張って、追加した `function` ノードの左端にある入力端子につなぎます。

   > <img src="https://i.gyazo.com/fbcf854126c0596d0680fd3c4a3eb8a2.png" width="450" alt="疑似データを作るノードの出力をInfluxDB用に整形へ分岐した画面" />

4. 追加したノードをダブルクリックし、`名前` 欄に `InfluxDB用に整形` と入力します。

   > <img src="https://i.gyazo.com/24bb851fa218a6ff4e03b79e50420535.png" width="450" alt="名前欄にInfluxDB用に整形と入力した画面" />

5. `コード` タブを開き、入力済みのコードを削除します。

   > <img src="https://i.gyazo.com/f37ab15ca6e78e1ea3ef0c414e814a19.png" width="450" alt="コードを削除した後の入力欄" />

6. 以下のコードを貼り付け、先頭行の `traineeId = "01"` の **`01` を自分の受講者番号に変更**します。ダブルクォーテーション `"` は残し、右上の `完了` ボタンを押します。  
   このコードでは、温度データと送信時刻をInfluxDBに保存できる形に整え、保存先のテーブル名を示す `measurement` に `sensor_data` を指定しています。  
   ※ 今回は受講者全員で同じデータベースを使用するため、コードの先頭で受講者番号を指定し、自分が送ったデータを区別できるようにしています。

   ```javascript
   const traineeId = "01"; // 共有DBでは自分の受講者番号に変更
   const sample = msg.payload ?? {};
   const timestamp = Date.parse(sample.recorded_at);

   if (!Number.isFinite(sample.value) || !Number.isFinite(timestamp)) {
       node.error("数値と記録時刻を確認してください", msg);
       return null;
   }

   const field = sample.signal === "temperature" ? "temperature" : "value";
   const fields = { [field]: sample.value };
   if (typeof sample.label === "string") {
       fields.label = sample.label;
   }

   msg.measurement = "sensor_data";
   msg.payload = {
       timestamp,
       fields,
       tags: {
           trainee_id: traineeId,
           sensor_id: sample.signal,
           source: sample.source
       }
   };
   return msg;
   ```

   > <img src="https://i.gyazo.com/f2eb2c31540805268223996f631e3c53.png" width="450" alt="コードの先頭行にある受講者番号の設定箇所" />

   > <img src="https://i.gyazo.com/0a0292e5cfebd6530eda234df1fd2e77.png" width="350" alt="InfluxDB用に整形するコードを貼り付けた画面" />

**InfluxDBに接続して書き込もう**

Node-REDには、InfluxDBにデータを書き込むことができる `influxdb3 write` ノードがあります。  
このノードを使って、先ほど整えた温度データをInfluxDBに保存してみましょう。

### 2-2. 書き込みノードのインストール

1. Node-REDの右上にある三本線（☰）のボタンをクリックします。  
   表示されたメニューから `パレットの管理` を選びます。

   > <img src="https://i.gyazo.com/798e2bf4cf821df9a4c4b875ac3c1212.png" width="250" alt="Node-REDの右上のメニューを開き、パレットの管理を選ぶ位置" />

2. パレットの管理画面で `ノードを追加` タブを開きます。

   > <img src="https://i.gyazo.com/1564f4298b3bde5b883867785a1bcf40.png" width="450" alt="パレットの管理画面のノードを追加タブ" />

3. 検索欄に `node-red-contrib-influxdb3` と入力します。  
   検索結果の `ノードを追加` ボタンを押します。

   > <img src="https://i.gyazo.com/68e0a45ca4ea881dff5b581a2b8b148f.png" width="450" alt="InfluxDB 3の検索結果とノードを追加ボタン" />

4. インストール確認画面でパッケージ名を確認し、`追加` ボタンを押します。

   > <img src="https://i.gyazo.com/652d13c0df5b4a40dca5892ebf765d42.png" width="450" alt="InfluxDB 3のインストール確認画面。右下の追加ボタンを赤枠で表示" />

※ 検索結果に `追加しました` と表示されていれば、パレットの管理画面を閉じて次に進みます。

### 2-3. 書き込みノードをつないで設定しよう

1. 左側のパレットの検索欄に `influxdb3` と入力し、`influxdb3 write` ノードをキャンバスにドラッグ＆ドロップします。

   > <img src="https://i.gyazo.com/31c1eed92bb835c3239fb7b06a63ae4a.png" width="450" alt="パレットでInfluxDBのノードを検索した画面" />

2. `InfluxDB用に整形` ノードの右側にある出力端子から線を引っ張って、`influxdb3 write` ノードの左端にある入力端子につなぎます。

   > <img src="https://i.gyazo.com/bfb5f5b7f094c6a87a291b2238e621fb.png" width="450" alt="InfluxDB用に整形ノードと書き込みノードをつないだ画面" />

3. `influxdb3 write` ノードをダブルクリックします。  
   `Connection` の一覧を開き、`InfluxDB 3 Core` を選びます。

   > <img src="https://i.gyazo.com/4512d53090e948f19de5f08afb320234.png" width="450" alt="Connectionの一覧からInfluxDB 3 Coreを選ぶ画面" />

4. `Name` 欄に `InfluxDBへ書き込む` と入力します。

   > <img src="https://i.gyazo.com/9416eddc1f5d6eb876e845aeab4243f3.png" width="350" alt="書き込みノードのName欄にInfluxDBへ書き込むと入力した画面" />

5. `Connection` 欄の右側にある鉛筆マークをクリックします。  
   `InfluxDB 3 Core` には接続先の情報がまだ入っていないため、ここで登録していきます。

   > <img src="https://i.gyazo.com/642d02735ef8faf268f29ad99a0eb3c9.png" width="450" alt="ConnectionにInfluxDB 3 Coreが選ばれた画面" />

6. 「接続先一覧シート」を開き、InfluxDB欄に記載されている以下3つの情報をコピーして、プロパティ欄に貼り付けます。  
   入力できたら、右上の `更新` ボタンを押します。

   - Host
   - Token
   - Database

   > <img src="https://i.gyazo.com/754f96b09c04055644c1b1febdf6456e.png" width="350" alt="Host・Token・Databaseの入力値を伏せ、各入力欄と更新ボタンを赤枠で示した画面" />

7. 編集画面に戻ったら、右上の `完了` ボタンを押します。

   > <img src="https://i.gyazo.com/583aeede31dfba8fac3b626cf1a6c710.png" width="350" alt="InfluxDBへ書き込むと名前を設定したノードの編集画面にある完了ボタン" />

8. `debug` ノードを新しく追加し、`InfluxDBへ書き込む` ノードの出力につなぎます。

   > <img src="https://i.gyazo.com/04f25033d9741f996996ad1934b93610.png" width="450" alt="書き込みノードの出力をデバッグノードにつないだ画面" />

9. デバッグノードをダブルクリックし、名前欄に `書き込み後のメッセージ` と入力します。

   > <img src="https://i.gyazo.com/93d5dd3201b11ecebbecac61f9d2c4f9.png" width="350" alt="デバッグノードの名前欄に書き込み後のメッセージと入力した画面" />

10. `対象` を `msgオブジェクト全体` に変更し、右上の `完了` ボタンを押します。

    > <img src="https://i.gyazo.com/90fa3b2e1c8e5fec08aac258cfe0d212.png" width="350" alt="デバッグノードの対象にmsgオブジェクト全体を選んだ画面" />

11. `デプロイ` ボタンを押し、温度の値 `200` を1回送ります。

    > <img src="https://i.gyazo.com/c3db7791511c631001d913d2f5c934a8.png" width="450" alt="InfluxDB保存フローの配線と右上のデプロイボタンが表示された画面" />

12. デバッグ欄で、`書き込み後のメッセージ` に入っているデータを三角（▶）を押して開きます。  
    `fields` の `temperature` が `200`、`tags` の `trainee_id` が自分の受講者番号、保存先を示す `measurement` が `sensor_data` と表示されていたら成功です。
   
    > <img src="https://i.gyazo.com/c8ca38bfb243f3499ec8de8dcc234eee.png" width="450" alt="書き込み後のメッセージ全体に記録時刻、温度200、受講者番号01、保存先のsensor_dataが表示された画面" />

    書き込みに成功すると、ノードの下に `written` と表示されます。

    > <img src="https://i.gyazo.com/d66c0bfbadd32f373ab5612667dd9848.png" alt="書き込みに成功したノードの下に written と表示された画面" width="250"/>

**InfluxDBに保存したデータを確認しよう**

ここまでの手順では、InfluxDBに温度データを送ることができました。  
最後に、実際にInfluxDBにデータが保存されているかを確認するため、データを読み込むノードを使ってみましょう。

### 2-4. 読み出しノードをインストール

1. Node-REDの右上にある三本線（☰）のボタンをクリックします。  
   表示されたメニューから `パレットの管理` を選びます。

   > <img src="https://i.gyazo.com/798e2bf4cf821df9a4c4b875ac3c1212.png" width="250" alt="Node-REDの右上のメニューを開き、パレットの管理を選ぶ位置" />

2. パレットの管理画面で `ノードを追加` タブを開きます。

   > <img src="https://i.gyazo.com/1564f4298b3bde5b883867785a1bcf40.png" width="450" alt="パレットの管理画面のノードを追加タブ" />

3. 検索欄に `node-red-contrib-influxdb3-read` と入力します。  
   検索結果の `ノードを追加` ボタンを押します。

4. インストール確認画面でパッケージ名を確認し、`追加` ボタンを押します。

※ 検索結果に `追加しました` と表示されていれば、パレットの管理画面を閉じて次に進みます。

### 2-5. 読み出しノードをつないで設定しよう

1. 左側のパレットから `inject` ノードをキャンバスにドラッグ＆ドロップし、これまで作ったフローの下に配置します。

   > <img src="https://i.gyazo.com/84306b83ebda6513f1cfc1521b623f00.png" width="450" alt="パレットからinjectノードを既存フローの下に配置する画面" />

2. `inject` ノードをダブルクリックし、名前欄に `温度データの読み込み確認` と入力します。  
   右上の `完了` ボタンを押します。

   > <img src="https://i.gyazo.com/ff0c45f3ddcba8142911d3c56fd938bc.png" width="350" alt="名前欄に温度データの読み込み確認と入力し、完了ボタンを示した画面" />

3. 左側のパレットの検索欄に `influxdb3-read` と入力し、表示された `influxdb3-read` ノードをキャンバスにドラッグ＆ドロップします。

   > <img src="https://i.gyazo.com/fde8f232b2721d44ca4b833dfc11e322.png" width="450" alt="パレットの検索欄にinfluxdb3-readを入力した画面" />

4. `温度データの読み込み確認` ノードの出力端子から線を引っ張り、`influxdb3-read` ノードの入力端子につなぎます。

   > <img src="https://i.gyazo.com/7cb47ce7faf49f454646d83b5fa6f9db.png" width="450" alt="温度データの読み込み確認ノードとinfluxdb3-readノードを接続した画面" />

5. `influxdb3-read` ノードをダブルクリックします。  
   「接続先一覧シート」を開き、InfluxDB欄に記載されている以下3つの情報をコピーして、プロパティ欄に貼り付けます。  

   - Host
   - Token
   - Database

   > <img src="https://i.gyazo.com/b1fd0d435f9e8a94a1d7cf3ad1a64008.png" width="350" alt="Host・Token・Databaseを伏せ、各入力欄を赤枠で示した画面" />

6. `SQL Query` 欄に以下のコードをコピーして貼り付けます。  
   自分が送った疑似温度データを直近20分間に絞って、時刻の古い順に取得するためのコードです。

   ```sql
   SELECT time, temperature FROM sensor_data WHERE trainee_id = '01' AND sensor_id = 'temperature' AND source = 'synthetic' AND time >= now() - INTERVAL '20 minutes' ORDER BY time ASC
   ```

7. コード内の `trainee_id` の `01` の箇所を自分の受講者番号に変更しましょう。     
   ※ 前後のシングルクォーテーション（`'`）は残します。  
   変更できたら、右上の `完了` ボタンを押します。

   > <img src="https://i.gyazo.com/5a2b2b9c04eb4ab9f755c6dc9d18ce4e.png" width="350" alt="SQL Queryの受講者番号01と完了ボタンを赤枠で示した画面。Host、Token、Databaseの値は伏せています" />

8. `debug` ノードを新しく追加し、`influxdb3-read` ノードの出力端子につなぎます。  

   > <img src="https://i.gyazo.com/8c6468267b028a6e4a606a6e36fd71b9.png" width="450" alt="influxdb3-readノードからdebugノードへ接続した画面" />
 
9. 右上の `デプロイ` ボタンを押します。  
   温度を送る `inject` ノードの左端にある四角いボタンを押し、200℃のデータを送ります。

   > <img src="https://i.gyazo.com/c3db7791511c631001d913d2f5c934a8.png" width="450" alt="デプロイボタンと温度を送るinjectノードの位置を赤枠で示した画面" />

10. `温度データの読み込み確認` ノードの左端にある四角いボタンを押します。

    > <img src="https://i.gyazo.com/9370575a977349e330900c454745f83d.png" width="450" alt="温度データの読み込み確認ノードのボタンを赤枠で示した画面" />

11. 右側のデバッグ欄で、`influxdb3-read` ノードにつないだ `debug` ノードの読み込み結果を、三角（▶）を押して開きます。  
    `object` を開いて `time`（時刻）と `temperature`（温度）を確認し、送信した200℃のデータが表示されていたら成功です。  
    1つの `object` に1件分の温度データが入っています。  

    > <img src="https://i.gyazo.com/74f41a34b31a2e433f670e1600ff6732.png" width="250" alt="デバッグ欄に読み込んだ時刻と温度データが表示された画面" />

    > [!TIP]
    > **`timestamp` を省略したときデータがどうなるか？**
    >
    > 書き込み時に `timestamp` を省略すると、InfluxDBがデータを受け取った時点のサーバー時刻（UTC）が `time` に入ります。設備が値を記録した時刻を残したい場合は、その時刻を `timestamp` に指定します。

### 2-6. 異なる温度の値を送ってみよう

ここまでで、温度データを1件ずつInfluxDBに保存できるようになりました。  
次のハンズオンでGrafanaを使って温度の変化を確認できるよう、オーブンの温度が下がった場合も想定してデータを送ってみましょう。  
200℃と180℃のデータをそれぞれ送る入力ボタンを2つ用意します。

1. 前回作った `温度を1回送る` ノードをダブルクリックし、名前欄に `200°Cを送る` と入力します。  
   `msg.payload` の型が `数値` で、値が `200` になっていることを確認し、右上の `完了` ボタンを押します。

   > <img src="https://i.gyazo.com/2ec86ceb7a35db0dd3afc6c148f5e20b.png" width="350" alt="名前欄、数値200の設定欄、完了ボタンを赤枠で示したInjectノードの画面" />

2. `inject` ノードを追加し、出力を `疑似データを作る` ノードの入力につなぎます。

   > <img src="https://i.gyazo.com/bed28fc4cc365e8cc1514b953f417273.png" width="450" alt="追加したInjectノードを疑似データを作るノードにつないだ画面" />

3. 追加した `inject` ノードをダブルクリックし、名前欄に `180°Cを送る` と入力します。  
   `msg.payload` の型を `数値` にして `180` を入力し、右上の `完了` ボタンを押します。

   > <img src="https://i.gyazo.com/c52504d2a96f20fb47b38f0e4f1e89e1.png" width="350" alt="Injectノードの名前欄、数値180の設定欄、完了ボタンを赤枠で示した画面" />

4. 右上の `デプロイ` ボタンを押し、`180°Cを送る` ノードの左端にある四角いボタンを押します。

   > <img src="https://i.gyazo.com/dcd985ec5b94447aff581e598edc26b8.png" width="450" alt="200°Cと180°Cの送信ノードを用意したフローのデプロイ前の画面" />

5. デバッグ欄で `送る値と時刻` の `value` が `180` であることを確認します。  
   `書き込み後のメッセージ` を開き、`fields` の `temperature` が `180`、`tags` の `trainee_id` が自分の受講者番号、`measurement` が `sensor_data` になっていることを確認します。

   > <img src="https://i.gyazo.com/5440c3f60fac6d8085b5f1341f803389.png" width="450" alt="送る値と時刻、書き込み後のメッセージが並んだデバッグ欄" />

6. 最後に、`200°Cを送る` と `180°Cを送る` の左端にある四角いボタンを、それぞれ1回ずつ押します。  
   右側のデバッグ欄に `200` と `180` が表示されていたら成功です。

   > <img src="https://i.gyazo.com/5dd9cf41c8bed3c3d026c9ce5cdabc33.png" width="450" alt="200°Cと180°Cの送信ボタンと右側のデバッグ欄を赤枠で示した画面" />

## 3. Tips

### 3-1. うまくいかない・エラーが出る場合の確認ポイント

- `デプロイ` ボタンを押したか（ボタンが赤い場合は、再度押してください）
- デプロイ後、温度を送るノードの左端にある四角いボタンを押したか
- 温度を送る `inject` ノードの `msg.payload` の型が `数値` になっているか
- 接続設定の `Host`・`Token`・`Database` が接続先一覧シートの内容と一致しているか

### 3-2. SQLでデータを取り出す仕組みを知ろう

今回は、InfluxDBに保存した温度データを読み込むためにSQLを使用しました。  
SQLは、データベースに対してデータの取得や保存などの指示を出すための言語です。  

以下のように「自分が送った直近20分間の疑似温度データを、時刻の古い順に取得する」コードを書きました。

```sql
SELECT time, temperature
FROM sensor_data
WHERE trainee_id = '01'
  AND sensor_id = 'temperature'
  AND source = 'synthetic'
  AND time >= now() - INTERVAL '20 minutes'
ORDER BY time ASC
```
コードを分解すると、以下のようになります。

- `SELECT time, temperature FROM sensor_data`：sensor_dataというテーブルから時刻と温度を取得する。
- `WHERE trainee_id = '01'`、`AND sensor_id = 'temperature'`、`AND source = 'synthetic'`：受講者番号が01の疑似温度データに絞る。
- `AND time >= now() - INTERVAL '20 minutes'`：直近20分間のデータを取得する。
- `ORDER BY time ASC`：取得したデータを時刻の古い順に並べる。

例えば、`20 minutes` を `10 minutes` に変更すると、直近10分間のデータを取得することができます。

## 4. チャレンジ

> [!CAUTION]  
> 次のハンズオンでも今回作ったフローを使います。  
> ノードの追加などを試す場合は、新しいタブにフロー全体をコピーしてから作業してください。

### 4-1. 整形の前後でデータを見比べてみよう

`200°Cを送る` ノードの左端にある四角いボタンを押します。  
デバッグ欄で、同じ送信に対する「送る値と時刻」と「書き込み後のメッセージ」を見比べましょう。  
それぞれのメッセージで温度の値がどこに入っているかを見て、`InfluxDB用に整形` でデータの形がどう変わったか確認してみてください。

### 4-2. コードの一部を自分で編集してみよう

`influxdb3-read` ノードの `SQL Query` 欄に入力したコードの一部を、自分で編集してみましょう。  
例えば、取得する時間範囲の `20 minutes` や、データを並べる順番の `ASC` を変更することが考えられます。  

デバッグ欄の実行結果がどのように変わるかを試してみてください。

> [!TIP]
> 並び順は、古い順を `ASC`、新しい順を `DESC` と指定することができます。

### 4-3. あとで役立つ記録の仕組みを考えよう

あとから「どの設備の温度が、いつ上がったか」を調べる場面を想像してみましょう。  
温度と一緒にどんな情報を記録しておくと、あとで調べやすくなるでしょうか。

## 5. まとめ

今回は、Node-REDで温度データを整形し、送信時刻と一緒にInfluxDBに保存することができました。  
さらに、保存した温度データを読み込み、SQLを編集することで、取得する時間範囲やデータの並び順を変更することができました。

次のハンズオン「Grafanaで温度の履歴をグラフで表示しよう（3/3）」では、今回保存した温度データを使ってグラフを作っていきます。

参考：[完成したフローサンプル（json）](../flows/02_02-influxdb-complete.flow.json)

---

このページの内容は以上です。  
[◀ 目次ページ](../readme.md)に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
