# 【応用】推論サーバーで画像の異常検知（Anomalib）を体験しよう

推論サーバー（DGX Spark）に接続し、Anomalibを使って部品の画像から異常を見つけます。
[座学で紹介したPatchCore](./01_image-recognition-overview.md)で正常品の特徴を学習し、テスト用の画像で異常が疑われる箇所をヒートマップと赤枠で確認しましょう。

## 1. 体験する内容

講師チームが用意した学習と推論のプログラムを実行し、部品の写真から異常な場所をヒートマップと赤枠で示すまでの流れを体験します。

> <img src="https://i.gyazo.com/34e9ad53fbcc7599833d9a36666d6258.png" alt="Image from Gyazo" width="450px"/>

### 1-1. PatchCore（パッチコア）のしくみ

PatchCoreは、Anomalibで使える異常検知の手法の一つです。このページで何度も出てくるので、しくみを簡単に確認しておきましょう。

- **学習**：正常品の画像を小さな区画（パッチ）に分け、区画ごとの見た目の特徴を取り出して、「正常な特徴の見本帳」として保存します。保存するのは、似た特徴を間引いた代表的なものだけです。
- **判定**：検査する画像も同じように区画に分け、区画ごとに見本帳の中でいちばん近い特徴と比べます。
- **スコア**：見本帳のどれとも似ていない区画ほど、異常らしさ（スコア）が高くなります。区画ごとのスコアを色で表したものが**ヒートマップ**です。

※ 見た目の特徴は、たくさんの画像で学習済みのモデルを使って取り出します。PatchCoreは、ニューラルネットワークを一から学習させるのではなく、見本帳を作るだけなので、ほかの多くの手法より学習が軽く済みます。

### 1-2. 事前準備：自分の受講者番号を確認しよう

1. PC の右下に貼ってあるシールの番号（`AC001` など）を確認します。  
この番号が、推論サーバーでの自分の番号（`trainee01` など）になります。

> [!NOTE]
> 以降の手順の `trainee01` は、自分の番号に読み替えてください。

## 2. ハンズオン：推論サーバーに接続しよう

### 2-1. VS Code を起動しよう

1. タスクバーの検索（スタートメニュー）に`vs`と入力します。
2. `Visual Studio Code`をクリックします。

> <img src="https://i.gyazo.com/624ebcaf562aa6698d66efaed7231b2c.png" alt="Image from Gyazo" width="450px"/>

### 2-2. 推論サーバー（dgx-spark）に接続しよう

1. 左側の`Remote Explorer`のアイコンをクリックします。
2. `SSH`の下の`dgx-spark`にマウスを合わせ、右に出る`→`（Connect in Current Window）をクリックします。

> <img src="https://i.gyazo.com/0069f46746c25e97ec4a77208e99949f.png" alt="Image from Gyazo" width="450px"/>

3. 左下に`SSH: dgx-spark`と表示されれば、接続できています。

> <img src="https://i.gyazo.com/37e9d9cce6b6e8546253517d97f94d5b.png" alt="Image from Gyazo" width="450px"/>

### 2-3. 自分の作業フォルダを開こう

1. 上部のメニューの`Terminal`をクリックします。
2. `New Terminal`をクリックします。  
画面の下にターミナルが開きます。

> <img src="https://i.gyazo.com/107e31a9d3e441b10765b9146afea392.png" alt="Image from Gyazo" width="450px"/>

3. 次のコマンドを入力し、`Enter`キーを押します。`trainee01`の部分は自分の番号にします。

```bash
code /opt/iot_ai_training/workspaces/trainee01
```

> <img src="https://i.gyazo.com/536ff6718767117d6a68ba7e8c5c2299.png" alt="Image from Gyazo" width="450px"/>

4. 新しいウィンドウが開きます。`Do you trust the authors of the files in this folder?`と表示されたら、`Trust Folder & Continue`をクリックします。  
左側に、自分の作業フォルダの中身（`step1_5_train_v2.py`など）が表示されます。

> <img src="https://i.gyazo.com/43f3112d6dcc9661c2dc1ed734c86c6f.png" alt="Image from Gyazo" width="450px"/>

## 3. ハンズオン：学習に使う画像を見てみよう

学習に使う画像は、全員共通のフォルダ（`/opt/iot_ai_training/datasets`）にあります。

1. 2-3で開いた作業フォルダのウィンドウで、上部のメニューの`Terminal`をクリックします。
2. `New Terminal`をクリックします。

> <img src="https://i.gyazo.com/ed052d5d5707b3b20c6f721c8d5e73b2.png" alt="Image from Gyazo" width="450px"/>

3. 次のコマンドを入力して、データセットのフォルダの中身を確認します。

```bash
cd /opt/iot_ai_training/datasets
ls
```

次のように表示されます。`train`（学習用）、`test_clean`・`test_harsh`（テスト用）のフォルダがあります。

```
step1_cnn_experiment.py  test_clean  test_harsh  train
```

> <img src="https://i.gyazo.com/ca23f0d03242d2a9589d7144b510715e.png" alt="Image from Gyazo" width="450px"/>

4. 次のコマンドで、データセットのフォルダを VS Code で開きます。

```bash
code .
```

5. `train`フォルダの中の、正常な画像と異常な画像をいくつか開いて見比べます。

> [!NOTE]
> 今回のPatchCoreの学習に使うのは**正常品の画像だけ**です。
>
> 学習後に、正常品と異常のある部品の画像を使って、OKとNGを分ける境目（**しきい値**）を決めます。

## 4. ハンズオン：学習と推論をしよう

学習と推論は、自分専用のコンテナ（Anomalib が入った環境）の中で行います。

### 4-1. 自分のコンテナに入ろう

1. 自分の作業フォルダのウィンドウのターミナルで、次のコマンドを入力します。`trainee01`の部分は自分の番号にします。

```bash
docker exec -it trainee01 bash
```

2. 行の先頭が`root@...:/workspace#`に変われば、コンテナの中に入れています。

> <img src="https://i.gyazo.com/0f625d2bfc0108ccfea92134cae2e16e.png" alt="Image from Gyazo" width="450px"/>

※ コンテナの中の`/workspace`は、自分の作業フォルダと同じ中身です。

### 4-2. 学習しよう

`train`フォルダの正常品の画像から特徴を取り出し、「正常な特徴の見本帳」（モデル）を作ります。

1. 次のコマンドで学習を始めます。

```bash
python3 step1_5_train_v2.py
```

※ 学習には少々時間が掛かります。プロンプト（`root@...:/workspace#`）が戻るまで待ちます。

### 4-3. 推論して結果を見よう

学習したモデル（見本帳）とテスト用の画像を比べて、OKかNGかを判定します。

1. 次のコマンドで、テスト用の画像を判定します。

```bash
python3 step1_5_infer_v2.py
```

> <img src="https://i.gyazo.com/99bf4527532441f8cb09c54f97632c3f.png" alt="Image from Gyazo" width="450px"/>

2. 左側の`patchcore_v2_heatmaps`フォルダを開き、画像をクリックします。  
1 枚の画像に、左から「元の画像」「ヒートマップ」「判定（赤枠）」が並んでいます。  
ファイル名の`NG`は異常、`OK`は正常と判定されたものです。

> <img src="https://i.gyazo.com/34e9ad53fbcc7599833d9a36666d6258.png" alt="Image from Gyazo" width="450px"/>

3. 画像の上の`Score`（異常らしさ）と`Th`（しきい値）を見比べます。`Score`が`Th`を超えると異常（NG）と判定されます。  
※ `TP:Anomaly`は、もともと異常のある画像を、正しく異常と判定できたという意味です（TPは True Positive の略）。
4. `inspection_report_v2.csv`を開き、画像ごとの判定結果を確認します。

### 4-4. 終わろう

1. ターミナルで`exit`と入力し、コンテナから出ます。
2. 左下の`SSH: dgx-spark`をクリックし、`Close Remote Connection`をクリックして、推論サーバーとの接続を切ります。

## 5. まとめ

- 正常品の画像だけで学習し、正常と違う場所を「異常」として見つけられました。

Anomalib（PatchCore）のしくみには、次の利点があります。

- **正常品の画像だけで学習できる**：不良品はめったに出ないので、画像を集めるのが大変です。正常品の画像なら、たくさん集められます。
- **初めて見る種類の異常も見つけられる**：「正常と違う」ことを手がかりにするので、学習の画像にない傷や汚れも見つけられます。
- **どこが異常かがわかる**：ヒートマップと赤枠で場所を示せるので、人が結果を確かめやすくなります。
- **学習が軽く済む**：ニューラルネットワークを一から学習させるのではなく、学習済みのモデルで特徴を取り出して見本帳を作るだけなので、ほかの多くの手法より学習が軽く済みます。
- **手元のサーバーで動かせる**：画像をクラウドに上げずに学習・推論できるので、工場の画像を外に出せない場合にも使えます。

このページの内容は以上です。

---

[**目次**](../readme.md) に戻り、全体構成を確認してから講師の指示にしたがって進めましょう。
