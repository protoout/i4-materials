# 【補足資料】GrafanaのGaugeの設定

`Gauge` は、最新の在庫数や温度などを、決めた範囲のどのあたりにあるかと一緒に示すパネルです。パネル右上のメニューで `Edit` を選び、右側の設定欄を開きます。項目名はGrafana 13.3.2の画面に合わせています。 [Grafana公式のGauge資料](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/gauge/)

## 1. どの数値を表示するか

クエリから数値の列を取得し、`Value options` でGaugeに表示する値を選びます。

| 項目 | 設定できること |
| --- | --- |
| `Show` | `Calculate` は系列や数値列ごとに1つの値を出します。`All values` は行ごとの値を並べます。 |
| `Calculation` | `Calculate` を選んだときの計算方法です。最新の欠損していない値なら `Last (not null)`（画面上の `Last *`）、平均なら `Mean` を使います。最新値を表示するときは、クエリでデータを古い順に並べます。 |
| `Limit` | `All values` で使う行数の上限です。初期値は25、最大は5,000です。 |
| `Fields` | Gaugeに表示する列や系列を選びます。時刻、在庫数、温度を取得した場合に、在庫数だけを表示できます。 |

計算方法は [Grafana公式のCalculation types](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/query-transform-data/calculation-types/) で確認できます。

## 2. Gaugeの形と見せ方を変える

`Panel styles` は、形や色などをまとめて設定するプリセットです。基本形の `Standard`、バーを区切る `Segmented`、色を滑らかに変える `Gradient`、円形の `Circle` から選べます。`This preset will modify thresholds` と表示されるプリセットを使うと、しきい値の設定も変わります。

| `Gauge` の項目 | 設定できること |
| --- | --- |
| `Style` | `Circle` は円形で上から時計回りに、`Arc` は弧の左から右にバーを塗ります。 |
| `Orientation` | 複数のGaugeの並び方です。`Auto` は空きに合わせて並べ、`Horizontal` は上から下、`Vertical` は左から右に並べます。 |
| `Gauge size` | `Orientation` を `Horizontal` または `Vertical` にすると表示されます。`Auto` でサイズを自動調整し、`Manual` で下限を指定します。 |
| `Min width` | `Vertical` と `Manual` を選んだときの最小幅です。並びきらない場合は横にスクロールできます。 |
| `Min height` | `Horizontal` と `Manual` を選んだときの最小高さです。並びきらない場合は縦にスクロールできます。 |
| `Bar width factor` | 円や弧のバーの太さです。0.1〜1の範囲で、大きいほど太く表示されます。 |
| `Segments` | バーを何等分するかを1〜100で設定します。分割したときは区画単位で塗られます。 |
| `Bar Style` | `Segments` が1のとき、バーの端を `Flat`（平ら）か `Rounded`（丸い）にできます。 |
| `Segment spacing` | `Segments` が2以上のとき、区画の隙間を0〜1で調整します。 |
| `Endpoint marker` | `Rounded` のときにバーの終点を強調できます。`Point` は点、`Glow` はダークモードで光、`None` はマーカーを省きます。 |
| `Text mode` | `Auto` で自動選択します。`Value and name`、`Value`、`Name`、`None` で、中央に値と系列名の両方、片方、または文字を省いた表示を選べます。 |
| `Neutral value` | バーが伸び始める基準値です。空欄のときは `Min` が基準です。たとえば値の範囲が −20〜20 で増減の向きを見たいときは、`0` を入れると0から実際の値までが塗られます。 |
| `Show sparkline` | Gaugeの内側に小さな折れ線を表示します。時刻付きの値が複数あると、代表値と一緒に直近の変化を見られます。 |
| `Show thresholds` | 実際の値を示すバーの外側に、しきい値の色帯を表示します。色帯の境目は `Thresholds` で設定します。 |
| `Show labels` | Gaugeの外側にしきい値と基準値の数字を表示します。 |
| `Effects → Gradient` | 値に応じて色が変わる配色で、色の移り変わりを滑らかにします。 |
| `Effects → Bar glow` | バーの周りに光を表示します。 |
| `Effects → Center glow` | 現在値の色をGaugeの内側にも薄く表示します。 |

> <img src="https://i.gyazo.com/20363b7f7ecff9aeb6802aece9011d93.jpg" alt="GaugeのNeutral value、Show sparkline、Show thresholds、Show labelsの設定欄" width="320px"/>

`Text size` の `Title` はGauge内の名前、`Value` は数値の文字サイズです。どちらも1〜200で指定できます。 [Grafana公式のGauge表示オプション](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/gauge/#gauge-options)

## 3. 単位・範囲・色を決める

| `Standard options` の項目 | 設定できること |
| --- | --- |
| `Unit` | 値に表示する単位です。温度の `Celsius (°C)` や割合の `Percent (0-100)` などを選びます。元の値が0〜1の割合なら `Percent (0.0-1.0)` が使えます。 |
| `Min` / `Max` | Gaugeの表示範囲の下限と上限です。空欄では取得した値から算出します。異なる時間範囲の表示を比較するときは、在庫なら `0` と `60` のように固定できます。 |
| `Field min/max` | `Min` と `Max` を自動計算するとき、列や系列ごとに別の範囲を使います。 |
| `Decimals` | 表示する小数点以下の桁数です。0〜15で指定できます。 |
| `Display name` | 列名や系列名を、画面上で「在庫数」などの名前に変えます。 |
| `Color scheme` | Gaugeの配色です。しきい値に合わせる場合は `From thresholds (by value)`、固定色にする場合は `Single color` を選びます。グラデーションなど、値に応じた配色も選べます。 |
| `No value` | 値が欠けているときに表示する文字です。初期値は `-` です。 |

単位や桁数の変更は表示に反映されます。温度データには、保存されている値の単位に合わせて設定します。 [Grafana公式のStandard options](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-standard-options/)

## 4. しきい値で状態を読み取る

| `Thresholds` の項目 | 設定できること |
| --- | --- |
| `Add threshold` | 新しい境目を追加します。各行の数値欄に境目を入力し、左の色ボタンで、その値以上の範囲に使う色を指定します。追加した境目は各行の削除ボタンで取り除けます。 |
| `Base` | 一番小さいしきい値に達していない範囲の色です。色ボタンから変更できます。 |
| `Thresholds mode → Absolute` | 値と同じ単位で境目を指定します。たとえば在庫数の `10` は10個です。 |
| `Thresholds mode → Percentage` | `Min` から `Max` までの何％の位置に境目を置くかを指定します。たとえば `Min = 20`、`Max = 60` のとき、`50` は値の40に当たります。 |

在庫が10個未満で赤、10個以上30個未満で黄、30個以上で緑と表示するには、`Absolute` にして `Base` を赤、`10` を黄、`30` を緑にします。`Color scheme` を `From thresholds (by value)` にすると現在値が該当する色になります。`Show thresholds` をオンにすると、外側に全範囲の色帯も出ます。 [Grafana公式のThresholds](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-thresholds/)

## 5. 名前・リンク・表示条件を設定する

| `Panel options` の項目 | 設定できること |
| --- | --- |
| `Title` | パネル上部の名前です。`Text size → Title` が変えるのは、Gauge内の名前の大きさです。 |
| `Description` / `Use as subtitle` | パネル左上の情報アイコンに表示する説明を書きます。`Use as subtitle` をオンにすると、パネル名の下に常に表示します。 |
| `Transparent background` | パネルの背景を透過させます。 |
| `Panel links` | パネルの見出しから、関連ダッシュボードや資料へ飛ぶリンクを `Add link` で追加します。 |
| `Repeat options` | `Repeat by variable` にダッシュボード変数を指定し、選択された値ごとにパネルを複製します。個別に配置するレイアウトでは、`Repeat direction` で並べる向き、`Max per row` で1行に並べる上限を設定できます。 |
| `Show / hide rules` | 自動配置のレイアウトで、`Panel visibility` の `Show` / `Hide` と `Add rule` でパネルの表示条件を設定します。クエリ結果の有無、変数の値、表示期間の長さを条件にできます。条件が複数あれば `Match all` / `Match any` を選べます。 |

各項目の操作手順は [Grafana公式のPanel options](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-panel-options/) で確認できます。

## 6. 値ごとのリンク・表示名・設定を追加する

| 項目 | 設定できること |
| --- | --- |
| `Data links and actions → Data links` | Gaugeをクリックしたときに開くリンクを作ります。`Title` と `URL` を設定し、必要なら `Open in a new tab` をオンにします。1件なら直接開き、複数ならリンクの一覧が出ます。 |
| `Value mappings` | 値の表示を文字や色に置き換えます。`Value` は特定の値、`Range` は数値の範囲、`Regex` は正規表現に合う値、`Special` は欠損値などが対象です。たとえば `0` を「在庫なし」にできます。 |
| `Add field override` | 対象の列・系列を名前、名前の正規表現、型、クエリ、値の条件などから選び、そこだけに単位や色、表示名などを設定します。在庫数を整数、温度を小数1桁で表示するときに使えます。 |

右側の `Search options` で項目名を探せます。`Show only overrides` を使うと、設定したフィールドの上書きだけを表示できます。 [Grafana公式のData links](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-data-links/)・[Value mappings](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-value-mappings/)・[Field overrides](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/configure-overrides/)

このページの内容は以上です。

---

[**目次**](../readme.md) に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
