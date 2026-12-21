# OPC UAで設備の信号を取得しよう（1/2）

## 1. このハンズオンでつくるもの

実習機をクリスマスケーキ工場のラインに見立てます。  
Node-REDでコンベア左側の搬送物を検知する信号（`X0B`）を取得し、InfluxDBに保存します。

> <a href="https://gyazo.com/713117e080fa9a992d1b3ffb748f6225"><img src="https://i.gyazo.com/713117e080fa9a992d1b3ffb748f6225.png" alt="このハンズオンで作る、コンベア左側の搬送物検知のタイムライン" width="450px"/></a>


## 2. ハンズオン　「OPC UAで設備の信号を取得しよう」

### 2-1. 実習機から受け取れる信号の項目を「Browse」で確認しよう

**OPC UA**は、設備とソフトウェアがデータをやり取りするための規格です。  
データを公開する側を**サーバー**、接続してデータを受け取る側を**クライアント**と呼びます。  
ここでは実習機のOPC UAサーバーに、Node-REDから接続します。

**Browse** は、指定した項目から直接たどれる項目を一覧で取得する操作です。  
項目を指定する識別子を **NodeId** と呼びます。  
まず、設備のデータを探す入口となる `Objects`（NodeId  
`ns=0;i=85`）をBrowseしてみましょう。

#### 2-1-1. OPC UAノードを追加する

1. Node-REDの右上にある三本線（☰）のボタンをクリックします。  
   表示されたメニューから `パレットの管理` を選びます。
   > <img src="https://i.gyazo.com/798e2bf4cf821df9a4c4b875ac3c1212.png" alt="Node-REDの右上のメニューを開き、パレットの管理を選ぶ位置" width="450px"/>
2. パレットの管理画面で `ノードを追加` タブを開きます。
   > <img src="https://i.gyazo.com/1564f4298b3bde5b883867785a1bcf40.png" alt="パレットの管理画面のノードを追加タブ" width="450px"/>
3. 検索欄に `node-red-contrib-opcua` と入力します。  
   検索結果の `ノードを追加` ボタンを押します。
4. インストール確認画面でパッケージ名を確認し、`追加` ボタンを押します。

   ※ 検索結果に `追加しました` と表示されていれば、パレットの管理画面を閉じて次に進みます。
   > <img src="https://i.gyazo.com/43fc943de5024048c145b43155a80504.png" alt="OPC UAの検索結果。追加しましたの表示を赤枠で示す" width="450px"/>

#### 2-1-2. OpcUa-Clientノードを配置してつなぐ

1. Node-REDで新しいタブを作ります。左のパレットから `inject`、  
   `OpcUa-Client`（パレット表示は `OpcUa - Client`）、  
   `debug` を1つずつ置き、左からその順につなぎます。  
   `OpcUa-Client` にある、出力が3つのうち、**一番上から**`debug` **につなぎます**。
   > [![パレットでOpcUaを検索し、OpcUa - Clientを選ぶ場所](https://i.gyazo.com/f3d7dab513d74f6641a85eec09d92a7d.png)](https://gyazo.com/f3d7dab513d74f6641a85eec09d92a7d)
   > <img src="https://i.gyazo.com/f4202ddc70f1793514a8b6277b313c22.png" alt="Browseを実行するInjectからOpcUa-Clientにつなぎ、Clientの一番上の出力をBrowse結果につなぐ配線" width="450px"/>

   > [!CAUTION]
   > Browseは、`OpcUa - Client` ノードの `Action` で選ぶ操作です（2-1-3で設定します）。  
   > パレットには `OpcUa - Browser`（キャンバス上の表示は `OPC UA Browser`）という別のノードもありますが、今回は使いません。間違えて置かないように注意しましょう。

2. **Injectノードを設定します。**  
   データを読むために、対象となるNodeIdを指定します。  
   `inject` を開いて名前を `Browseを実行` にします。  
   `msg.topic` の型を `文字列` にし、`ns=0;i=85` と入力します。  
   これは、設備のデータを探す起点となる `Objects` フォルダーのNodeIdです。  
   `繰り返し` は `なし` のまま `完了` を押します。
   > <a href="https://gyazo.com/d09567eb631b348d88062db4f30e0fa9"><img src="https://i.gyazo.com/d09567eb631b348d88062db4f30e0fa9.png" alt="Browseを実行するInjectのmsg.topicと完了ボタン" width="450px"/></a>

#### 2-1-3. OpcUa-ClientにOPC-UAサーバーの接続情報を設定する

1. **OpcUa-Clientノードを設定します。**  
   `OpcUa-Client` の設定を開きます。まずは読める項目を確かめたいので、`Action` で `BROWSE` を選びます。  
   下へスクロールし、`Name` を `OPC UA Browse` にします。
   > <img src="https://i.gyazo.com/7700e7cdce8d6b6db4ab8b26cd01774c.png" alt="OpcUa-Clientの編集画面でActionをBROWSEにし、Endpoint右の追加ボタンを押す場所" width="450px"/>
2. **OpcUa-Endpointノードを設定します。**  
   `Endpoint` 欄で新しい接続設定を選び、右の `＋` を押します。  
   設定画面の `Endpoint` に接続先一覧シートのURLを貼り付けます。  
   今回の実習では `SecurityPolicy` と `SecurityMode` を  
   `None` にし、`Anonymous` を選びます。右上の `追加` を押して、  
   ノード編集画面で `完了` を押します。
   > <a href="https://gyazo.com/c1cce65dc510db3562f7769183ab1b14"><img src="https://i.gyazo.com/c1cce65dc510db3562f7769183ab1b14.png" alt="EndpointのURL、セキュリティ設定と追加ボタン" width="450px"/></a>
3. **Debugノードを設定します。**  
   名前を `Browse結果` にします。  
   出力対象は `msg.payload` のまま `完了` を押します。
   > <a href="https://gyazo.com/229c661f2860794250188433c4530202"><img src="https://i.gyazo.com/229c661f2860794250188433c4530202.png" alt="Browse結果のDebugでmsg.payloadを選ぶ場所" width="450px"/></a>

#### 2-1-4. Browseを実行し、結果を確認する

1. `デプロイ` を押して接続を待ち、`Browseを実行` の左の四角を1回押します。
2. デバッグ欄に `Browse結果` が表示されたことを確認します。  
   画面例の `array[4]` は、項目が4件返ってきたという意味です。
   > [![Browse結果がデバッグ欄にarray[4]と表示されている](https://i.gyazo.com/8552b1d621b331adbc6b7b834b19abad.png)](https://gyazo.com/8552b1d621b331adbc6b7b834b19abad)

**OPC UA経由で実習機からデータを受取ることができました。**

受け取ったデータの中身を見ることで、
サーバーが公開するデータの構造をたどり、読みたい項目のNodeIdを調べられます。

> [!TIP]
> **Browseして取得したデータの読み方**
>
> 詳細は[3-1. 読みたい信号のNodeIdが分からないとき](#3-1-読みたい信号のnodeidが分からないとき)の「データの構造やNodeIdの調べ方を見る」で確認できます。

### 2-2. NodeIdを指定して、実習機の信号を1回読んでみよう

OPC UAの**Read**は、指定した信号の現在の値を一度だけ読み取る操作です。
ここでは「コンベア左側で搬送物を検知するセンサー」を一度読み取ります。

#### 2-2-1. コンベア左側のセンサーのNodeIdを確認する

1. 読みたい信号のNodeIdを確認します。[NodeIdの一覧表](../../supplement/opcua-node-list.md)を開いて「コンベア左側で搬送物を検知」を確認しましょう。
   `NodeId`が `ns=2;s=X0B`、データ型が `Boolean` です。`Boolean` はオン・オフを `true`・`false` で表す型です。

#### 2-2-2. 現在値を読み取るReadのフローを作る

1. フローを設置します。左のパレットから `inject`、`OpcUa-Client`、  
   `debug` を1つずつ追加し、左からその順につなぎます。  
   `OpcUa-Client` の一番上の出力を `debug` に使います。
   > <img src="https://i.gyazo.com/f1984e83799ccee6282ad18e076a2ca8.png" alt="Browseフローの下に、Read用のInject、OpcUa-Client、Debugをつないだ画面" width="450px"/>
2. **Injectノードを設定します。**  
   名前を `現在値をRead` にし、`msg.topic` に文字列で  
   `ns=2;s=X0B;datatype=Boolean` を入れます。  
   この実習ではNodeIdに続けて、ノードへ渡すデータ型を  
   `;datatype=Boolean` の形で指定します。`繰り返し` は `なし` です。
   > <a href="https://gyazo.com/fcdfad417d6bd0e3b5175efd52e35e59"><img src="https://i.gyazo.com/fcdfad417d6bd0e3b5175efd52e35e59.png" alt="現在値をReadのmsg.topicにX0BとBooleanを入力する場所" width="450px"/></a>
3. **OpcUa-Clientノードを設定します。**  
   `Endpoint` に[手順2-1-3](#2-1-3-opcua-clientにopc-uaサーバーの接続情報を設定する)で作った接続設定を選びます。  
   `Action` を `READ`、`Name` を `OPC UA Read` にして  
   `完了` を押します。
   > <a href="https://gyazo.com/379a44573d93ca1a4e88d5bec94443b1"><img src="https://i.gyazo.com/379a44573d93ca1a4e88d5bec94443b1.png" alt="同じEndpointを選びActionをREADに変更する場所" width="450px"/></a>
4. **Debugノードを設定します。**  
   名前を `Readの結果` にして、  
   出力対象を `msgオブジェクト全体` にします。
   > <a href="https://gyazo.com/24dc9a7f89a23e6d164c2282eef8374a"><img src="https://i.gyazo.com/24dc9a7f89a23e6d164c2282eef8374a.png" alt="Readの結果の出力をmsgオブジェクト全体に設定した画面" width="450px"/></a>

#### 2-2-3. 設備の状態と読み取った値を見比べる

1. `デプロイ` を押して接続を待ち、`現在値をRead` の左の四角を1回押します。  
   デバッグ欄では `topic` が指定したNodeIdである `ns=2;s=X0B`、  
   `payload` に入っている値はセンサーの状態です。
   信号を読んだタイミングでコンベア左側に搬送物がある場合は`true`、そうでない場合は`false`が返ります。
   > [![Readで取得したX0Bのtopicとpayloadが見えるデバッグ欄](https://i.gyazo.com/8e161471c4577a08eba7b73b128d7848.png)](https://gyazo.com/8e161471c4577a08eba7b73b128d7848)

   もう一度ボタンを押すと、その時点の値が1件届きます。何度か押してみましょう。

> [!TIP]
> **Readで** `BadNodeIdUnknown` **が表示されたら**
>
> 接続先のサーバーで、指定したNodeIdが見つからなかったときのエラーです。  
> `現在値をRead` の `msg.topic` を、Browse結果の `item.nodeId` やノード一覧表と照合します。  
> たとえば `X0B` の真ん中は数字の `0` です。  
> 修正してデプロイし、Readをもう一度実行して `payload` に `true` または `false` が届くことを確認します。
>
> <a href="https://gyazo.com/3e2900519699e670edcfb01e361373e1"><img src="https://i.gyazo.com/3e2900519699e670edcfb01e361373e1.png" alt="NodeIdが見つからず、OPC UA Readのデバッグ欄にBadNodeIdUnknownが表示された例" width="450px"/></a>

> 参考 [OPC Foundation「共通の結果コード」](https://reference.opcfoundation.org/specs/OPC-10000-4/7)

### 2-3. 1つの信号を連続で受け取り、InfluxDBに蓄積する

OPC UAの**Subscribe** は、サーバーに信号の監視を登録して通知を受け取る操作です。  
ボタンを1回押すと最初の値が届き、その後はサーバーが検知した値の変化が届きます。  
まずReadで確認したNodeIdの信号を1つ購読し、値と時刻をInfluxDBに保存します。

#### 2-3-1. Readで確認した信号をSubscribeする

1. BrowseとReadのフローの下に、2つの `inject` ノード、`OpcUa-Client`、`debug` ノードを置き、図のようにつなぎます。
   > <img src="https://i.gyazo.com/5d7438621d689ff2558a35ad03baddfc.png" alt="開始用と停止用のInjectをOpcUa-Clientの入力につなぎ、Clientの一番上の出力をDebugにつないだ画面" width="450px"/>

2. **開始用のInjectノードを設定します。**  
   名前を `Subscribeを開始` にし、`msg.topic` にReadと同じ `ns=2;s=X0B;datatype=Boolean` を文字列で入力します。  
   `繰り返し` は `なし` のまま `完了` を押します。
   > <a href="https://gyazo.com/3b67ac661a13b0be19bcc9b78d2b0481"><img src="https://i.gyazo.com/3b67ac661a13b0be19bcc9b78d2b0481.png" alt="Subscribeを開始するInjectでX0Bを指定する場所" width="450px"/></a>

3. **OpcUa-Clientノードを設定します。**  
   `Endpoint` に[手順2-1-3](#2-1-3-opcua-clientにopc-uaサーバーの接続情報を設定する)で作った接続設定を選びます。  
   `Action` を `SUBSCRIBE`、`Name` を `OPC UA Subscribe` にします。  
   `Interval` は `120`、単位は `millisecond(s)` にし、`完了` を押します。これはOPC UAサーバーに要求する間隔です。
   > <a href="https://gyazo.com/29f371002f3e9c81576a6901b67690e8"><img src="https://i.gyazo.com/29f371002f3e9c81576a6901b67690e8.png" alt="ActionをSUBSCRIBE、Intervalを120 millisecond(s)にする場所" width="450px"/></a>

4. **Debugノードを設定します。**  
   名前を `購読した信号`、出力対象を `msgオブジェクト全体` にし、`完了` を押します。
   > <a href="https://gyazo.com/5b7e0a83f44604f9eb400faccebe8418"><img src="https://i.gyazo.com/5b7e0a83f44604f9eb400faccebe8418.png" alt="購読した信号のDebugでmsgオブジェクト全体を選ぶ場所" width="450px"/></a>

5. **停止用のInjectノードを設定します。**  
   下に置いた `inject` を開き、名前を `購読を停止` にします。  
   次の表に合わせて設定します。
   | 項目 | 型 | 値 |
   | --- | --- | --- |
   | `msg.action`（`追加` で設定） | 文字列 | `deletesubscription` |
   | `msg.topic` | 文字列 | `deletesubscription` |

   `msg.payload` は右の `×` で外し、`繰り返し` は `なし` のまま `完了` を押します。  
   `msg.action` で購読を停止するように指示します。  
   この実習で使う版では `msg.topic` にも文字列が必要です。
   > 参考 [OpcUa-Clientの入力仕様](https://github.com/mikakaraila/node-red-contrib-opcua#input-message)

6. `デプロイ` を押して接続を待ち、`Subscribeを開始` の左の四角を1回押します。

   > <a href="https://gyazo.com/3625e6bdfc1c59822e703050f4daa9b6"><img src="https://i.gyazo.com/3625e6bdfc1c59822e703050f4daa9b6.png" alt="デプロイボタンとSubscribeを開始ノードの実行ボタン" width="450px"/></a>

   デバッグ欄の `購読した信号` で `payload` の値と `sourceTimestamp` を確認します。  
   実習機で搬送物が通過すると、ボタンを押し直さなくても検知状態の変化が届きます。
   > [![購読で届いたX0Bの値を展開したデバッグ欄](https://i.gyazo.com/a6cc62d3afd7388bce67a4849f292e5e.png)](https://gyazo.com/a6cc62d3afd7388bce67a4849f292e5e)

   `購読を停止` の左の四角を押すと、このクライアントで購読中の信号をすべて止められます。

> [!TIP]
> **Subscribeしてもデータが届かないときはReadで確認する**
>
> この実習のフローでは、NodeIdを間違えていると、デバッグ欄にエラーが表示されず、データも届かないことがあります。  
> `Subscribeを開始` の `msg.topic` を確認し、同じ接続先・同じNodeIdで[手順2-2のRead](#2-2-nodeidを指定して実習機の信号を1回読んでみよう)を実行します。  
> Readで現在値が取れたら、そのとき使った `msg.topic` をSubscribeにも設定し、デプロイしてから `Subscribeを開始` を押します。

#### 2-3-2. Functionノードで保存する信号を整形する

購読で届くメッセージには、信号の値（`payload`）、信号のNodeId（`topic`）、設備が値を記録した時刻（`sourceTimestamp`）が入っています。設備時刻を保存しておくと、信号が変わった順番を確認できます。

ここではFunctionノードで保存できる信号を選び、InfluxDBに書き込める形に整えます。

1. **`Function → influxdb3-write → Debug` の順に置いてつなぎます。**  
   左のパレットから `function`、`influxdb3-write`、`debug` を1つずつドラッグし、`OPC UA Subscribe` の右側に並べます。

   - `OPC UA Subscribe` の**右端の一番上の出力端子**から、Functionノードの**左端の入力端子**につなぎます。
   - Functionノードの**右端の出力端子**から、`influxdb3-write` の**左端の入力端子**につなぎます。
   - `influxdb3-write` の**右端の出力端子**から、新しく置いたDebugノードの**左端の入力端子**につなぎます。

   > <img src="https://i.gyazo.com/41944a6c2e15b47a5238cc499ef81d56.png" alt="OpcUa-Clientの一番上の出力からFunction、InfluxDB書き込みノード、Debugまでをつないだ画面" width="450px"/>

2. **Functionノードを設定します。**  
   Functionノードをダブルクリックし、`名前` に `InfluxDB用に整形` と入力します。

   > <img src="https://i.gyazo.com/b52fc8cedff8521a77ca74da22289ac8.png" alt="Functionノードの名前欄にInfluxDB用に整形と入力した画面" width="350px"/>

3. `コード` タブを開き、入力済みのコードを次のコードに置き換えます。  
   先頭行のコメントに従って受講者番号を変更し、`完了` を押します。

   ```javascript
   const traineeId = "01"; // 自分の受講者番号に変更します。先頭のゼロとダブルクォーテーションは残します。

   // 品質情報がある場合は、値が正常（Good）かを確認します。
   const status = msg.statusCode;
   const isGood = status == null || status === "Good" || status.value === 0 || status.name === "Good";

   // msg.topic からデータ型の指定を外し、信号のNodeIdを取り出します。
   const sensorId = typeof msg.topic === "string" ? msg.topic.split(";datatype=")[0] : "";

   // 設備が値を記録した時刻を、ミリ秒単位の数値にそろえます。
   let timestamp = msg.sourceTimestamp;
   if (typeof timestamp === "string") {
       timestamp = Date.parse(timestamp.replace(/^"|"$/g, ""));
   } else if (typeof timestamp?.getTime === "function") {
       timestamp = timestamp.getTime();
   }

   // 値がオン・オフでない、品質が異常、NodeIdや設備時刻が無効な場合は保存しません。
   if (typeof msg.payload !== "boolean" || !isGood || !sensorId ||
       !Number.isFinite(timestamp) || timestamp < 0 || timestamp > 8.64e15) {
       return null;
   }

   // 保存先のテーブルを指定し、設備時刻・信号の値・タグをまとめます。
   msg.measurement = "sensor_data";
   msg.payload = {
       timestamp,
       fields: { value: msg.payload ? 1 : 0 }, // true は 1、false は 0 として保存します。
       // 受講者番号・信号のNodeId・取得元を、あとで絞り込むためのタグにします。
       tags: {
           trainee_id: traineeId,
           sensor_id: sensorId,
           source: "opcua-direct"
       }
   };
   return msg;
   ```

   > <img src="https://i.gyazo.com/63f8b6c86dd86745c6a986c771f771fb.png" alt="Functionノードのコードタブで、先頭行の受講者番号を編集する場所" width="450px"/>

コードは、信号の値が `true` または `false` で、設備時刻とNodeIdが取れているかを確認します。品質情報がある場合は、正常（`Good`）の信号を保存します。たとえばコンベア左側の搬送物検知（`ns=2;s=X0B`）が `true` の場合は、`fields.value` に `1`、`tags.sensor_id` に `ns=2;s=X0B` を入れます。

| 保存する項目 | 使い方 |
| --- | --- |
| `timestamp` | 設備時刻をミリ秒単位の数値で保存する。 |
| `fields.value` | `true` を `1`、`false` を `0` に変換し、Grafanaで状態を表示する。 |
| `tags.trainee_id` | 共有データベースから自分のデータを選ぶ。 |
| `tags.sensor_id` | `msg.topic` からNodeIdを取り出し、信号ごとにデータを選ぶ。 |
| `tags.source` | OPC UAから保存したデータを選ぶ。 |

#### 2-3-3. InfluxDBへ書き込み、保存したデータを確認する

1. **`influxdb3-write` ノードを設定します。**  
   書き込みノードをダブルクリックし、`Name` に `InfluxDBへ書き込む` と入力します。  
   `Connection` で `iot_training` に接続する設定を選び、  
   `Database` と `Measurement` は空欄のまま `完了` を押します。  
   データベースは選んだ接続から、テーブル名はFunctionノードから渡ります。  
   接続設定がない場合は、[InfluxDBの接続手順](../lesson2/02_02-influxdb.md#2-3-書き込みノードをつないで設定しよう)を参照してください。
   > <a href="https://gyazo.com/954c4564352aac81e0f6e4f4866398a1"><img src="https://i.gyazo.com/954c4564352aac81e0f6e4f4866398a1.png" alt="InfluxDB 3 Coreの接続を選び、MeasurementとDatabaseを空欄にした設定画面" width="450px"/></a>
2. **Debugノードを設定します。**  
   `InfluxDBへ書き込む` の右側につないだ `debug` をダブルクリックします。  
   出力の `対象` を `msg.payload` にし、`名前` に `書き込み後のメッセージ` と入力して `完了` を押します。
   > <a href="https://gyazo.com/68abfab5c7dd9f1f18f41a7f62de86e9"><img src="https://i.gyazo.com/68abfab5c7dd9f1f18f41a7f62de86e9.png" alt="書き込み後のメッセージの対象をmsg.payloadにした設定画面" width="450px"/></a>
3. `デプロイ` の右の矢印から `変更したフロー` を選んでデプロイします。  
   2-3-1で始めた購読は、このタブの再起動で解除されます。  
   接続後に `Subscribeを開始` の左の四角を1回押します。
   > [![デプロイの右の矢印と、変更したフローを選ぶメニュー](https://i.gyazo.com/2b5d9f4fe5c552facc96ecf603acbb27.png)](https://gyazo.com/2b5d9f4fe5c552facc96ecf603acbb27)
4. デバッグ欄で、Debugノード（`書き込み後のメッセージ`）が出力したオブジェクトを開きます。
   > <img src="https://i.gyazo.com/0802e24d8005bef2408cdd3c47d091f1.png" alt="InfluxDBへ書き込むフローとデバッグ欄の書き込み後のメッセージ" width="450px"/>

   `fields` と `tags` を展開し、`fields.value` が `0` または `1`、  
   `tags.sensor_id` が `ns=2;s=X0B`、`tags.trainee_id` が自分の受講者番号であることを確認します。
   > [![X0Bの値、設備時刻、受講者番号が入ったInfluxDBの書き込み結果](https://i.gyazo.com/0bf21ac0b99f3cc077dd318fc5d36b2a.png)](https://gyazo.com/0bf21ac0b99f3cc077dd318fc5d36b2a)

**次々と新しいデータが送られてくれば成功です。**  
これで、OPC UA経由で実習設備の信号を読み取りInfluxDBに保存することができました。

## 3. Tips

### 3-1. 読みたい信号のNodeIdが分からないとき

実際の設備のデータを取得する時、OPC UAサーバーから取得できるデータに  
どのようなものがあるかわからない場合があります。

データの構造やNodeIdがわからないときはBrowseをすることで調べることができます。

**データの構造やNodeIdの調べ方を見る**

1. **OPC UAサーバーが公開するデータの構造を調べる**

   OPC UAサーバーが公開する項目と、そのつながりを**アドレス空間**と呼びます。  
   PCでフォルダーをたどるように、`Objects` から設備や信号を探せます。  
   `ns=0;i=85` は、OPC UA標準の名前空間（`ns=0`）にある  
   数値の識別子85（`i=85`）を指定しています。
   ```text
   Root（サーバーの入口、ns=0;i=84）
   ├─ Objects（設備のデータを探す入口、ns=0;i=85）
   │  ├─ Locations（場所の情報）
   │  ├─ Server（サーバー自体の情報）
   │  ├─ Aliases（ノードの別名）
   │  └─ Q00UCPU（PythonシミュレーターでPLCに付けた名前の例）
   │     └─ Inputs → X0B（コンベア左側のセンサー信号）
   ├─ Types（型の定義）
   └─ Views（表示範囲の定義）
   ```

   デバッグ欄で最新の `Browse結果` の配列を開きます。この例では、  
   `Objects` から直接たどれる項目が `0` から `3` まで並びます。
   | この例の番号 | 表示名 | 何をたどれるか |
   | --- | --- | --- |
   | `0` | `Locations` | 場所を表す項目 |
   | `1` | `Server` | OPC UAサーバー自体の状態やバージョンなど |
   | `2` | `Aliases` | ノードに登録された別名 |
   | `3` | `Q00UCPU` | シミュレーターが公開しているPLCの信号 |
   > 参考 [OPC Foundation「アドレス空間の構造」](https://reference.opcfoundation.org/specs/OPC-10000-5/8.2)・[Browseの仕様](https://reference.opcfoundation.org/specs/OPC-10000-4/5.9.2)・[Locations](https://reference.opcfoundation.org/specs/OPC-10000-5/8.2.12)・[Server](https://reference.opcfoundation.org/specs/OPC-10000-5/8.3.2)・[Aliases](https://reference.opcfoundation.org/specs/OPC-10000-17/9.2)
2. **PLCを表す項目を探す**

   各番号の `item` → `displayName` を開き、  
   `text` にPLCの形名や設備名がないか探します。  
   画像では配列の番号 `3`**（4件目）** に、  
   PLCの形名 `Q00UCPU` が表示されています。次にBrowseする  
   NodeIdは、同じ `item` の `ns=2;s=Q00UCPU` です。  
   表示順やNodeIdは接続先によって変わります。
   > <a href="https://gyazo.com/7fed0a1d5c5d8d54525fb3fa44243de5"><img src="https://i.gyazo.com/7fed0a1d5c5d8d54525fb3fa44243de5.png" alt="Browse結果の3番を開き、displayNameのtextにQ00UCPU、同じitemのnodeIdにns=2;s=Q00UCPUが表示されている" width="450px"/></a>

   **Injectノードを設定します。**  
   `Browseを実行` を開き、`msg.topic` を見つけたNodeId（例  
   `ns=2;s=Q00UCPU`）に置き換えます。`完了` → `デプロイ` の順に押し、  
   左の四角をもう一度押すと、そのPLCのすぐ下の項目が表示されます。  
   形名が見当たらないときは、設備名やライン名を手がかりに一段ずつたどります。  
   接続先が `Model` を公開している場合は、その値も銘板や機器資料と照合できます。
   > <a href="https://gyazo.com/6f9042c2fd01b0345073a336f719da83"><img src="https://i.gyazo.com/6f9042c2fd01b0345073a336f719da83.png" alt="画面例のQ00UCPUで見つけたNodeIdをInjectのmsg.topicに入れる" width="450px"/></a>
   > 参考 [OPC Foundation「BrowseResult」](https://reference.opcfoundation.org/specs/OPC-10000-4/7.6)・[NodeId](https://reference.opcfoundation.org/specs/OPC-10000-3/5.2.2)・[DisplayName](https://reference.opcfoundation.org/specs/OPC-10000-3/5.2.5)・[機器の製品名を表すModel](https://reference.opcfoundation.org/specs/OPC-10000-100/4.5.2)
3. **PLCの形名をもとに、メーカーのマニュアルで読めるデータを調べる**

   メーカーのマニュアルや機器資料で、  
   読みたい信号の意味とPLCアドレスを確認します。  
   OPC UAのNodeIdと信号の対応表があれば、  
   接続先のBrowse結果と照合します。PLCアドレスが分かっている場合は、  
   `Inputs` などをBrowseして、該当する信号の `nodeId` を控えます。  
   今回の実習機の対応は[実習設備のOPC UAノード一覧表](../../supplement/opcua-node-list.md)で確認できます。
   > 参考 形名から資料を探す例　[三菱電機「MELSEC-Qシリーズ Q00UCPU」](https://www.mitsubishielectric.co.jp/fa/products/faspec/point.do?formNm=Q00UCPU&kisyu=%2Fplcq&popup=1)

**Browseで返った配列の例**

次は、Pythonシミュレーターに接続したNode-REDで、  
`Objects`（`ns=0;i=85`）をBrowseしたときの  
`msg.payload` **全4件**です。  
各項目の読み方を `//` のコメントで補っています。

```javascript
[
  // 配列の先頭（番号0）。位置情報をたどるためのOPC UA標準のフォルダー。
  { "item": {
    "referenceTypeId": "ns=0;i=35",
    "isForward": true,
    "nodeId": "ns=0;i=31915",
    "browseName": { "namespaceIndex": 0, "name": "Locations" },
    "displayName": { "text": "Locations" },
    "nodeClass": 1,
    "typeDefinition": "ns=0;i=61", // FolderType
    "value": null,
    "dataType": "Null"
  } },
  // OPC UAサーバー自身の情報をたどる項目。
  { "item": {
    "referenceTypeId": "ns=0;i=35",
    "isForward": true,
    "nodeId": "ns=0;i=2253",
    "browseName": { "namespaceIndex": 0, "name": "Server" },
    "displayName": { "text": "Server" },
    "nodeClass": 1,
    "typeDefinition": "ns=0;i=2004", // ServerType
    "value": null,
    "dataType": "Null"
  } },
  // ノードを別名で探す仕組みの項目。
  { "item": {
    "referenceTypeId": "ns=0;i=35",
    "isForward": true,
    "nodeId": "ns=0;i=23470",
    "browseName": { "namespaceIndex": 0, "name": "Aliases" },
    "displayName": { "text": "Aliases" },
    "nodeClass": 1,
    "typeDefinition": "ns=0;i=23456", // AliasNameCategoryType
    "value": null,
    "dataType": "Null"
  } },
  // このPLCの信号を探すには、この項目をさらにBrowseする。
  { "item": {
    "referenceTypeId": "ns=0;i=35", // Organizes。Objectsにこの項目がまとめられている。
    "isForward": true, // Objectsからこの項目へ、参照を正方向にたどった。
    "nodeId": "ns=2;s=Q00UCPU", // この項目の識別子。次のBrowseのmsg.topicに入れる。
    "browseName": { "namespaceIndex": 0, "name": "Q00UCPU" }, // サーバーが付けた探索用の名前。
    "displayName": { "text": "Q00UCPU" }, // 画面に表示する名前。ここを見てPLCの候補を探す。
    "nodeClass": 1, // Object。PLCのような、信号をたどる起点になる項目。
    "typeDefinition": "ns=0;i=58", // BaseObjectType。この項目の型。
    "value": null, // このObjectに信号値は入っていない。
    "dataType": "Null" // Node-REDのノードが追加した、取得した値の型。
  } }
]
```

この例では、`displayName.text` の  
`Q00UCPU` がPLCを見つける手がかりです。  
同じ `item` の `nodeId` を使って順にBrowseすると、  
`Inputs` の下にコンベア左側のセンサー信号（`X0B`）が見つかりました。

> 参考 [OPC Foundation「Browse結果の各項目（ReferenceDescription）」](https://reference.opcfoundation.org/specs/OPC-10000-4/7.29)・[標準NodeIdの一覧](https://github.com/OPCFoundation/UA-Nodeset/blob/latest/Schema/NodeIds.csv)・[NodeClassの数値](https://reference.opcfoundation.org/specs/OPC-10000-3/8.29)・[node-red-contrib-opcua「OpcUa-Clientの実装」](https://github.com/mikakaraila/node-red-contrib-opcua/blob/master/opcua/102-opcuaclient.js)

## 4. チャレンジ

### 4-1. 読みたい信号のNodeIdを調べる

[実習設備のOPC UAノード一覧表](../../supplement/opcua-node-list.md)を見て、NodeIdを調べます。

<a href="https://gyazo.com/acac0a3440fc768656504045abb018c9"><img src="https://i.gyazo.com/acac0a3440fc768656504045abb018c9.png" alt="実習設備のOPC UAノード一覧表で、入力XのPLCアドレスとNodeIdを確認する画面" width="450px"/></a>

### 4-2. 部分フローを読み込んで購読する信号を増やす

回転台の右旋回指令（`Y28`）と右端到達（`X0D`）を、コンベア左側の搬送物検知（`X0B`）に追加します。

1. [追加する2つのInjectノードのJSON](../flows/02_03-opcua-signals-4-2.flow.json)を保存します。Node-REDの右上メニューから `読み込み` を選び、ファイルを選択します。読み込み先を `現在のタブ` にして `読み込み` を押します。

   > <a href="https://gyazo.com/962ff9a8f821ccba90fc1f818be76e92"><img src="https://i.gyazo.com/962ff9a8f821ccba90fc1f818be76e92.png" alt="部分フローのファイルを読み込み、現在のタブを選ぶ画面" width="450px"/></a>

2. 読み込んだInjectノード（`回転台の右旋回指令を購読`、`回転台右端を購読`）を、既存のInjectノード（`Subscribeを開始`）の近くに置きます。追加した2つのInjectノードの**右端の出力端子**を、それぞれOpcUa-Clientノード（`OPC UA Subscribe`）の**左端の入力端子**につなぎます。

   > <a href="https://gyazo.com/158631a5a9339742616cb03d4a36b77c"><img src="https://i.gyazo.com/158631a5a9339742616cb03d4a36b77c.png" alt="追加した2つのInjectをOpcUa-Clientにつなぐ端子と、InfluxDBへの書き込みまでの配線" width="450px"/></a>

3. `変更したフロー` でデプロイします。接続後、Injectノード（`Subscribeを開始`、`回転台の右旋回指令を購読`、`回転台右端を購読`）の左の四角を1回ずつ押します。
4. デバッグ欄で、Debugノード（`書き込み後のメッセージ`）の出力にある `tags` を展開し、`sensor_id` に `ns=2;s=X0B`、`ns=2;s=Y28`、`ns=2;s=X0D` がそれぞれ出ることを確認します。

   > <a href="https://gyazo.com/e14c1186b19aaf8d192db879d9850158"><img src="https://i.gyazo.com/e14c1186b19aaf8d192db879d9850158.png" alt="書き込み後のDebugでX0B、X0D、Y28のsensor_idを確認する画面" width="450px"/></a>

## 5. まとめ

本編の完成フローのJSONです。

[このフローを読み込む](../flows/02_03-opcua-signals-complete.flow.json)

次は [信号の動きをGrafanaで読もう](./02_04-opcua-grafana.md) に進みます。

---

**[目次](../readme.md)** に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
