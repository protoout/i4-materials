# 【応用】Grafanaで製造レポートを可視化しよう

## 1. このハンズオンでつくるもの

MySQLに保存した製造レポートをGrafanaで可視化し、  
**グラフで気になった時間帯から、該当するレポートをたどれる**ようにします。

### 1-1. 完成イメージ

上段に平均オーブン温度と良品率のグラフ、下段に製造レポートの一覧を配置します。  
グラフの1点と一覧の1行は、同じ開始時刻のレポート1件に対応します。

> <a href="https://gyazo.com/84836e5e5c82e6b494dde0a74e2756b6"><img src="https://i.gyazo.com/84836e5e5c82e6b494dde0a74e2756b6.png" alt="平均オーブン温度と良品率のグラフ、製造レポート一覧を並べた完成画面" width="450px"/></a>

※ 画像をクリックすると、Gyazoで拡大できます。

### 1-2. 事前準備

- `http://localhost:1880/daily-http/` を開き、  
  自動発行されたレポートが2件以上あることを確認します。  
  件数が足りないときは、[レポートの自動発行](./02_01-mysql-data.md#2-4-レポートが1分ごとに保存されることを確認する)を続けます。
- Node-REDの `レポート発行` タブで設定した `TRAINEE_ID` と、  
  接続先一覧にあるMySQLの読み取り用の接続情報を用意します。
- 別タブで `http://localhost:3000/` を開きます。  
  製造レポートのページは、後でコメントを入力するために開いたままにします。

## 2. ハンズオン

### 2-1. GrafanaからMySQLに接続する

Grafanaがデータを読み出す接続先を「データソース」と呼びます。  
ここでは、Node-REDが製造レポートを保存したMySQLに接続します。

1. **MySQLのデータソースを探します。**  
   左上のメニューから `Connections` → `Data sources` を開き、  
   `mysql` で検索します。  
   講師から案内された接続がある場合は、それを選びます。  
   接続済みで設定を変更する必要がなければ、[ダッシュボードの作成](#2-2-ダッシュボードを作成する)へ進みます。

   > <a href="https://gyazo.com/194602c7e24ce57e0fb4c1507b123872"><img src="https://i.gyazo.com/194602c7e24ce57e0fb4c1507b123872.png" alt="ConnectionsのData sources、既存のmysqlと新規追加ボタン" width="450px"/></a>

2. **新しく接続する場合は、MySQLを追加します。**  
   `Add new data source` を押して `mysql` を検索し、  
   `MySQL` を選びます。

   > <a href="https://gyazo.com/0caf2c99c8115d3eb65abe01f9bcd2c1"><img src="https://i.gyazo.com/0caf2c99c8115d3eb65abe01f9bcd2c1.png" alt="データソースの追加画面でMySQLを検索して選ぶ場所" width="450px"/></a>

3. **MySQLの接続先を設定します。**  
   接続先一覧を見ながら、次の欄を入力します。

   - `Host URL` にホスト名とポート番号を入力します。手元のPCでの例は `localhost:3306` です。
   - `Database name` に `iot_db` を入力します。
   - `Username` と `Password` に、読み取り用のユーザー名とパスワードを入力します。

   > <a href="https://gyazo.com/3e756ccfb73a73f57f56438254fc33f5"><img src="https://i.gyazo.com/3e756ccfb73a73f57f56438254fc33f5.png" alt="MySQLのホストとデータベース名、読み取り用の認証情報を設定する欄" width="450px"/></a>

4. **時刻の扱いを合わせて接続をテストします。**  
   この実習では、Grafanaで表示するタイムゾーンを自由に選べるように、  
   レポートの開始時刻を協定世界時（UTC）で保存しています。  
   下にスクロールし、`Session timezone` に `+00:00` を入力して  
   `Save & test` を押します。

   > <a href="https://gyazo.com/ee91c69152deca957a05964cc50b3ee1"><img src="https://i.gyazo.com/ee91c69152deca957a05964cc50b3ee1.png" alt="Session timezoneに+00:00を指定する欄とSave & testの位置" width="450px"/></a>

5. **接続できたことを確認します。**  
   `Database Connection OK` と表示されたら、接続は完了です。

   > <a href="https://gyazo.com/f9369c59902eacf6d3aa7ebab5c5b712"><img src="https://i.gyazo.com/f9369c59902eacf6d3aa7ebab5c5b712.png" alt="MySQLへの接続に成功したときに表示されるDatabase Connection OK" width="450px"/></a>

### 2-2. ダッシュボードを作成する

1. **新しいダッシュボードを開きます。**  
   左上のメニューから `Dashboards` を開き、  
   右上の `New` → `New dashboard` を選びます。

   > <a href="https://gyazo.com/11a1abecfdef711c88b3274638086e0d"><img src="https://i.gyazo.com/11a1abecfdef711c88b3274638086e0d.png" alt="DashboardsのNewからNew dashboardを選ぶ場所" width="450px"/></a>

2. **表示する時間範囲を選びます。**  
   画面上部の時間範囲を押し、直近のレポートを見る場合は `Last 1 hour` を選びます。  
   日本時間で照合できるよう、下部の表示が `JST` か確認します。  
   別の時間帯の場合は `Change time settings` から `Asia/Tokyo` を選びます。

   > <a href="https://gyazo.com/7781f515289f947101f3b04812d17207"><img src="https://i.gyazo.com/7781f515289f947101f3b04812d17207.png" alt="時間範囲でLast 1 hourを選択し、下部のJSTを確認する場所" width="450px"/></a>

3. **最初のパネルを追加します。**  
   グラフや表を表示する枠を「パネル」と呼びます。  
   あとでパネルの幅を変えられるよう、中央の `Custom grid` を選びます。  
   右側の `Panel` にある `＋` を押します。

   > <a href="https://gyazo.com/8ce66bd63e6fea5578d8e76507430290"><img src="https://i.gyazo.com/8ce66bd63e6fea5578d8e76507430290.png" alt="Custom gridの選択と右側のPanelの追加ボタン" width="450px"/></a>

### 2-3. 平均オーブン温度を折れ線グラフにする

1. **パネルのタイトルを設定します。**  
   右側の `Title` に `平均オーブン温度の推移` と入力し、  
   `Edit visualization` を押します。

   > <a href="https://gyazo.com/6d1219aa6973838ee1cd7b44a278fb64"><img src="https://i.gyazo.com/6d1219aa6973838ee1cd7b44a278fb64.png" alt="平均オーブン温度の推移と入力したTitle欄とEdit visualization" width="450px"/></a>

2. **パネルで使うデータソースを選びます。**  
   画面下部の `Data source` で、製造レポートを保存したMySQLを選びます。  
   画面例での接続名は `mysql` です。

   > <a href="https://gyazo.com/728422fb6bfd1d689553945232b09447"><img src="https://i.gyazo.com/728422fb6bfd1d689553945232b09447.png" alt="クエリのData sourceからmysqlを選択する場所" width="450px"/></a>

3. **読み出すデータの形式を選びます。**  
   時刻に沿って温度を並べるため、`Format` を `Time series` にします。

   > <a href="https://gyazo.com/8f59ae6b99ff41e0f2192fa3742e8720"><img src="https://i.gyazo.com/8f59ae6b99ff41e0f2192fa3742e8720.png" alt="SQLの取得結果をTime seriesに切り替えるFormat欄" width="450px"/></a>

4. **レポートの開始時刻と平均オーブン温度を読み出します。**  
   データベースに読み出す内容や条件を伝える文をSQLで書きます。  
   `Code` に切り替え、次のSQLを貼り付けます。  
   `'01'` を自分の受講者番号に置き換え、`Run query` を押します。

   ※ この後のSQLでも、毎回 `'01'` を同じ番号に置き換えてください。  
   画面例では撮影用の `'try1220a'` を使っています。

   ```sql
   SELECT start_at AS time,
          average_oven_temperature AS '平均オーブン温度'
   FROM daily_reports
   WHERE trainee_id = '01'
     AND submission_key LIKE 'hourly-%'
     AND average_oven_temperature IS NOT NULL
     AND $__timeFilter(start_at)
   ORDER BY start_at
   ```

   > <a href="https://gyazo.com/a85a968649b221b8e58261a6a08c11a7"><img src="https://i.gyazo.com/a85a968649b221b8e58261a6a08c11a7.png" alt="平均オーブン温度を取得するSQLの入力欄とCode、Run query" width="450px"/></a>

5. **折れ線グラフを選びます。**  
   右側の `Suggestions` で、`Time series` の最初の折れ線グラフを押します。  
   候補にない場合は `All visualizations` から `Time series` を選びます。

   > <a href="https://gyazo.com/d5a30ca0bf3c019b4ab0b5455c731430"><img src="https://i.gyazo.com/d5a30ca0bf3c019b4ab0b5455c731430.png" alt="平均オーブン温度のプレビューとTime seriesの折れ線の候補" width="450px"/></a>

6. **レポートごとの点を表示します。**  
   右側の `Graph styles` を開き、`Show points` を `Always` にします。  
   1つの点が、その回の集計期間に測定したオーブン温度の平均です。

   > <a href="https://gyazo.com/3ea7135fc656534ab904cdd00f3114fe"><img src="https://i.gyazo.com/3ea7135fc656534ab904cdd00f3114fe.png" alt="Graph stylesでShow pointsをAlwaysにする場所" width="450px"/></a>

7. **縦軸の単位を摂氏にします。**  
   `Standard options` の `Unit` で、  
   `Temperature` → `Celsius (°C)` を選びます。

   > <a href="https://gyazo.com/bbe62789f02660b4b46d3e97dc0a524b"><img src="https://i.gyazo.com/bbe62789f02660b4b46d3e97dc0a524b.png" alt="UnitでTemperatureからCelsiusを選択する場所" width="450px"/></a>

8. **グラフの表示を確認します。**  
   縦軸に `°C` が付き、レポートごとに点が表示されたら、  
   右上の `Back` でダッシュボードに戻ります。

   > <a href="https://gyazo.com/23a04c7e9256fb8a82af282db09c6889"><img src="https://i.gyazo.com/23a04c7e9256fb8a82af282db09c6889.png" alt="温度の縦軸に付いた摂氏の単位と右上のBack" width="450px"/></a>

### 2-4. 良品率のグラフに目安の線を引く

この実習では、良品率の目安を **99.73%** とします。  
同じ期間の温度と見比べられるように、温度のパネルを複製して使います。

1. **温度のパネルを複製します。**  
   編集画面で `平均オーブン温度の推移` のタイトルを押し、  
   右側の `Duplicate` を押します。

   > <a href="https://gyazo.com/a20016d87aa62fb3f95e9ebf08f5d5d8"><img src="https://i.gyazo.com/a20016d87aa62fb3f95e9ebf08f5d5d8.png" alt="温度パネルのタイトルを押して表示した右側のDuplicate" width="450px"/></a>

2. **複製したパネルのタイトルを変更します。**  
   新しく増えたパネルの `Title` に `良品率の推移` と入力し、  
   `Edit visualization` を押します。

   > <a href="https://gyazo.com/8be40228a29898f51817221a7486baa0"><img src="https://i.gyazo.com/8be40228a29898f51817221a7486baa0.png" alt="複製したパネルのTitleを良品率の推移に変更し、編集する場所" width="450px"/></a>

3. **読み出す値を良品率に変更します。**  
   `Format` は `Time series` のまま、SQL全体を次の内容に置き換えます。  
   受講者番号を合わせて `Run query` を押します。

   ```sql
   SELECT start_at AS time,
          quality_pct AS '良品率'
   FROM daily_reports
   WHERE trainee_id = '01'
     AND submission_key LIKE 'hourly-%'
     AND quality_pct IS NOT NULL
     AND $__timeFilter(start_at)
   ORDER BY start_at
   ```

   > <a href="https://gyazo.com/50010ef9808540ae7b5b5a38c3231021"><img src="https://i.gyazo.com/50010ef9808540ae7b5b5a38c3231021.png" alt="良品率を取得するSQLに差し替える欄とRun query" width="450px"/></a>

4. **単位をパーセントに変更します。**  
   `Standard options` → `Unit` で `Misc` → `Percent (0-100)` を選びます。  
   `quality_pct` には、99%なら `99` という値が入っています。

   > <a href="https://gyazo.com/7727863010c46118a384039b361d3258"><img src="https://i.gyazo.com/7727863010c46118a384039b361d3258.png" alt="UnitでMiscからPercent (0-100)を選択する場所" width="450px"/></a>

5. **縦軸の上限と小数点以下の桁数を設定します。**  
   `Standard options` の `Max` に `100`、`Decimals` に `2` を入力します。

   > <a href="https://gyazo.com/545d6e75b3a600866933ca77aa8385ee"><img src="https://i.gyazo.com/545d6e75b3a600866933ca77aa8385ee.png" alt="Standard optionsでMaxに100、Decimalsに2を入力する欄" width="450px"/></a>

6. **良品率の小さな変化を見やすくします。**  
   `Axis` の `Soft min` に `95` を入力します。  
   縦軸の下限の目安が95%になり、95%より低い値があれば表示範囲が広がります。

   > <a href="https://gyazo.com/4e3a33243579a84079dcd0e2b95f8a1f"><img src="https://i.gyazo.com/4e3a33243579a84079dcd0e2b95f8a1f.png" alt="AxisのSoft minに95を入れたときの縦軸の目盛り" width="450px"/></a>

7. **目安の値を設定します。**  
   `Thresholds` を開き、`Thresholds mode` を `Absolute` にします。  
   初期値の `80` を `99.73` に置き換えます。  
   `Base` しかないときは、`Add threshold` で入力欄を追加します。

   > <a href="https://gyazo.com/c8f9f95523266449643a16c115705c5b"><img src="https://i.gyazo.com/c8f9f95523266449643a16c115705c5b.png" alt="しきい値99.73、AbsoluteとShow thresholdsの位置" width="450px"/></a>

8. **目安線の色を選びます。**  
   `99.73` の左にある色の丸を押し、オレンジを選びます。

   > <a href="https://gyazo.com/2e7f993f1a8a75084f90132605b07b5c"><img src="https://i.gyazo.com/2e7f993f1a8a75084f90132605b07b5c.png" alt="しきい値99.73とカラーパレットのオレンジの丸" width="450px"/></a>

9. **目安の値を線で表示します。**  
   `Show thresholds` で `As lines` を選びます。

   > <a href="https://gyazo.com/6998ee141bca362316c9ce3682096506"><img src="https://i.gyazo.com/6998ee141bca362316c9ce3682096506.png" alt="Show thresholdsからAs linesを選択する場所" width="450px"/></a>

10. **目安線と良品率を見比べます。**  
    緑の点がオレンジの線より下にあれば、その回の良品率は99.73%未満です。  
    右上の `Back` でダッシュボードに戻ります。

    > <a href="https://gyazo.com/ba74f8a75a8ccc6f3cc6b7f66a6c9b52"><img src="https://i.gyazo.com/ba74f8a75a8ccc6f3cc6b7f66a6c9b52.png" alt="良品率の緑の折れ線と99.73%のオレンジの目安線、右上のBack" width="450px"/></a>

### 2-5. 製造レポートの一覧を追加する

1. **一覧用のパネルを追加します。**  
   グラフの下にポインターを移動し、`Add panel` を押します。

   > <a href="https://gyazo.com/080ce388adb0e9ced65fef47a4a01941"><img src="https://i.gyazo.com/080ce388adb0e9ced65fef47a4a01941.png" alt="グラフの下にあるAdd panelボタン" width="450px"/></a>

2. **パネルのタイトルを設定します。**  
   `Title` に `製造レポート一覧` と入力し、`Edit visualization` を押します。

   > <a href="https://gyazo.com/0802f76360eb1a89796aec67edfd4ee4"><img src="https://i.gyazo.com/0802f76360eb1a89796aec67edfd4ee4.png" alt="新しいパネルに製造レポート一覧と入力したTitleとEdit visualization" width="450px"/></a>

3. **レポートを新しい順に読み出します。**  
   `Data source` で同じMySQLを選び、`Format` を `Table` にします。  
   `Code` に切り替えて次のSQLを貼り付け、  
   受講者番号を合わせて `Run query` を押します。

   ```sql
   SELECT start_at AS time,
          ROUND(oee_pct, 1) AS 'OEE (%)',
          FORMAT(quality_pct, 2) AS '良品率 (%)',
          total_count AS '総生産数',
          reject_count AS '不良数',
          ROUND(average_oven_temperature, 1) AS '平均オーブン温度 (℃)',
          ROUND(average_stock_quantity, 1) AS '平均在庫数',
          comment AS 'コメント'
   FROM daily_reports
   WHERE trainee_id = '01'
     AND submission_key LIKE 'hourly-%'
     AND $__timeFilter(start_at)
   ORDER BY start_at DESC, id DESC
   ```

   > <a href="https://gyazo.com/ea7b93ff75b40b706c610d14a43366a3"><img src="https://i.gyazo.com/ea7b93ff75b40b706c610d14a43366a3.png" alt="開始時刻と製造実績、コメントを取り出す一覧用SQLの入力欄" width="450px"/></a>

4. **表示方法を表に切り替えます。**  
   右側の `All visualizations` を押し、`Table` を検索して選びます。  
   `Format` はデータを読み出す形式、ここで選ぶ `Table` は画面での見せ方です。

   > <a href="https://gyazo.com/49f5154f5e9b8b1e37629cd2d554c27f"><img src="https://i.gyazo.com/49f5154f5e9b8b1e37629cd2d554c27f.png" alt="FormatのTableとCode、Run query、右側のAll visualizationsからTableを選ぶ場所" width="450px"/></a>

5. **表の列幅を調整します。**  
   右側の `Table` で `Minimum column width` に `90` を入力し、  
   `Back` でダッシュボードに戻ります。

   > <a href="https://gyazo.com/baa85bd250bf216f4713e6bee82febb3"><img src="https://i.gyazo.com/baa85bd250bf216f4713e6bee82febb3.png" alt="Minimum column widthを90にして表の8列を確認した画面とBack" width="450px"/></a>

6. **グラフと一覧を並べます。**  
   パネルのタイトル部分をドラッグし、上段に温度と良品率、下段に一覧を置きます。  
   一覧の右下をドラッグして、グラフ2枚分の幅に広げます。

   > <a href="https://gyazo.com/9c1ac4fa503b1027e8b59860676ff4f4"><img src="https://i.gyazo.com/9c1ac4fa503b1027e8b59860676ff4f4.png" alt="一覧を移動する見出しと幅を広げる右下のハンドル" width="450px"/></a>

7. **表示を確認して保存画面を開きます。**  
   左端の `time` に開始時刻、右端に `コメント` が表示されていることを確認し、  
   右上の `Save` を押します。

   > <a href="https://gyazo.com/c64afbda3111a9502615377046a38417"><img src="https://i.gyazo.com/c64afbda3111a9502615377046a38417.png" alt="幅を広げて開始時刻からコメントまで見える状態の一覧とSave" width="450px"/></a>

8. **ダッシュボードに名前を付けて保存します。**  
   `Title` に `自分の名前_クリスマスケーキ製造レポート` と入力します。  
   `自分の名前` の部分を自分の名前に置き換えて `Save` を押します。

   > <a href="https://gyazo.com/ae1e1699cc3987ec55a12970ec2dbd11"><img src="https://i.gyazo.com/ae1e1699cc3987ec55a12970ec2dbd11.png" alt="Save dashboardでタイトルを入力する欄と確定用のSave" width="450px"/></a>

### 2-6. 良品率が下がった回を調べ、コメントを残す

1. **比較する期間を選びます。**  
   画面上部の時間範囲を開き、レポートが数件並ぶように  
   `From` と `To` に開始日時と終了日時を入力して `Apply time range` を押します。  
   画面例では、22時13分から22時22分までの10件を表示しています。

   > <a href="https://gyazo.com/8c257b6236641009990e10684a869e8e"><img src="https://i.gyazo.com/8c257b6236641009990e10684a869e8e.png" alt="画面上部の時間範囲とFrom、To、Apply time rangeの位置" width="450px"/></a>

2. **グラフの点と一覧の行を照合します。**  
   良品率が目安線を下回った点にポインターを合わせ、開始時刻を読み取ります。  
   一覧で同じ開始時刻の行を探し、総生産数、不良数、平均オーブン温度を確認します。

   画面例では22時19分の総生産数は101個、不良数は1個です。  
   良品は100個なので、良品率は100 ÷ 101 × 100 ≒ 99.01%です。  
   目安を下回る点がなければ、2つの点を選んで総生産数と不良数を比べてみましょう。

   > <a href="https://gyazo.com/cc9a28f67587e3978bbfd2a28aad3be1"><img src="https://i.gyazo.com/cc9a28f67587e3978bbfd2a28aad3be1.png" alt="良品率が99.01%に下がった22時19分の点と一覧の同じ時刻の行" width="450px"/></a>

3. **同じレポートの編集欄を開きます。**  
   `http://localhost:1880/daily-http/` のタブに戻ります。  
   必要に応じてページを再読み込みし、  
   `集計期間` の開始時刻が一致する行の `編集` を押します。

   > <a href="https://gyazo.com/20db2f7400745f2782dab0da9bc1a09a"><img src="https://i.gyazo.com/20db2f7400745f2782dab0da9bc1a09a.png" alt="製造レポートの22時19分から始まる行と編集ボタン" width="450px"/></a>

4. **調べたことをコメントに残します。**  
   画面例の `101個中1個が不良` のように、  
   自分のレポートで確かめた内容を入力して `保存` を押します。

   > <a href="https://gyazo.com/82b4f48539907177570c59c9dbcc7fd3"><img src="https://i.gyazo.com/82b4f48539907177570c59c9dbcc7fd3.png" alt="対象レポートにコメントを入力する欄と保存ボタン" width="450px"/></a>

5. **Grafanaでコメントの反映を確認します。**  
   ダッシュボードに戻って右上の `Refresh` を押し、  
   同じ開始時刻の行に入力したコメントが表示されることを確認します。

   > <a href="https://gyazo.com/8d3a9f5125f7e7fc38bb0a1f6e0313e3"><img src="https://i.gyazo.com/8d3a9f5125f7e7fc38bb0a1f6e0313e3.png" alt="GrafanaのRefreshと22時19分の行に反映されたコメント" width="450px"/></a>

## 3. Tips

### 3-1. 3つのパネルで同じレポートを表示する仕組み

グラフと表には、MySQLの `daily_reports` から読み出した値を使っています。  
次の条件を3つのSQLでそろえると、同じ受講者、同じ期間のレポートを比較できます。

| SQLの指定 | この実習での役割 |
| --- | --- |
| `trainee_id = '01'` | 自分の受講者番号で保存したレポートを選びます。 |
| `submission_key LIKE 'hourly-%'` | 自動発行されたレポートをキーの先頭で絞ります。`hourly-` は識別用の文字列です。発行間隔はNode-REDで設定します。 |
| `$__timeFilter(start_at)` | Grafanaで選んだ期間に開始時刻が入るレポートを選びます。 |
| `start_at AS time` | レポートの開始時刻をグラフの横軸と一覧の `time` 列に使います。 |

グラフでは `ORDER BY start_at` で古い順に並べ、値がない点を除いています。  
表では `ORDER BY start_at DESC, id DESC` で新しい順に並べます。  
表の `FORMAT(quality_pct, 2)` は、良品率を小数点以下2桁の文字列に整えます。  
グラフには計算や目安線との比較ができるよう、数値の `quality_pct` を使います。

- [SQLの読み方](../../supplement/grafana-sql.md#2-sqlの読み方)
- [製造レポートのテーブル定義](../../supplement/mysql-table-design.md#1-実践4で使用するdaily_reports-のテーブル定義)
- [OEE（設備総合効率）の計算](./02_02-mysql-report.md#3-2-oeeの計算)

> 参考 [Grafana公式ドキュメント｜MySQLのクエリエディター](https://grafana.com/docs/grafana/latest/datasources/mysql/query-editor/)

### 3-2. データが表示されない場合

- `No data` が出る場合は、製造レポートの開始時刻が表示期間に入っているか、  
  SQLの `trainee_id` がNode-REDの `TRAINEE_ID` と一致するかを確認します。
- 時刻が9時間ずれる場合は、MySQL接続の `Session timezone` が `+00:00`、  
  ダッシュボードの表示が日本時間になっているかを確認します。
- 列が見つからないというエラーが出たら、接続先が `iot_db` か確認します。  
  `quality_pct` や `oee_pct` がない場合は、講師にテーブルの定義を確認してもらいます。
- コメントが見えない場合は、[コメントを保存する手順](./02_02-mysql-report.md#2-4-コメントを保存し一覧で更新を確かめる)で  
  製造レポート側の更新を確かめてから、Grafanaで `Refresh` を押します。

## 4. チャレンジ

### 4-1. 選んだ期間全体の良品率を表示する

レポートごとに生産数が違うと、各回の良品率を単純に平均しても、  
期間全体の良品率と一致するとは限りません。  
**良品数の合計 ÷ 総生産数の合計 × 100** を求め、  
1つの数値を大きく表示する `Stat` パネルを追加してみましょう。

1. **パネルを追加します。**  
   ダッシュボード右上の `Edit` で編集画面を開き、  
   一覧の下の `Add panel` を押します。

   > <a href="https://gyazo.com/2b8163f400d22fe90fb6ddbd6bb2d10e"><img src="https://i.gyazo.com/2b8163f400d22fe90fb6ddbd6bb2d10e.png" alt="一覧の下にあるAdd panelで集計値のパネルを追加する場所" width="450px"/></a>

2. **パネルのタイトルを設定します。**  
   `Title` に `期間全体の良品率` と入力し、`Edit visualization` を押します。

   > <a href="https://gyazo.com/18e60f9631e735ce2370807b8aa4ec92"><img src="https://i.gyazo.com/18e60f9631e735ce2370807b8aa4ec92.png" alt="期間全体の良品率を入力したTitleとEdit visualization" width="450px"/></a>

3. **期間全体の良品率を計算します。**  
   `Data source` で同じMySQLを選び、`Format` を `Table` にします。  
   `Code` に次のSQLを貼り付け、受講者番号を合わせて `Run query` を押します。

   ```sql
   SELECT ROUND(100.0 * SUM(good_count) / NULLIF(SUM(total_count), 0), 2) AS '期間全体の良品率'
   FROM daily_reports
   WHERE trainee_id = '01'
     AND submission_key LIKE 'hourly-%'
     AND good_count IS NOT NULL
     AND $__timeFilter(start_at)
   ```

   `SUM` で良品数と総生産数をそれぞれ合計します。  
   `NULLIF` は、総生産数が0のときにゼロで割るのを防ぎます。

   > <a href="https://gyazo.com/3b8c2086c293e73dde2c9c1ac7220795"><img src="https://i.gyazo.com/3b8c2086c293e73dde2c9c1ac7220795.png" alt="期間全体の良品率を求めるSQLの入力欄とRun query" width="450px"/></a>

4. **数値を1つ表示するパネルを選びます。**  
   `All visualizations` から `Stat` を選びます。

   > <a href="https://gyazo.com/caa04c58cd10ac6ab207432bdab9a133"><img src="https://i.gyazo.com/caa04c58cd10ac6ab207432bdab9a133.png" alt="All visualizationsからStatを選ぶ場所" width="450px"/></a>

5. **数値の色を固定します。**  
   `Color mode` を `None` にして、初期設定のしきい値で数値の色が変わらないようにします。

   > <a href="https://gyazo.com/60dd7152946f7d989bdbe64e626d22e1"><img src="https://i.gyazo.com/60dd7152946f7d989bdbe64e626d22e1.png" alt="Color modeでNoneを選択する場所" width="450px"/></a>

6. **良品率の単位と桁数をそろえます。**  
   `Standard options` の `Unit` を `Misc` → `Percent (0-100)` にし、  
   `Decimals` に `2` を入力します。  
   画面例では、22時19分の1件が99.01%、選択期間全体が99.80%です。  
   `Back` で戻り、ダッシュボードを `Save` で保存します。

   > <a href="https://gyazo.com/ec58121d1e1d4429fde894330ab988d3"><img src="https://i.gyazo.com/ec58121d1e1d4429fde894330ab988d3.png" alt="単位と小数点以下の桁数をそろえ、99.80%を表示したStatパネル" width="450px"/></a>

※ さらに集計内容を変えるときは、[生成AIに渡すプロンプトのMySQLの例](../../supplement/grafana-sql.md#1-生成aiに渡すプロンプト)を使って、  
「選んだ期間の総生産数と不良数をそれぞれ合計したい」と指定してみましょう。

## 5. まとめ

グラフで良品率が下がった時刻を見つけ、同じ時刻のレポートから  
実際に何個作り、何個が不良だったのかを読み取りました。  
製造レポートに残したコメントも、Grafanaの同じ行で確認できます。

温度と良品率が同じ時刻に下がっていても、それだけで原因は特定できません。  
ほかの回でも同じ変化が起きているか、2つのグラフを見比べてみましょう。

---

[**目次**](../readme.md) に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
