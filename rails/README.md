# Rails実装

Rails 8.1（API mode）/ Ruby 4.0のVanilla Rails実装です。`source_api`（注文+outbox）と`target_api`（べき等な反映）の2アプリで、Go実装とREST APIの契約を揃えています。

## 構成

- `source_api/` 注文API。`Order.create_with_outbox!`が単一トランザクションでorders+outboxへ書き込み、`OutboxRelay`（`bin/rails outbox:relay`）がローカル環境のCDC代替としてKinesisへ中継します
- `target_api/` 反映API。`ReplicatedOrder.replicate!`が`processed_events`によるべき等化と`source_seq`による順序逆行の巻き戻り防止を単一トランザクションで行います

## 前提

テストと開発にはMySQLが必要です（CIのrails-ci.ymlと同じ想定）。

```bash
docker run -d --name cdc-rails-mysql -e MYSQL_ALLOW_EMPTY_PASSWORD=true -p 3306:3306 mysql:8.0
```

## 起動（ローカル、floci環境のDBに向ける）

```bash
cd source_api
RAILS_ENV=production SECRET_KEY_BASE=$(bin/rails secret) \
  DB_HOST=127.0.0.1 DB_PORT=7001 DB_USER=app DB_PASSWORD=apppassword DB_SSL_DISABLED=1 \
  AUTH_TOKEN=local-dev-token bin/rails server -p 8081

cd target_api
RAILS_ENV=production SECRET_KEY_BASE=$(bin/rails secret) \
  DB_HOST=127.0.0.1 DB_PORT=7002 DB_USER=app DB_PASSWORD=apppassword DB_SSL_DISABLED=1 \
  AUTH_TOKEN=local-dev-token bin/rails server -p 8082

# リレー（source_api内で実行）
KINESIS_STREAM_NAME=local-cdc-stream AWS_ENDPOINT_URL=http://localhost:4566 \
  AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_REGION=ap-northeast-1 \
  (上記DB/認証環境変数と合わせて) bin/rails outbox:relay
```

使用中のAWSプロファイル（`AWS_PROFILE`の指定がなければ`default`）がSSO設定でログインが切れていると、リレーが`InvalidSSOToken`で止まります。その場合は`AWS_CONFIG_FILE=/dev/null`を足してください。

production環境ではAUTH_TOKEN未設定だと起動に失敗します（fail-closed）。トークンは起動時に読み込まれて固定され、実行中の環境変数変更では変わりません。無認証を許容するのはdevelopment/testのみで、stgを含む外部到達可能な環境では必ずRAILS_ENV=productionで起動する運用を前提とします（stg実測もproductionで実施）。

## Go実装との契約ノート

REST APIのパス・ステータスコード・JSONキー・ヘッダ意味論はGo実装と揃えています。意図的な差異は2点です。outboxペイロードとAPI応答の`created_at`はISO 8601のサブ秒精度としてのみ規定し、末尾ゼロの有無など表現の細部は実装依存です（下流はこの値に依存しません）。エラー応答は「ステータスコードと`error`キーの存在」までを契約とし、日本語メッセージの文言は実装依存です。

## 品質ゲート

```bash
make gate  # rubocop / brakeman / bundler-audit / minitest（両アプリ）
```

テストはRailsのトランザクショナルテストで分離され、正常系・異常系・境界値・エッジケースを含みます。
