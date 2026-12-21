# 【補足資料】MySQLのテーブル定義と追加方法

## 1. 実践4で使用する`daily_reports` のテーブル定義

実践4のワークでは、MySQLの `iot_db` に講師が用意した `daily_reports` を使います。レポート1件につき1行を保存します。
会場では受講者ごとにMySQLのコンテナが分かれています。
今回は日本に限らない工場を想定して、時間に関するデータはUTCで保存しGrafanaの方で選択するようにしています。

| 列名 | MySQLの型 | 保存する内容 |
| --- | --- | --- |
| `id` | `BIGINT UNSIGNED` | ID。自動採番される主キー。 |
| `trainee_id` | `VARCHAR(16)` | 製造レポートを作った利用者を示す受講者番号。 |
| `start_at` | `DATETIME(3)` | 集計の開始時刻（UTC）。この時刻を含めます。年月日と時刻をミリ秒まで保存。 |
| `end_at` | `DATETIME(3)` | 集計の終了時刻（UTC）。終了時刻の直前までを集計します。 |
| `average_stock_quantity` | `DOUBLE`（`NULL` 可） | 期間内の在庫数の平均。期間内に在庫データがなければ `NULL`。 |
| `average_oven_temperature` | `DOUBLE`（`NULL` 可） | 期間内のオーブン温度の平均（℃）。 |
| `average_waste_rate` | `DOUBLE`（`NULL` 可） | 期間内の不良数 ÷ 総生産数 × 100。 |
| `planned_seconds`、`run_seconds` | `DOUBLE`（`NULL` 可） | 計画生産時間と実稼働時間（秒）。 |
| `ideal_cycle_seconds` | `DOUBLE`（`NULL` 可） | レポート作成時の理想サイクルタイム（秒／個）。 |
| `total_count`、`reject_count` | `BIGINT UNSIGNED`（`NULL` 可） | 総生産数と不良数。 |
| `good_count` | `BIGINT UNSIGNED`（生成列） | 総生産数から不良数を引いた良品数。 |
| `availability_pct`、`performance_pct`、`quality_pct`、`oee_pct` | `DOUBLE`（生成列） | 時間稼働率、性能稼働率、良品率、OEE。単位はパーセントで、99.8%は `99.8` として読み取れます。 |
| `comment` | `TEXT` | 受講者が書いたコメント。 |
| `submission_key` | `VARCHAR(64)` | レポートを自動保存するときに付ける識別子。 |
| `revision` | `INT UNSIGNED` | 更新の版番号。初期値は `1`。編集ごとに増やし、別画面からの上書きを防ぎます。 |
| `created_at` | `TIMESTAMP(3)` | レポートを最初に保存した日時。 |
| `updated_at` | `TIMESTAMP(3)` | レポートを最後に保存した日時。 |

生成列はMySQLが元の列から計算します。Node-REDとGrafanaは同じ列を読み取ります。

`trainee_id` と `submission_key` の組み合わせは一意です。同じレポートの再送による重複登録を防ぎます。`end_at` は `start_at` より後に設定します。

現在のテーブル定義は、`iot_db` に接続して次のSQLで確認できます。

```sql
SHOW CREATE TABLE daily_reports;
```

## 2. テーブルを追加する

Day2の制作では、チームで保存したい内容に合わせてテーブル名と列を決めます。ここでは、ケーキの注文と配送状況を1件ずつ記録する `cake_orders` を例にします。

### 2-1. SQLのサンプル

配布フローの `テーブル作成SQL` には、次のSQLが入っています。 [MySQLのCREATE TABLE](https://dev.mysql.com/doc/refman/8.4/en/create-table.html)

```sql
CREATE TABLE IF NOT EXISTS cake_orders (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  status VARCHAR(30) NOT NULL,
  recorded_at TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)
) DEFAULT CHARACTER SET utf8mb4;
```
上記のSQLを実行した場合にできる、テーブルのイメージ▼


| `id` | `name` | `status` | `recorded_at` |
| --- | --- | --- | --- |
| 1 | ショートケーキ | 注文受付 | 2026-12-13 01:00:00.000 |
| 2 | チョコレートケーキ | 配達中 | 2026-12-13 01:05:00.000 |

※上記のSQLを実行しただけでは行は空で、この表は単なるイメージです。


### 2-2. 生成AIにSQLを書いてもらう

次のプロンプトをコピーし、角括弧の中を任意のテーブル名と項目に置き換えます。
項目名と一緒に何を入れたいかを書くと、型を選びやすくなります。

```text
MySQL 8.4で、Day2の制作に使うテーブルを追加します。

テーブル名
［cake_orders］

保存したい項目と内容
- ［商品名（列名 name）。例はショートケーキ、チョコレートケーキ］
- ［注文の状態（列名 status）。例は注文受付、配達中、配達済み］
- ［記録日時（列名 recorded_at）。保存した時刻を自動で入れたい］

この項目に合う列名と型を考え、CREATE TABLE IF NOT EXISTS のSQL文を1つ、SQLコードブロックで出してください。
テーブル名と列名は半角英数字とアンダースコアを使ってください。
行を識別するために、自動採番の id を主キーにしてください。
```

### 2-3. Node-REDでテーブルを作成・確認する

1. [テーブル作成用の配布フロー（0905.flow.json）](../day1/flows/0905.flow.json) を読み込み、`0905 Day2 テーブル作成` タブを開きます。
2. `MySQLで実行` を開きます。`Database` で[0702で使った自分のMySQL接続](../day1/lesson5/02_01-mysql-data.md#2-3-集計結果をmysqlに保存する)を選びます。接続先一覧で自分のホスト、ポート、DB名を照合し、`完了` を押します。
3. 新しいテーブルを作る場合は、`テーブル作成SQL` を開きます。生成AIが出したSQLのテーブル名と列名を確認し、コードブロック内の `CREATE TABLE IF NOT EXISTS` 文をテンプレート欄に貼り付けます。`完了` を押します。
4. テーブル名を変更した場合は、`テーブルの列を確認` を開き、`msg.topic` の `SHOW COLUMNS FROM cake_orders;` にある `cake_orders` をその名前に置き換えます。`完了` を押します。
5. `デプロイ` を押します。
6. `テーブルを作成` の左端にある四角いボタンを押します。デバッグサイドバーの `実行結果・エラー` で結果を確認します。
7. `テーブルの列を確認` の左端にある四角いボタンを押します。デバッグの `msg.payload` に、列名（`Field`）と型（`Type`）が並びます。 [MySQLのSHOW COLUMNS](https://dev.mysql.com/doc/refman/8.4/en/show-columns.html)

このページの内容は以上です。

---

[**目次**](../readme.md) に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
