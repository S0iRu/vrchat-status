# VRChat Status Monitor Bot

VRChat のステータスを監視し、障害やメンテナンスの発生・更新・復旧を Discord に自動通知するボットです。  
VRChat 公式ステータスページ（[status.vrchat.com](https://status.vrchat.com/)、Atlassian Statuspage）から届く Webhook を Cloudflare Worker で受け取り、日本語化して Discord に転送します。

> 以前は GitHub Actions による Statuspage ポーリング（Python）や、VRChat API を直接ヘルスチェックする Worker（`health-monitor.js`）もありましたが、現在は使っていません。これらのコードは [`backup/legacy-notifiers`](https://github.com/S0iRu/vrchat-status/tree/backup/legacy-notifiers) ブランチに残しています。

## プロジェクト構成

```
.
├── worker/
│   └── index.js                     # CF Worker: Statuspage Webhook受信（日本語化してDiscord転送）
├── docs/
│   └── webhook-alternative-plan.md  # Webhook が止まった場合の代替計画（未実装）
└── .github/
    └── workflows/
        └── ci.yml                   # PR 時の Worker 構文チェック
```

## 仕組み

### `worker/index.js`

Statuspage Webhook 受信専用の Worker です。HTTP POST で Statuspage からの Webhook を受け取り、Discord Embed に変換して転送します。

Webhook 通知は以下の日本語化処理を行います。

- **本文の日本語化**: Statuspage の定型文・VRChat の常用フレーズは内蔵辞書で翻訳。辞書に無いカスタム文は Workers AI（`@cf/qwen/qwen3.8-27b`）で機械翻訳し、末尾に「（AI翻訳）」を付記。AI が未設定・失敗時は英語原文をそのまま表示。辞書は段落単位に加えて文単位でも照合し、AI にはステータスとメンテナンス予定時刻を文脈として渡す（予定を「実施中」と誤訳しないため）
- **ラベルの日本語化**: ステータス・影響度・コンポーネント名・コンポーネント状態・リージョン名を日本語表示（未知の値は英語のまま表示）
- **メンテナンス予定時間**: メンテナンス通知では開始〜終了の時間帯を Discord タイムスタンプ記法（`<t:...:f>` / `<t:...:R>`）で表示。閲覧者のタイムゾーン（日本なら JST）・言語で自動表示され、相対表示（「○時間後」等）は自動更新される
- **原文の併記**: embed 末尾の「以下原文」フィールドに英語のインシデント名・ステータス・本文をまとめて表示

再送による重複通知を防ぐため、次の対策をしています。

- **即時応答**: Statuspage は 30 秒以内に 2xx が返らないと配信失敗とみなして同じ Webhook を再送します。そのため受信したらすぐ 200 を返し、翻訳と Discord 送信は応答後（`ctx.waitUntil`）に行います。応答後の処理は約 30 秒で打ち切られるので、AI 翻訳は 20 秒でタイムアウトし、間に合わなければ英語原文で送ります
- **重複送信の抑止**: 同じ更新（インシデント ID + 更新 ID）は 1 回だけ送ります。送信済みの記録は KV（7 日間保持）に残します。KV 未設定時は同じインスタンス内のメモリだけで判定するため、取りこぼしがあり得ます

## 通知内容

すべての通知は Discord Webhook 経由の Embed メッセージで送信されます。

- **新規障害** — インシデント名、ステータス、影響度、影響コンポーネント
- **状態更新** — ステータス変化の通知
- **復旧** — インシデント解決の通知
- **メンテナンス** — 予定・実施中・完了確認中・完了の通知（予定時間帯つき）

## セットアップ

### 1. Discord Webhook URL の取得

1. Discord で通知を送りたいチャンネルの設定を開く
2. 「連携サービス」→「ウェブフック」→「新しいウェブフック」
3. 名前を設定（例: VRChat Status）し、URL をコピー

### 2. Worker のデプロイ

本番の Worker は Cloudflare ダッシュボードで管理しています（Worker 名: `vrchat-status-webhook`。リポジトリに `wrangler.toml` はありません）。

1. ダッシュボード → Workers & Pages → `vrchat-status-webhook` →「コードを編集する」
2. エディタの `worker.js` の中身を、このリポジトリの `worker/index.js` の内容で置き換える
3. 右上の「デプロイ」を押す

変数・シークレット・バインディングは Worker 側に保存されているので、コードを差し替えても消えません。

> `npx wrangler deploy worker/index.js` は `wrangler.toml` が無いため Worker 名を聞かれ、そのまま進めると**別の新しい Worker が作られてしまいます**（本番は更新されず、設定も引き継がれない）。使わないでください。

### 3. 環境変数の設定

ダッシュボード → 対象 Worker → 設定 → 変数とシークレット で `DISCORD_WEBHOOK_URL` に、1 でコピーした Discord の Webhook URL を設定してください。

### 4. シークレットパスの設定（推奨・偽装 POST 対策）

Worker の URL は認証なしで POST を受け付けるため、URL を知っていれば誰でも偽の通知を送れてしまいます。`WEBHOOK_SECRET` を設定すると、`/hook/<シークレット>` への POST のみ受け付けるようになります（それ以外は 404）。

1. ランダムな文字列を生成する

```powershell
-join ((48..57) + (97..122) | Get-Random -Count 48 | ForEach-Object { [char]$_ })
```

2. Cloudflare にシークレットとして登録する

```bash
npx wrangler secret put WEBHOOK_SECRET --name vrchat-status-webhook
```

（またはダッシュボード → 対象 Worker → Settings → Variables and Secrets で `WEBHOOK_SECRET` を追加）

3. Statuspage の Webhook 購読を新しい URL で登録し直す

   1. 過去に届いた Webhook の `meta.unsubscribe` リンク、または [status.vrchat.com](https://status.vrchat.com/) の Subscribe メニューから既存の購読を解除
   2. `https://<worker名>.<サブドメイン>.workers.dev/hook/<シークレット>` で再購読

`WEBHOOK_SECRET` 未設定の場合は従来どおり全パスで受け付けます（後方互換）。

### 5. Workers AI バインディングの設定（任意・本文の機械翻訳用）

辞書に無いカスタム文を日本語に機械翻訳する場合は、Workers AI のバインディングを追加します。

1. Cloudflare ダッシュボード → 対象 Worker → Settings → Bindings
2. 「Add」→「Workers AI」を選択し、変数名を `AI` に設定

未設定でも動作します（その場合、辞書に無い文は英語のまま表示）。Workers AI は無料プランでも1日 10,000 ニューロンの無料枠があり、本用途では十分です。無料枠超過時は課金されずリクエストが拒否され、英語原文表示にフォールバックします。

### 6. KV バインディングの設定（推奨・重複通知の抑止用）

Statuspage の再送で同じ通知が複数回届くのを確実に防ぐため、KV を設定します。

1. Cloudflare ダッシュボード → Storage & Databases → KV で名前空間を作成（名前は任意。例: `vrchat-status-notified`）
2. 対象 Worker → Settings → Bindings →「Add」→「KV namespace」を選択し、変数名を `KV`、名前空間に 1 で作ったものを指定

未設定でも動作しますが、重複判定は同じインスタンス内のメモリだけになります。

## 環境変数・バインディング（Cloudflare Worker）

| 名前 | 必須 | 用途 |
|------|------|------|
| `DISCORD_WEBHOOK_URL` | はい | Discord Webhook URL |
| `WEBHOOK_SECRET` | 推奨 | 受信パスのシークレット（設定時は `/hook/<シークレット>` のみ受け付け） |
| `AI` | 任意 | Workers AI（辞書に無い本文の機械翻訳用） |
| `KV` | 推奨 | 送信済み通知の記録（再送による重複通知の抑止） |
