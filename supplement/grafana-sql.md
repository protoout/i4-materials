# 【補足資料】Grafanaで使うSQLを生成AIに書かせてみよう

Grafanaで使用するSQLを生成AIに書かせるための参考資料です。

## 1. 生成AIに渡すプロンプト

使うデータベースに合ったプロンプトをコピーし、角括弧の中を見たいデータに  
合わせて書き換えます。テーブル名や列名は、それぞれのテーブル定義で確認できます。

### 1-1. InfluxDB用のサンプル

例では、`sensor_data` に保存した疑似温度を折れ線で表示します。  
[InfluxDBのテーブル定義](./influxdb-table.md)

```text
Grafanaで保存済みのデータを表示するためのSQLを書いてください。

使うデータベース
［InfluxDB 3 CoreのSQL］

使うテーブルと列
［sensor_data。timeは記録時刻、temperatureは温度、trainee_idは受講者番号、
sensor_idは測定項目、sourceはデータの出どころ］

見たいものと条件
［受講者01の疑似温度を折れ線で見たい。
trainee_idは01、sensor_idはtemperature、sourceはsynthetic］

指定したテーブルと列を使い、GrafanaのCode欄に貼れるSELECT文を1本、SQLコードブロックで出してください。
Grafanaで選んだ期間を反映するときは、記録時刻の列に $__timeFilter(時刻列名) を使ってください。
折れ線グラフの場合は、時刻と表示する値を返し、時刻の古い順に並べてください。
```

### 1-2. MySQL用のサンプル

例では、`daily_reports` に保存した製造レポートから、  
良品率の推移を折れ線で表示します。[MySQLのテーブル定義](./mysql-table-design.md)

```text
Grafanaで保存済みのデータを表示するためのSQLを書いてください。

使うデータベース
［MySQL］

使うテーブルと列
［daily_reports。start_atは集計の開始時刻、quality_pctは良品率（%）、
trainee_idは受講者番号、submission_keyはレポートの識別子］

見たいものと条件
［受講者01が自動発行したレポートの良品率を折れ線で見たい。
trainee_idは'01'、submission_keyは'hourly-'で始まるもの、
quality_pctに値が入っている行を選ぶ］

指定したテーブルと列を使い、GrafanaのCode欄に貼れるSELECT文を1本、SQLコードブロックで出してください。
Grafanaで選んだ期間を反映するため、WHERE句で $__timeFilter(start_at) を使ってください。
start_atをtimeという列名で良品率と一緒に返し、開始時刻の古い順に並べてください。
```

## 2. SQLの読み方

次の例は、受講者 `01` の疑似温度を時刻順に取得するSQLです。

```sql
SELECT
  time,
  temperature
FROM sensor_data
WHERE
  $__timeFilter(time)
  AND trainee_id = '01'
  AND sensor_id = 'temperature'
  AND source = 'synthetic'
ORDER BY time ASC;
```

| SQL | 指定する内容 |
| --- | --- |
| `SELECT time, temperature` | 表示する列 |
| `FROM sensor_data` | 読むテーブル |
| `WHERE sensor_id = 'temperature'` | 行を絞り込む条件。この例では受講者番号、測定項目、データの出どころを指定。 |
| `$__timeFilter(time)` | Grafanaの `Time range` で選んだ期間に `time` が入る行に絞る条件。 |
| `ORDER BY time ASC` | 並べる順番。ASCは古い順、DESCは新しい順 |

> 参考 [InfluxDB 3 CoreのSQLリファレンス](https://docs.influxdata.com/influxdb3/core/reference/sql/)、[MySQLのSELECT文](https://dev.mysql.com/doc/refman/8.4/en/select.html)、[Grafanaで開始・終了日時を指定する](https://grafana.com/docs/grafana/latest/visualizations/dashboards/use-dashboards/#absolute-time-range)

このページの内容は以上です。

---

[**目次**](../readme.md) に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
