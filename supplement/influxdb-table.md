# 【補足資料】InfluxDBのテーブル定義

## 1. データモデル

InfluxDB 3 Coreでは、1回の測定などの記録を**ポイント**と呼びます。
テーブルで見ると、1ポイントが1行になり、時刻・タグ・フィールドが列として並びます。 [InfluxDB 3 Coreのデータモデル](https://docs.influxdata.com/influxdb3/core/get-started/)

| 要素 | 何を表すか | 今回の例 |
| --- | --- | --- |
| テーブル（measurement） | データを保存するテーブルの名前。Node-REDでは `msg.measurement` で指定するようにしています。 | `sensor_data` |
| タグ | 記録を見分けるための文字列。 | 受講者番号、センサーIDなど |
| フィールド | 測った値や判定結果など、記録するもの。 | 温度、設備の状態、画像判定の結果 |
| タイムスタンプ | いつの記録かを表す日時。InfluxDBの標準列 `time` に保存されます。 | 温度を記録した日時 |

InfluxDB 2でいう `measurement` は、InfluxDB 3 Coreではテーブルに相当します。Node-REDの設定には `Measurement` の名前が残っています。[InfluxDB 3 Coreのラインプロトコル](https://docs.influxdata.com/influxdb3/core/reference/line-protocol/#table)

## 2. `sensor_data` のテーブル定義

InfluxDBのデータベース名は、会場の共有環境もローカルPCも **`iot_training`** です。Node-REDとGrafanaでは、使う環境に合わせて同じInfluxDBのホストとデータベースを指定します。
タグとフィールドの列名は、今回の研修で扱うデータに合わせて定義しています。 [InfluxDBの列と型の例](https://docs.influxdata.com/influxdb3/core/query-data/sql/explore-schema/#list-columns-in-a-table)

型欄には、ローカル環境の `iot_training.sensor_data` で確認した列型を記載します。

| 列名 | 区分 | 型 | 補足 |
| --- | --- | --- | --- |
| `time` | 時刻（標準列） | `Timestamp(ns)` | 記録時刻。今回は日本に限らない工場を想定してUTCにしています。 |
| `trainee_id` | タグ | 文字列（`Dictionary(Int32, Utf8)`） | 受講者番号。会場ではInfluxDBを共有するため、誰が書き込んだデータかをこの番号で区別します。例は `01`、`03`。先頭の `0` を含めます。 |
| `sensor_id` | タグ | 文字列（`Dictionary(Int32, Utf8)`） | 測定項目や信号を見分ける名前。例は `temperature`、`stock_quantity`、OPC UAのNodeId。 |
| `source` | タグ | 文字列（`Dictionary(Int32, Utf8)`） | データの出どころ。例は `synthetic`（疑似データ）、`opcua-direct`（OPC UAで直接取得した信号）。 |
| `temperature` | フィールド | 64ビット浮動小数点数（`Float64`） | 0303の温度（℃）。 |
| `value` | フィールド | 64ビット浮動小数点数（`Float64`） | 設備の状態（`0`／`1`）、製造レポート用の測定値、画像判定の数値。 |
| `label` | フィールド | 文字列（`Utf8`） | 画像判定の結果 |

## 3. 実習ごとに保存するデータ

| 実習データ | `source` | `sensor_id` | 値を保存するフィールド |
| --- | --- | --- | --- |
| [0303で使用したダミーの温度](../day1/lesson2/02_02-influxdb.md) | `synthetic` | `temperature` | `temperature` |
| [0402で使用したOPC UAの実機信号](../day1/lesson3/02_03-opcua-signals.md) | `opcua-direct` | 取得したNodeId（例 `ns=2;s=X00`） | `value` |
| 0403で使用した工程の練習用データ | `practice-plc` | `conveyor_running`、`hand_active`、`turntable_active` | `value` |
| 0603で使用した画像判定結果 | `image`。APIなしのサンプルは `image-sample` | `image-decision` | `value` と `label` |
| [0702の製造レポート用の疑似データ](../day1/lesson5/02_01-mysql-data.md#3-1-influxdbに保存する測定データ) | `hourly-synthetic` | `stock_quantity`、`oven_temperature`、`waste_rate`、`run_seconds`、`production_count`、`reject_count` | `value` |

> [!TIP]
> - 最初の書き込みで `sensor_data` が作成されます。
> - フィールドの列は、その項目を初めて書き込んだときに追加されます。
> - `label` が追加されたあとも、温度だけを記録した行の `label` は `NULL` になります。 [InfluxDBのテーブルと列の作成](https://docs.influxdata.com/influxdb3/core/admin/tables/create/)

このページの内容は以上です。

---

[**目次**](../readme.md) に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
