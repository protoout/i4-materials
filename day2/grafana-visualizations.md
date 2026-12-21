# Grafanaでできる色々な見せ方・グラフの種類

Grafanaでは、ダッシュボード上の表示枠（パネル）ごとに、同じデータでもいろいろな見せ方で可視化できます。
画面を使う人が「何を知りたいか」を決めてから、「どのようにすれば見やすいか」考えながらパネルを選びましょう。

画面例は、Grafana 13.3.2で模擬データを表示したものです。

## Grafana Labsの公式動画

<a href="https://www.youtube.com/watch?v=JwF6FgeotaU"><img src="https://i.ytimg.com/vi/JwF6FgeotaU/hqdefault.jpg" alt="Grafana Labs公式動画 Most commonly used visualizations in Grafana をYouTubeで見る" width="450px"/></a>

[Grafana Labs公式動画「Most commonly used visualizations in Grafana」](https://www.youtube.com/watch?v=JwF6FgeotaU)（英語）

## 知りたいことから選ぶ

| 知りたいこと | まず試すパネル |
| --- | --- |
| 測定値がいつ、どのくらい変わったか | [Time series](#time-series時系列グラフ) |
| ライン別や製品別の数を比べたい | [Bar chart](#bar-chart棒グラフ) |
| 全体の中でどれくらいの割合か | [Pie chart](#pie-chart円グラフ) |
| 現在の値と上限の間にどれくらい余裕があるか | [Gauge](#gaugeゲージ) |
| 設備の状態がいつ切り替わり、何分続いたか | [State timeline](#state-timeline状態のタイムライン) |
| 最新値や合計値を大きく見せたい | [Stat](#stat大きな数値) |
| 個別の記録や理由を確認したい | [Table](#table表) |

パネルの編集画面で可視化の種類を選びます。グラフに必要なデータは表示によって異なります。たとえば `Time series` には時刻と数値、`Bar chart` で設備を比べるときは設備名と数値を用意します。

[Grafana公式の可視化一覧](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/)

## Time series（時系列グラフ）

> <a href="https://gyazo.com/e36d248ad8f3f0abd3e70410448bea1c"><img src="https://i.gyazo.com/e36d248ad8f3f0abd3e70410448bea1c.png" alt="オーブン温度が時刻に沿って上がる折れ線" width="550px"/></a>

時刻を横軸にして、測定値を線・点・棒で表示します。

**向いている場面**

オーブン温度がいつ上がり始め、設定温度付近で安定したかを追う。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/time-series/)

## Bar chart（棒グラフ）

> <a href="https://gyazo.com/18c701469d423ed398e43917dcb3eaed"><img src="https://i.gyazo.com/18c701469d423ed398e43917dcb3eaed.png" alt="ライン別の完成数と再検品数の棒グラフ" width="550px"/></a>

ライン名や製品名などの区分ごとに、値の大きさを棒の長さで比べます。

**向いている場面**

同じ時間帯にラインA・B・Cで作った個数や、設備別の停止回数を比べる。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/bar-chart/)

## Pie chart（円グラフ）

> <a href="https://gyazo.com/ff40165025e30c2bdf6214e93da6d0f9"><img src="https://i.gyazo.com/ff40165025e30c2bdf6214e93da6d0f9.png" alt="合格・再検品・不合格の割合を示す円グラフ" width="550px"/></a>

全体を円として、内訳を面積の割合で示します。区分を足すと全体になるデータに使います。

**向いている場面**

今日の検品結果を、合格・再検品・不合格の割合で見せる。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/pie-chart/)

## Gauge（ゲージ）

> <a href="https://gyazo.com/a23ca98b82109516ee7389fe39977b36"><img src="https://i.gyazo.com/a23ca98b82109516ee7389fe39977b36.png" alt="バッファ在庫の容量に対する現在位置を示すゲージ" width="550px"/></a>

最小値と最大値の間で、計算した値や最新値がどの位置にあるかをメーターで表示します。

**向いている場面**

容量100個のバッファに現在いくつ入っているか、上限までの余裕を見せる。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/gauge/)

## Stat（大きな数値）

> <a href="https://gyazo.com/9c1665ee369f2c8b6e1459440a59653a"><img src="https://i.gyazo.com/9c1665ee369f2c8b6e1459440a59653a.png" alt="今日の完成個数を大きく表示するパネル" width="550px"/></a>

最新値、合計、平均など、注目してほしい結果を大きく表示します。

**向いている場面**

今日の完成個数や検品の合格率など、画面を開いて最初に見たい数字を示す。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/stat/)

## State timeline（状態のタイムライン）

> <a href="https://gyazo.com/aa7f88abc0f3d332228ff68b191a06f4"><img src="https://i.gyazo.com/aa7f88abc0f3d332228ff68b191a06f4.png" alt="コンベアなどの状態を同じ時間軸に並べた色帯" width="550px"/></a>

稼働・停止・待機などの状態を、続いた時間に応じた長さの色帯で表示します。

**向いている場面**

コンベア・ハンド・回転台を同じ時刻で見比べ、どの設備が先に止まり、どれだけ止まったかを調べる。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/state-timeline/)

## Status history（状態の履歴）

> <a href="https://gyazo.com/1c0bc615810b04cf18e7782e81929565"><img src="https://i.gyazo.com/1c0bc615810b04cf18e7782e81929565.png" alt="各時点の点検結果を区切ったセルの並び" width="550px"/></a>

同じ状態が続く区間も、観測した時点ごとに色付きのセルで表示します。画面例では、青が待機、緑が稼働、赤が停止です。

**向いている場面**

5分に1回の点検で各設備が正常だったか、点検ごとの結果を見返す。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/status-history/)

## Histogram（ヒストグラム）

> <a href="https://gyazo.com/8faa02ee7913d3ed8f217b6e22c2a5cb"><img src="https://i.gyazo.com/8faa02ee7913d3ed8f217b6e22c2a5cb.png" alt="搬送時間の範囲ごとに回数を集計した棒" width="550px"/></a>

測定値を一定の幅で区切り、各範囲に入った件数を棒で表示します。

**向いている場面**

1個あたりの搬送時間がどの範囲に集中しているか、極端に時間がかかった回があるかを見る。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/histogram/)

## Heatmap（ヒートマップ）

> <a href="https://gyazo.com/dd736e1da76fc97e995ecb568d1566af"><img src="https://i.gyazo.com/dd736e1da76fc97e995ecb568d1566af.png" alt="搬送時間の分布が時間とともに変わるヒートマップ" width="550px"/></a>

値の分布を時刻に沿って並べ、各範囲に入った件数などを色で表示します。画面例では、色が明るいほど件数が多くなります。

**向いている場面**

搬送時間のばらつきが特定の時間帯に大きくなるかを見る。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/heatmap/)

## Candlestick（ローソク足）

> <a href="https://gyazo.com/2392c7e42bc52b4ae715dac2c991e086"><img src="https://i.gyazo.com/2392c7e42bc52b4ae715dac2c991e086.png" alt="各時間区間の開始・終了・最小・最大温度を示すローソク足" width="550px"/></a>

各時間区間の開始値・最大値・最小値・終了値を、胴体と上下の線で表示します。

**向いている場面**

価格の変動を見るのが典型的な用途。設備データでは、1時間ごとの開始・終了時の温度と、その間の幅をまとめたいときに使える。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/candlestick/)

## Trend（順番に沿った変化）

> <a href="https://gyazo.com/ebb833cdb3e9da9ca8c18e94a708f9e1"><img src="https://i.gyazo.com/ebb833cdb3e9da9ca8c18e94a708f9e1.png" alt="運転回数に沿って搬送時間を並べたグラフ" width="550px"/></a>

測定の連番など、増加する数値を横軸にして、測定値の変化を表示します。

**向いている場面**

連続試運転で、1回目から何回目まで搬送時間が長くなったかを追う。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/trend/)

## XY chart（散布図など）

> <a href="https://gyazo.com/006d5752b8645e82eff2466c1139ee7a"><img src="https://i.gyazo.com/006d5752b8645e82eff2466c1139ee7a.png" alt="コンベア速度と搬送時間の関係を示す散布図" width="550px"/></a>

2つの数値を横軸と縦軸に設定し、測定ごとの組み合わせを点などで表示します。

**向いている場面**

コンベアの速度と搬送時間を同じ回の測定値で組にし、速度が上がると搬送時間が短くなるかを見る。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/xy-chart/)

## Bar gauge（棒状のゲージ）

> <a href="https://gyazo.com/ccab14469d727587e5b459e0ff177b00"><img src="https://i.gyazo.com/ccab14469d727587e5b459e0ff177b00.png" alt="ライン別の生産目標達成率を並べたゲージ" width="550px"/></a>

各値が決めた範囲のどこにあるかを、横または縦のゲージで並べます。

**向いている場面**

設備ごとの日次目標に対する達成率を、0〜100%のゲージで見比べる。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/bar-gauge/)

## Table（表）

> <a href="https://gyazo.com/871efe0ff16104289592d4fdf4bfd180"><img src="https://i.gyazo.com/871efe0ff16104289592d4fdf4bfd180.png" alt="時刻・設備・判定・理由を行で並べた表" width="550px"/></a>

複数の項目を行と列で並べ、個別の値を確認できます。

**向いている場面**

検品の時刻・設備・判定・理由を1行ずつ見て、どの回で不合格が出たかを調べる。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/table/)

## Logs（ログ）

> <a href="https://gyazo.com/9f5cfd1b0986670e05c48f0c7d05bca5"><img src="https://i.gyazo.com/9f5cfd1b0986670e05c48f0c7d05bca5.png" alt="時刻と重要度の付いたサンプルログ" width="550px"/></a>

機器やソフトウェアが記録した時刻付きのメッセージを並べます。

**向いている場面**

異常が起きる直前に、停止、通信エラー、再接続がどの順に記録されたかを読む。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/logs/)

## Node graph（つながりの図）

> <a href="https://gyazo.com/a7542a356bdc9a54138365680805e07a"><img src="https://i.gyazo.com/a7542a356bdc9a54138365680805e07a.png" alt="PLCやセンサーから表示までの接続関係を示す図" width="550px"/></a>

設備やシステムを点、関係を線で表示します。表示には、点の名前と、どの点からどの点へつながるかのデータが必要です。

**向いている場面**

各設備のデータが中継役を経てどのデータベースに届くかを、つながりから把握する。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/node-graph/)

## Traces（処理の経路と所要時間）

> <a href="https://gyazo.com/e7c4191e388062d77d13d6a7466595a1"><img src="https://i.gyazo.com/e7c4191e388062d77d13d6a7466595a1.png" alt="一つの処理の中で各ステップが占める時間を並べた図" width="550px"/></a>

一つの要求が複数の処理を通った記録を、処理ごとの開始時刻と所要時間で表示します。この記録をトレースと呼びます。

**向いている場面**

画像検品の1回の処理で、画像取得・判定・結果保存のどこに時間がかかったかを、トレースが取得できる環境で比べる。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/traces/)

## Flame graph（処理の負荷を示す図）

> <a href="https://gyazo.com/23554b2936109fceff97b49cd8d1e9d4"><img src="https://i.gyazo.com/23554b2936109fceff97b49cd8d1e9d4.png" alt="処理ごとの負荷を帯の幅と階層で示したフレームグラフ" width="550px"/></a>

プログラムのどの処理が CPU 時間などを多く使ったかを、呼び出しの階層と帯の幅で示します。

**向いている場面**

画像判定サービスが遅いとき、画像の読み込みや前処理など、負荷の大きい処理を絞り込む。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/flame-graph/)

## Canvas（自由に配置する画面）

> <a href="https://gyazo.com/b3ef990148c8a1827dbec089f745af11"><img src="https://i.gyazo.com/b3ef990148c8a1827dbec089f745af11.png" alt="工程の配置に合わせて図形と状態表示を並べた画面" width="550px"/></a>

図形や文字、値を表示する部品を、パネルの中で任意の位置に置けます。

**向いている場面**

設備の配置図に合わせてセンサー値を並べ、どの場所の温度や状態なのかを一目で分かるようにする。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/canvas/)

## Geomap（地図）

> <a href="https://gyazo.com/d4f3d726f4965d7c9a7ac025c591c73a"><img src="https://i.gyazo.com/d4f3d726f4965d7c9a7ac025c591c73a.png" alt="複数の模擬拠点を地図上に示すパネル" width="550px"/></a>

緯度・経度などを使い、場所ごとの値を地図に表示します。

**向いている場面**

離れた工場の稼働状況を、拠点の場所と一緒に見渡す。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/geomap/)

## Dashboard list（ダッシュボード一覧）

> <a href="https://gyazo.com/755f0e5cccf98dcbb9581144a6af2583"><img src="https://i.gyazo.com/755f0e5cccf98dcbb9581144a6af2583.png" alt="関連ダッシュボードへのリンクの一覧" width="550px"/></a>

条件に合うダッシュボードへのリンクを一覧にします。

**向いている場面**

全体の監視画面から、設備ごとの詳しい画面を開けるようにする。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/dashboard-list/)

## Alert list（アラート一覧）

> <a href="https://gyazo.com/716ea2ded2eca76245dbf3ecaf5d71ca"><img src="https://i.gyazo.com/716ea2ded2eca76245dbf3ecaf5d71ca.png" alt="アラート一覧の表示領域" width="550px"/></a>

Grafanaで設定したアラートのルールや状態を一覧で表示します。画面例では、表示条件に合うアラートがない状態です。

**向いている場面**

どの設備に確認が必要なアラートが出ているかを、Grafanaの画面で確認する。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/alert-list/)

## Annotations list（注釈一覧）

> <a href="https://gyazo.com/ca9e02696603a94f7e13e7924fb01e6f"><img src="https://i.gyazo.com/ca9e02696603a94f7e13e7924fb01e6f.png" alt="設備の作業時刻とメモを並べた注釈一覧" width="550px"/></a>

ダッシュボードに記録した時刻付きメモを一覧にします。

**向いている場面**

部品交換や設定温度変更の時刻を確認し、グラフが変化した理由を追う手がかりにする。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/annotations/)

## Text（説明・リンク）

> <a href="https://gyazo.com/44fd5f8c9655efc3c6ed7e749473c644"><img src="https://i.gyazo.com/44fd5f8c9655efc3c6ed7e749473c644.png" alt="監視画面の見方を案内するテキストパネル" width="550px"/></a>

文章やリンクなどを、グラフのそばに配置できます。

**向いている場面**

ダッシュボードの読み方、確認すべき範囲、警報時の対応手順へのリンクを表示する。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/text/)

## News（更新情報）

> <a href="https://gyazo.com/761e3a06b2313ec46d8bd031879c09d9"><img src="https://i.gyazo.com/761e3a06b2313ec46d8bd031879c09d9.png" alt="更新記事の見出しを並べたニュースパネル" width="550px"/></a>

RSSという配信形式を使って、外部や社内の更新記事を表示します。

**向いている場面**

設備メンテナンスのお知らせがRSSで配信されているときに、監視画面でも更新を確認する。

[Grafana公式の設定手順](https://grafana.com/docs/grafana/latest/visualizations/panels-visualizations/visualizations/news/)

[Day 2の参考資料一覧](./references.md) に戻る
