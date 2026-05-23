# homebridge-plugin-dev

Homebridge プラグイン開発用の Docker 環境です。  
Docker を使って Homebridge をローカルで手軽に起動し、プラグインの開発・動作確認が行えます。

## 必要要件

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

## セットアップ

### 1. リポジトリをクローン

```bash
git clone <repository-url>
cd homebridge-plugin-dev
```

### 2. コンテナを起動

```bash
docker compose up -d
```

初回起動時は Docker イメージのダウンロードと依存パッケージのインストールが行われるため、数分かかります。

### 3. Homebridge UI にアクセス

ブラウザで http://localhost:8581 を開きます。

| 項目 | 値 |
|---|---|
| ユーザー名 | `admin` |
| パスワード | `admin` |

> ログイン後、UI の「ユーザー管理」からパスワードを変更することを推奨します。

## 主なコマンド

```bash
# コンテナをバックグラウンドで起動
docker compose up -d

# ログを確認
docker compose logs -f

# コンテナを停止
docker compose stop

# コンテナを停止して削除
docker compose down
```

## ディレクトリ構成

```
homebridge-plugin-dev/
├── docker-compose.yml       # Docker Compose 設定
├── docker/
│   └── homebridge/
│       └── Dockerfile       # カスタムイメージ用 Dockerfile（未使用）
└── homebridge/              # Homebridge データディレクトリ（ボリュームマウント）
    ├── config.json          # Homebridge 設定ファイル
    ├── auth.json            # UI 認証情報
    ├── package.json         # インストール済みプラグイン一覧
    ├── startup.sh           # コンテナ起動時に実行されるカスタムスクリプト
    └── node_modules/
        └── homebridge-my-plugin/  # ← 開発中のプラグインをここに配置
```

## プラグインの開発手順

### ステップ 1: プラグインのひな形を作成

`homebridge/node_modules/` 以下にプラグインディレクトリを作成し、雛形を生成します。
[Homebridge Plugin Template](https://github.com/homebridge/homebridge-plugin-template) を使うのが最も簡単です。

```bash
cd homebridge/node_modules
git clone <plugin-repository-url> homebridge-my-plugin
cd homebridge-my-plugin
npm install
```

または新規作成する場合：

```bash
git clone https://github.com/homebridge/homebridge-plugin-template homebridge/node_modules/homebridge-my-plugin
cd homebridge/node_modules/homebridge-my-plugin
npm install
```

`package.json` の `name` は必ず `homebridge-` で始める必要があります。

### ステップ 2: Homebridge を再起動してプラグインを認識させる

```bash
docker compose restart
```

### ステップ 3: Homebridge UI でプラグインを有効化

1. http://localhost:8581 にアクセスしてログイン
2. 「プラグイン」タブでプラグインが認識されていることを確認
3. 「設定」からプラグインの設定を追加
4. Homebridge を再起動

### ステップ 4: ログで動作確認

```bash
docker compose logs -f
```

プラグインのログが Homebridge のログに出力されます。

### ステップ 5: コードを変更して反映

プラグインのソースコードを変更した場合、Homebridge を再起動するだけで反映されます（TypeScript の場合はビルドも必要）。

```bash
# TypeScript プラグインのビルド（プラグインディレクトリで実行）
cd homebridge/node_modules/homebridge-my-plugin
npm run build

# Homebridge 再起動
docker compose restart
```

> **注意**: Homebridge UI からプラグインのインストール・更新を行うと、同名ディレクトリが上書きされる場合があります。UI から同名プラグインを操作しないよう注意してください。

### startup.sh を使ったカスタム初期化

`homebridge/startup.sh` にシェルスクリプトを記述すると、コンテナ起動のたびに root 権限で実行されます。プラグインが依存する外部パッケージのインストールなどに利用できます。

```bash
# 例: Python をインストール
apt-get update
apt-get install -y python3
```

## iPhone の Home アプリとのペアリング

### ネットワーク構成

Docker on macOS ではコンテナが直接ホストネットワークに参加できないため、Homebridge が mDNS でアナウンスする HAP サービス（`_hap._tcp`）は iPhone に届きません。
ただし Docker のポートフォワーディングにより、以下の経路で通信が成立します。

```
iPhone
↓
<Macのホスト名>.local:51318
↓
Homebridge コンテナ:51318
```

Mac のホスト名は以下のコマンドで確認できます。

```bash
scutil --get LocalHostName
# 例: MacBook-Pro-14inch → MacBook-Pro-14inch.local
```

### ペアリング手順

1. iPhone と Mac が**同じ Wi-Fi ネットワーク**に接続されていることを確認する
2. Mac のブラウザで Homebridge UI（http://localhost:8581）を開く
3. ステータス画面に表示されている QR コードを iPhone カメラでスキャンする
4. iPhone の「ホーム」アプリが自動的に起動しペアリングが始まる
5. `<Macのホスト名>.local:51318` 経由で接続が確立される

> Home アプリの「近くのアクセサリ」に Homebridge は表示されません（mDNS による HAP サービスのアナウンスがコンテナ外に届かないため）。必ず QR コードスキャンを使用してください。

## 設定

| 項目 | 値 |
|---|---|
| Homebridge UI ポート | `8581` |
| HAP ブリッジポート | `51318` |
| タイムゾーン | `Asia/Tokyo` |

ブリッジの PIN コードや username は `homebridge/config.json` で確認・変更できます。
