Welcome to the mesh-llm wiki!

## ビルド手順

### 前提条件
以下のツールがインストールされている必要があります。

- **必須ツール**:
  - `just`
  - `cmake`
  - Rust ツールチェーン（`cargo`）
  - `sccache`（リポジトリの Cargo 設定で必須）
  - `patchelf`（Linux の場合：ネイティブランタイムのパッケージングに必要）
  - `Node.js 24` + `pnpm 10` 以上（UI 開発・ビルドに必要）

> [!TIP]
> **ビルドツールの正規導入手順**
> リポジトリのクローン後、以下のコマンドを実行することで、ピン留めされた `sccache` (0.16.0) やプラットフォームごとの推奨リンカ（Linux の場合は `mold`, `lld`, `patchelf`）を一括セットアップできます。
> ```sh
> just bootstrap-build-tools
> ```

> [!NOTE]
> **sccache を利用しない場合**
> `sccache` を導入できない環境では、Cargo 設定ファイルを書き換えるのではなく、シェルの環境変数でラッパーを解除してください。
> ```sh
> export RUSTC_WRAPPER=""
> ```

---

### 手順

1. **リポジトリのクローンと移動**
   ```sh
   git clone https://github.com/jimoto-no-llm/mesh-llm.git
   cd mesh-llm
   ```

2. **依存ビルドツールのセットアップ（推奨）**
   ```sh
   just bootstrap-build-tools
   ```

3. **ビルドの実行**
   ```sh
   just
   # または
   just build
   just build backend=cpu   # CPU推論させる場合
   ```

詳しくは [CONTRIBUTING.md](https://github.com/jimoto-no-llm/mesh-llm/blob/main/CONTRIBUTING.md) を見てください.

## メッシュの起動

```sh
./target/debug/mesh-llm serve --model Qwen3-8B-Q4_K_M
./target/debug/mesh-llm serve --model Qwen3-8B-Q4_K_M --device CPU   # CPU推論させる場合
```

## メッシュへの参加

```sh
./target/debug/mesh-llm serve --join <token>
```

## Web UIを開く

メッシュを起動・参加したプロセスを動かしたまま、同じマシンのブラウザで [http://127.0.0.1:3131/](http://127.0.0.1:3131/) を開きます。`--headless` を指定した場合はWeb UIが表示されないため、Web UIを使うときはこのオプションを外してください。

### 別のマシンからSSH経由で開く

Web UIがノード内の `127.0.0.1:3131` で待ち受けている場合、手元のマシンでSSHトンネルを作ります。以下はSSH設定に `6f` が登録されている場合の例です。ほかのノードでは `6f` をそのSSH接続先に置き換えてください。

```sh
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:13131:127.0.0.1:3131 6f
```

このターミナルを開いたまま、手元のブラウザで [http://127.0.0.1:13131/](http://127.0.0.1:13131/) を開きます。終了するときはSSHトンネルのターミナルで `Ctrl+C` を押します。手元の `13131` が使用中なら、コマンドとブラウザURLの両方を別の空いているポートへ変更してください。

### 実データ（Live API）へ切り替える

画面に `carrack`・`lemony-28`・`lemony-29` などのサンプルノードが表示される場合は、データソースが **Harness（モック）** になっている可能性があります。HTTP 200で画面が開けるだけでは、実データの表示確認にはなりません。

1. 右上のメニュー（**Open navigation actions**）を開きます。
2. **Preferences** を開きます。
3. **DATA SOURCE** で **Live API** を選びます。
4. Preferencesを閉じ、**Connected peers** に自分のノード名と参加先のノードが表示されることを確認します。

メニューの **API access** でも現在のデータソースを確認できます。`test harness` と表示されている間は固定サンプルの表示です。切替設定はブラウザの同じ接続先ごとに保存されるため、別のブラウザやポートで開いた場合は再確認してください。

ノード数・モデル数は実際のメッシュ状態によって変わります。

### 表示できないときの確認

ノード上でWeb UIの待受とHTTP応答を確認します。

```sh
ss -ltn | grep ':3131'
curl -I http://127.0.0.1:3131/
```

SSHトンネルを使っている場合は、手元でも応答を確認します。

```sh
curl -I http://127.0.0.1:13131/
```

Web UIのポートを変更して起動した場合は、トンネルの転送先と確認コマンドを実際のポートに合わせてください。Live APIを選んでも実データが表示されない場合は、メッシュのプロセスとSSHトンネルが動いていること、ブラウザが上記のURLを開いていることを確認します。
