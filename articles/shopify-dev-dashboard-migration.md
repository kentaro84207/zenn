---
title: "YAMAP STORE の Shopify アプリを Dev Dashboard に引っ越した"
emoji: "🛍️"
type: "tech"
topics: ["Shopify", "ShopifyCLI"]
published: false
publication_name: "yamap_dev"
---
この記事はYAMAPアドベントカレンダー9日目の記事です。

https://qiita.com/advent-calendar/2026/yamap-engineers

こんにちは。YAMAPでYAMAP STOREの開発を担当している鈴木です。

YAMAP STOREはShopifyをヘッドレスで運用しています。商品・カート・注文などのデータはShopifyが持ち、ユーザーが見る画面（フロントエンド）はNext.jsで作っています。そのうえで、チェックアウト画面の拡張機能やツールをShopifyのカスタムアプリとして動かしています。2026年は、これらのアプリをDev Dashboardに移行した年でした。

この記事では、Dev Dashboardで何が変わったのか、実際に移行してみて分かった、移行とデプロイのポイントを紹介します。

## Dev Dashboard について

### Dev Dashboard とは

[Dev Dashboard](https://dev.shopify.com/dashboard/)は、Shopifyのアプリ開発者向けの管理画面です。アプリの作成・設定、アプリバージョンのリリース、開発ストアの管理、アプリの監視といった、アプリを「作って・出して・見守る」ための機能が1か所にまとまっています。

これまでの管理画面と比べてうれしかったのは、次のような点です。

- エラー率・ログが見やすい: GraphQL/RESTのエラー率がリクエスト数と並べてグラフで見られ、API呼び出し・Webhookの配信・Functionsの実行のログも30日分さかのぼれる（[Monitor app performance](https://shopify.dev/docs/apps/build/dev-dashboard/monitoring-and-logs)）
- 画面からロールバックできる: Versionsページで古いアプリバージョンを選んでReleaseすれば、前の状態に戻せる（[Deploy app versions](https://shopify.dev/docs/apps/launch/deployment/deploy-app-versions)）
- IP制限ができる: 2026年10月に追加された機能で、Admin APIへのアクセスをIP許可リストで絞れる（[changelog](https://shopify.dev/changelog/posts/restrict-admin-api-access-to-your-app-with-an-ip-allowlist)）。許可していない送信元からのリクエストは403で拒否されるので、万が一トークンが漏れても、許可した場所以外からは使えない（[IP allowlist](https://shopify.dev/docs/apps/build/dev-dashboard/ip-allowlist)）

### アプリの管理が Dev Dashboard に集約された

これまでShopifyのアプリは、作り方によって管理する場所がバラバラでした。

- Partner Dashboard: Shopify Partnersの管理画面。CLIで作るアプリ（Functionsの拡張など）はここで管理していた
- Shopifyの管理画面:「アプリを開発」から作る、自分のストア専用のアプリ（いわゆるレガシーカスタムアプリ）

この両方が、2026年11月までにDev Dashboardへ集約されました。Partner Dashboard・Dev Dashboard・CLI・管理画面のどれで作ったアプリも、Dev Dashboardの「Apps」に1つの一覧で並びます。

YAMAP STOREはどちらのアプリも使っていたので、移行は2段階になりました。

#### 1. Partner Dashboard で管理していたアプリ

Partner Dashboardのアプリと開発ストアは、すべてDev Dashboardへ移りました（[Migrate from the Partner Dashboard](https://shopify.dev/docs/apps/build/dev-dashboard/migrate-from-partners)）。既存のインストールはそのまま動きますが、アプリの作成・設定・監視はDev Dashboardで行うことになります。

YAMAP STOREでは、Functionsの拡張を持つアプリがこれにあたり、2026年2月に移行しました。extensionをCLI管理に寄せる作業が必要でした（後述）。

#### 2. 管理画面で作ったレガシーカスタムアプリ

- 2026年1月1日以降、管理画面からレガシーカスタムアプリを新しく作れなくなった（[Shopify Changelog](https://changelog.shopify.com/posts/legacy-custom-apps-can-t-be-created-after-january-1-2026)）。新しいアプリはDev Dashboardで作る
- 2026年11月には、管理画面で作った既存のカスタムアプリもDev Dashboardに表示され、そこで管理するようになった（[Shopify developer changelog](https://shopify.dev/changelog/posts/admin-created-custom-apps-are-now-built-and-managed-in-the-dev-dashboard)）

既存アプリは、インストール状態・アクセススコープ・Webhookの購読・発行済みのAdmin APIアクセストークンがそのまま引き継がれます。こちらはShopify側で移るので、ある日突然APIが使えなくなるような変更ではありませんでした。

## 移行とデプロイのポイント

### Partner Dashboard からの移行：extension の uid を紐づける

Partner Dashboardで管理していたアプリをDev Dashboardへ移すときに気をつけたいのが、extensionのuidでした。

Dev Dashboardでは、すべてのextension（Functionsなど）にuidが必要になります。Partner Dashboard上で管理していたextensionやuidのないextensionは、CLIで管理する形に移さないと新しい基盤では動きません（[公式の移行ガイド](https://shopify.dev/docs/apps/build/dev-dashboard/migrate-from-partners)）。`shopify app deploy` を実行するとuidが割り当てられ、各extensionの `shopify.extension.toml` に記録されます。

初回の移行時は、Shopifyにすでにあるextensionと、コード上のextensionを正しく紐づける必要があります。この紐づけはインタラクティブデプロイ（CLIが対話形式で「どの既存extensionに対応させるか」を聞いてくる）で行います。

移行の手順は次のとおりです。

1. Shopify CLIを最新にする

   ```bash
   npm install -g @shopify/cli@latest
   shopify version
   ```

2. Dev Dashboardの設定と `shopify.app.toml` を揃える
   - 先に `shopify app config link` を実行し、ローカルとダッシュボードの設定が一致した状態でデプロイに入る
3. インタラクティブデプロイでuidを紐づける
   - `shopify app deploy` を手元で実行し、既存のextensionとコード上のextensionを対応させる
4. 動作確認
   - 各extension（割引・配送のカスタマイズなど）がこれまでどおり動くかを確認する
5. 発生した差分をリポジトリにコミットする
   - 紐づけで `shopify.extension.toml` に追加されたuidなどの差分をコミットする
   - uidをコミットしておかないと、次のデプロイでextensionが別物として扱われるおそれがあるので、ここは忘れずに

### デプロイ：GUI 経由と CLI 経由

Dev Dashboardのアプリは「アプリバージョン」という単位でリリースします。このバージョンの作り方が2通りあります（[Deploy app versions](https://shopify.dev/docs/apps/launch/deployment/deploy-app-versions)）。

| | Dev Dashboard（GUI） | Shopify CLI（`shopify app deploy`） |
|---|---|---|
| アプリの設定 | 画面で入力した内容 | ローカルの `shopify.app.toml` |
| 拡張機能（Functions など） | 変更できない（拡張機能を含むバージョンはCLIで作る） | ローカルにある拡張機能 |

ポイントは、どちらで作ってもバージョンは「設定＋拡張機能のスナップショット」になることです。GUIでスコープなどを変えたあとに、古い `shopify.app.toml` のままCLIでデプロイすると、GUIでの変更を巻き戻してしまうおそれがあります。

設定の正をどちらに置くかをアプリごとに決めておくのが大事そうでした。

## まとめ

- Partner Dashboardのアプリも管理画面で作ったレガシーカスタムアプリも、2026年11月までにDev Dashboardへ集約された
- Dev DashboardではIP許可リストでトークンの使える場所を絞れ、エラー率やログの確認、画面からのロールバックもできる
- Partnersからの移行では、extensionのuidをインタラクティブデプロイで紐づける必要がある
- デプロイでは、設定の正をGUIとCLIのどちらに置くかを決めておくと事故が減る
