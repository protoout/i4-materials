# 【応用】Teachable Machineでシールの色を判定しよう

## 1. このハンズオンでつくるもの

カメラ検品と同じワークシートを使い、
ケーキに見立てた丸を1枠ずつ撮影して、シールの色を `赤`、`緑`、  
`その他` の3種類に分けるモデルを作ります。  
最後にNode-REDで撮影し、自分で学習させたモデルを使って色を判定します。

> <img src="https://i.gyazo.com/7e0e4c79804d79930253422a12f784af.png" alt="緑のシールのプレビュー、緑のときのdebugノード、デバッグ欄の判定結果を赤枠で表示" width="450px"/>

## 2. ハンズオン　「シールの色を判定するモデルをつくろう」

### 2-1. ワークシートとカメラを準備する

1. [【実践】Decision Modelを使ってカメラで検品し、判定基準を変えてみよう](./02_decision-model.md#2-3-良品と不良品の見本を作って試そう)で使ったワークシートを用意します。

   > <img src="https://i.gyazo.com/adb49ca95a53a48a67c90c9430ff0d27.png" alt="カメラ検品で使う丸い枠が並んだワークシート" width="250px"/>

2. 丸の中にシールを1枚ずつ貼り、`赤`、`緑`、`その他` の見本を作ります。  
   `その他` には、青や黄色など赤・緑以外の色を使います。

3. 余っている丸にもシールを貼り、学習に入れないテスト用の見本を3種類用意します。

<br>

> [!TIP]
> Teachable MachineはChromeで公式ページを開きます。  
> Node-REDでも撮影する場合は、各自のPCで `http://localhost:1880` を開きます。  
> Chromeでは `localhost` ならHTTPでもカメラを許可できます。  
> 研修サーバーのLAN内IPアドレスを使ってHTTPでNode-REDを開く場合は、Teachable Machineの `プレビュー` で撮影と判定を行ってください。

<br>

> 参考 [公式ページ](https://teachablemachine.withgoogle.com/)

**Teachable Machineでモデルを作る**

### 2-2. 画像プロジェクトを開く

1. Teachable Machineで `使ってみる` を押します。

   > 参考 [Teachable Machine](https://teachablemachine.withgoogle.com/)

   > <img src="https://i.gyazo.com/da2c24e51dce3459f5fbf6b5e326ffaf.png" alt="Teachable Machineの最初の画面と使ってみるボタン" width="450px"/>

2. `画像プロジェクト` を選びます。

   > <img src="https://i.gyazo.com/e3297e99e8d5b2ac67e6cc4b6ecff957.png" alt="新しいプロジェクトの左側にある画像プロジェクト" width="450px"/>

3. `標準の画像モデル` を選びます。

   > <img src="https://i.gyazo.com/ca82198298e4f814966d302364e47a84.png" alt="標準の画像モデルと埋め込み型の画像モデルの選択画面" width="450px"/>

4. `Class 1` の横の鉛筆アイコンを押し、名前を `赤` に変えます。

5. 同じように `Class 2` を `緑` に変えます。

6. `クラスを追加` を押します。

7. 追加した `Class 3` の名前を `その他` に変えます。

### 2-3. 色ごとに撮影して学習させる

1. `赤` の欄で `ウェブカメラ` を押します。  
   カメラの許可が表示されたら許可します。

2. 赤いシールを貼った丸を、カメラの中央に1枠だけ映します。

3. `長押しして録画` を押し続け、丸の位置や傾きを少しずつ変えながら画像を集めます。

   > <img src="https://i.gyazo.com/fc6b1da627b3e66da1b0287b60cb4b0e.png" alt="赤いシールを位置や傾きを変えながら撮った画像サンプル" width="250px"/>

4. `緑` の欄で `ウェブカメラ` を押し、緑の見本を撮影します。

5. `その他` の欄で、赤・緑以外の見本を撮影します。  
   青や黄色など、手元にある複数の色を混ぜてみましょう。

6. 各クラスに同じくらいの枚数が入ったことを確認します。  
   最初は各クラス20〜30枚を目安にします。

7. `モデルをトレーニングする` を押します。  
   そのタブを開いたまま、学習が終わるまで待ちます。

   > <img src="https://i.gyazo.com/7b2998258749b4205b2208d3779ac014.png" alt="赤、緑、その他の画像サンプルとモデルをトレーニングするボタン" width="450px"/>

### 2-4. 作ったモデルを試してみる

> <a href="https://gyazo.com/dda7c63076efedf30fa67df9a577d620"><img src="https://i.gyazo.com/dda7c63076efedf30fa67df9a577d620.gif" alt="Image from Gyazo" width="450px"/></a>

1. `プレビュー`の入力をオンにします。

2. カメラに、テスト用の赤の丸を1枠だけ映します。

3. 3種類の表示のうち、`赤` が一番高くなるか確認します。

4. テスト用の緑とその他も、1枠ずつ映して比べます。

5. 判定が合わない場合は、判定しづらかった色や見え方の画像を該当するクラスに加え、  
   再トレーニングして結果を比べます。

**学習したモデルをNode-REDで使う**

### 2-5. モデルのURLを取得する

1. Teachable Machineの `モデルをエクスポートする` を押します。

   > <img src="https://i.gyazo.com/bb49b9ab339a9fc3a6ccd198808a1e8c.jpg" alt="プレビュー欄のモデルをエクスポートするボタンを赤枠で表示" width="450px"/>

2. `Tensorflow.js` を選びます。

3. `アップロード（共有可能なリンク）` を選びます。

4. `モデルをアップロード` を押して、共有用のモデルURLを発行します。

   > <img src="https://i.gyazo.com/763a97b96632a5e37cd5e86f1600db03.png" alt="Tensorflow.jsタブ、アップロード（共有可能なリンク）、モデルをアップロードの3か所を赤枠で表示" width="450px"/>

5. URLが表示されたら、`共有可能なリンク` 欄の右端にある `コピー` を押します。  
   末尾の `/` まで含めてコピーされます。

   > <a href="https://gyazo.com/b6535717cd3326fb98cbff7852b5c6eb"><img src="https://i.gyazo.com/b6535717cd3326fb98cbff7852b5c6eb.png" alt="Image from Gyazo" width="450px"/></a>

6. **手順5でコピーしたURLを、パソコンのメモ帳やWordなどに控えておきましょう。**

7. **Node-REDを開く前に、必ずTeachable Machineのカメラを閉じてください。**

### 2-6. パレットの管理からTeachable Machineノードを追加する

撮影に使う `trig camera` と画像表示に使う `image` が見つからない場合は、  
[Decision Modelのカメラと画像表示のノード追加手順](./02_decision-model.md#2-1-1-カメラと画像表示のノードを追加する)を参照してください。  
このワークでは、判定用ノード `node-red-contrib-teachable-machine`  
の `1.3.1` を追加します。

1. npmから [`node-red-contrib-teachable-machine-1.3.1.tgz`](https://registry.npmjs.org/node-red-contrib-teachable-machine/-/node-red-contrib-teachable-machine-1.3.1.tgz) をダウンロードします。

   ※管理パレットから最新の`node-red-contrib-teachable-machine-1.4.1` をインストールすると  
   エラーになるためこのバージョンを使用しています。  
   旧バージョンを使用する前に、所属組織のソフトウェア利用ルールで  
   利用が認められているか確認してください。

2. `http://localhost:1880` でNode-REDを開き、  
   右上のメニューから `パレットの管理` を選びます。

   > <img src="https://i.gyazo.com/798e2bf4cf821df9a4c4b875ac3c1212.png" alt="Node-REDの右上メニューにあるパレットの管理" width="250px"/>

3. `ノードを追加` タブを開きます。

   > <img src="https://i.gyazo.com/a8f278d41c0b6b26240bc968391eb2c1.png" alt="赤枠で示したノードを追加タブとアップロードアイコン" width="450px"/>

4. `並べ替え` の左にある赤枠のアップロードアイコン  
   （`モジュールのtgzファイルをアップロード`）を押します。

5. ダウンロードした `node-red-contrib-teachable-machine-1.3.1.tgz` を選びます。

6. ファイル名を確認し、`アップロード` を押します。

   > <img src="https://i.gyazo.com/a5144851817643dfe07cced532968dc9.png" alt="選択したtgzファイル名と、その右側のアップロードボタンを赤枠で表示" width="450px"/>

7. `現在のノード` タブで `node-red-contrib-teachable-machine`  
   のバージョンが `1.3.1` と表示されることを確認します。

> [!NOTE]
> node-red-contrib-teachable-machine ノードの  
> `1.4.1` はエラーがでるため、`1.3.1`のノードをインストールする手順としています。  
> （2026-12-14現在）

### 2-7. フローを読み込んで判定する

1. [このフローを読み込む](../flows/03_01-teachable-machine-complete.flow.json)を開き、  
   ファイル画面の `Download raw file` を押してJSONを保存します。

   > <a href="https://gyazo.com/86abc1b08d161d183d71de132c91a539"><img src="https://i.gyazo.com/86abc1b08d161d183d71de132c91a539.png" alt="GitHubでフローファイル名とダウンロードボタンを赤枠で表示" width="450px"/></a>

2. Node-REDの右上メニューから `読み込み` を選びます。

   > <a href="https://gyazo.com/af167da9e6a56059c4e3def5f20f2c1e"><img src="https://i.gyazo.com/af167da9e6a56059c4e3def5f20f2c1e.png" alt="Node-REDの右上メニューと読み込みの項目を赤枠で表示" width="450px"/></a>

3. `フローを読み込み` の画面で、保存したJSONを読み込みます。

   - `読み込むファイルを選択` を押し、保存したJSONを選びます。
   - `読み込み先` で `新規のタブ` を選びます。
   - `読み込み` を押します。

   > <a href="https://gyazo.com/c8fbd8f30bd02ba05e60d7549bd8240e"><img src="https://i.gyazo.com/c8fbd8f30bd02ba05e60d7549bd8240e.png" alt="フローの読み込み画面で、ファイル選択、新規のタブ、読み込みボタンを赤枠で表示" width="450px"/></a>

4. 追加された `Teachable Machine 色判定` タブを開き、  
   オレンジ色の `Teachable Machineで判定` をダブルクリックします。

   > <a href="https://gyazo.com/6611422aceac359160f868877c7d6b8e"><img src="https://i.gyazo.com/6611422aceac359160f868877c7d6b8e.png" alt="読み込み直後のフロー全体と、追加されたタブ、ダブルクリックする判定ノードを赤枠で表示" width="450px"/></a>

5. 判定ノードの編集画面で設定し、`完了` を押します。

   - `Mode` が `Online` になっていることを確認します。
   - `Url` に手順2-5でコピーした自分のモデルURLを貼り付けます。
   - `Output` が `All predictions` になっていることを確認します。

   > <a href="https://gyazo.com/b3c96950d870986828a48be124ba1237"><img src="https://i.gyazo.com/b3c96950d870986828a48be124ba1237.png" alt="判定ノードの同じ設定画面で、Mode、入力済みのURLの例、Output、完了ボタンを赤枠で表示" width="450px"/></a>

6. 画面右上の `デプロイ` を押します。

   > <a href="https://gyazo.com/02249274d387205ac083c717f942fe68"><img src="https://i.gyazo.com/02249274d387205ac083c717f942fe68.png" alt="設定を終えてフローに戻った画面で、右上の赤いデプロイボタンを赤枠で表示" width="450px"/></a>

7. 判定ノードの下に `ready` が出たら、ケーキを1枠だけ映し、  
   `カメラで1枚撮影` の左端のボタンを押します。

   > <a href="https://gyazo.com/ab146b060b077bff9fe51abc9697fe99"><img src="https://i.gyazo.com/ab146b060b077bff9fe51abc9697fe99.png" alt="読み込んだフローで、判定ノードのready表示とカメラで1枚撮影の左端のボタンを赤枠で表示" width="450px"/></a>

   > 撮影するときは、同じNode-REDに接続しているブラウザの編集タブを1枚だけ開きます。  
   > 複数タブを開いていると、1回のクリックで判定結果が複数届くことがあります。

8. `画像をプレビュー` ノードの下に、判定したいシールが  
   写っていることを確認します。

   > <a href="https://gyazo.com/41f50fed238929a308780d0dab5a1614"><img src="https://i.gyazo.com/41f50fed238929a308780d0dab5a1614.png" alt="ノードの下に表示されたシールの写真と、まだ展開していないデバッグ欄のmsg.payloadを赤枠で表示" width="450px"/></a>

9. 右側のデバッグ欄で、`Teachable Machineの判定結果` を確認します。

   - `msg.payload` の左の三角を押し、先頭の `0` も展開します。
   - `payload[0].class` で最もスコアの高い色を確認します。
   - `payload[0].score` でその色のスコアを確認します。  
     スコアは `0`〜`1` で、たとえば `0.92` は92%に相当します。

   > <a href="https://gyazo.com/7eafcfa12f9044163b8a129ba79b84bb"><img src="https://i.gyazo.com/7eafcfa12f9044163b8a129ba79b84bb.png" alt="赤いシールの画像プレビューと、デバッグ欄でmsg.payloadを展開した先頭のclassとscoreを赤枠で表示" width="450px"/></a>

10. 残りの色のテスト用見本を撮影し、  
    デバッグ欄の `class` と `score` を見比べます。

    > <a href="https://gyazo.com/a106c6e6f75131b543b8c84957a6b4e6"><img src="https://i.gyazo.com/a106c6e6f75131b543b8c84957a6b4e6.png" alt="緑のシールのプレビューと、デバッグ欄に並んだ赤と緑のclassとscoreを赤枠で表示" width="450px"/></a>

    画像は、撮影用モデルに赤と緑の見本画像を入力した例です。

11. `撮影を停止` の左端のボタンを押します。

    > <a href="https://gyazo.com/e41e64e0b8277854e1585ffc6a87d64e"><img src="https://i.gyazo.com/e41e64e0b8277854e1585ffc6a87d64e.png" alt="撮影を停止の左端のボタンと、実行後の通知を赤枠で表示" width="450px"/></a>

`カメラ` の出力を `画像をプレビュー` と `Teachable Machineで判定` に分けています。  
同じ画像をフロー上で確認しながら、判定結果をデバッグで確認できます。

前のDecision Modelのワークで行った判定結果と比べてみましょう！

## 3. Tips

Teachable Machineで画像モデルを作るコツを紹介します。

### 3-1. 実際に判定するときと同じ条件で撮る

カメラの位置・照明・背景を固定できるなら、  
学習用の撮影でもそろえます。  
Google Creative Labの選別機の作例でも  
「学習時と通常運用時で、撮影背景・照明・カメラ設定を  
できるだけ一定に保つ」と説明しています（抜粋・訳）。

> 参考　[Google Coral「Teachable Sorter」](https://coral.ai/projects/teachable-sorter/#how-to-build-it)

### 3-2. 変わりうる条件は、各クラスに含める

手持ちで撮るなら、赤・緑・その他のどのクラスでも、  
角度や距離を少しずつ変えて撮ります。  
赤だけ背景が違うと、背景が判定の手がかりになることがあります。  
公式サイトが紹介するバナナの分類例でも、背景を変えて試し、  
各クラスにその背景の画像を追加しています。  
Teachable Machine画像チュートリアル「Bananameter」

> 参考　[Teachable Machine画像チュートリアル「Bananameter」](https://medium.com/@warronbebster/teachable-machine-tutorial-bananameter-4bfffa765866)

### 3-3. 作ったモデルは学習に使っていない見本で試す

今回なら赤・緑・その他のテスト用シールを別に用意し、  
どの色を取り違えるかを確認します。  
間違いが多い条件の画像を学習用に追加したら、  
新しい見本で再確認します。  
Google for Developers「学習・検証・テストデータの分け方」

> 参考　[Google for Developers「学習・検証・テストデータの分け方」](https://developers.google.com/machine-learning/crash-course/overfitting/dividing-datasets)


## 4. チャレンジ

### 4-1. 判定した色で処理を分ける

このようなフローを作ります。

> <img src="https://i.gyazo.com/2f0d788c86b630f85ba924bc667e2fc9.png" alt="Teachable Machineの判定を赤・緑・その他に振り分けるNode-REDのフロー" width="450px"/>

#### `switch` で色ごとの出力を作る

1. パレットの `機能` にある `switch` ノードをフローに置きます。

2. `Teachable Machineで判定` の出力を、`switch` の入力につなぎます。

3. `switch` を開き、`名前` に `色で振り分け` と入力します。

4. `プロパティ` で `msg.` を選び、入力欄に `payload[0].class` と入力します。  
   これは、判定スコアが最も高いクラス名を指します。

5. `追加` を2回押して条件を3行にします。  
   各行を `==`、型を `文字列` にして、上から `赤`、`緑`、`その他` を入力します。

6. `完了` を押します。  
   条件と同じ順序で、ノードの右側に出力が3つ表示されます。

   > <img src="https://i.gyazo.com/88c5336521666119e6d1edf570250fff.jpg" alt="switchのプロパティ、3つの条件、追加と完了のボタンを赤枠で表示" width="350px"/>

#### 色別の `debug` につなぐ

1. `debug` ノードを3つ置き、上から `赤のとき`、`緑のとき`、  
   `その他のとき` と名前を付けます。

2. 各 `debug` の `対象` で `msg.` を選び、  
   `payload[0].class` と入力して `完了` を押します。  
   デバッグ欄には判定されたクラス名が表示されます。

   > <img src="https://i.gyazo.com/682058551e7a97bb9f3dc732ba86627d.jpg" alt="debugの対象をmsg.payload[0].classに設定する欄を赤枠で表示" width="450px"/>

3. `色で振り分け` の上・中・下の出力を、それぞれ `赤のとき`、`緑のとき`、  
   `その他のとき` につなぎます。

4. 元の `Teachable Machineの判定結果` の右端にある  
   ボタンを押し、灰色にします。  
   色別のデバッグ出力だけを表示するためです。

   > <img src="https://i.gyazo.com/16ee8de1c73b807fb915adc2cff896d7.png" alt="元のdebugの灰色の切替ボタン、switch、色別の3つのdebugを赤枠で表示" width="450px"/>

5. `デプロイ` を押します。

#### 撮影して出力を確かめる

1. `カメラで1枚撮影` の左端のボタンを押し、シールを1枚ずつ撮影します。

2. デバッグ欄で、判定した色に対応するノードから結果が1件届くことを確認します。  
   たとえば緑のシールでは、`緑のとき` に `"緑"` と表示されます。

   > <img src="https://i.gyazo.com/7e0e4c79804d79930253422a12f784af.png" alt="緑のシールのプレビュー、緑のときのdebugノード、デバッグ欄の判定結果を赤枠で表示" width="450px"/>

3. 確認が終わったら、`撮影を停止` を押します。


## 5. まとめ

TeachableMachineを使ってシールの色を判定することができました。

完成したフローはこちら。[このフローを読み込む](../flows/03_01-teachable-machine-complete.flow.json)


このページの内容は以上です。

---

[**目次**](../readme.md) に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
