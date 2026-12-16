# 注意事項

- APIキー認証またはJWT認証が各リクエストに必要です
- JWT認証は3つの方法（Authorization header、Cookie、`jwt` クエリパラメータ）で利用可能です
- 会員・視聴権APIは `X-Api-Key` ヘッダーの `fullaccess` キーのみ利用できます（GET/HEADの `/entitlements/items`・`/entitlements/skus` 候補一覧を除く）。JWT・URLのキー・`readonly` は使用できません
- `readonly` / `fullaccess` のキーはサーバーに保管し、`X-Api-Key` ヘッダーで送信してください。URLの `api_key` は例外組織の互換設定が有効な場合に限られます
- ブラウザで一覧取得や再生を行う場合は、サーバーで取得したJWTを渡してください。会員認証や視聴権の確認はアプリケーション側の要件に合わせて行います
- `embedded` は公開動画の再生JWT発行専用です。一般API・ダウンロード・JWTのリフレッシュには利用できません
- embeddedのJWT発行ではCookieを設定しません。返されたJWTを再生要求へ明示的に渡してください
- 管理画面にログインすると、JWTトークンが自動でCookieに設定されます
- fullaccess権限が必要な操作は明記されています
- ページングは最大100件まで取得可能です
- エラーが発生した場合は適切なHTTPステータスコードが返されます
- ドメインアクセス制限はAPIキー認証のみに適用され、JWT認証では制限されません
- IP／CIDR制限は `readonly` / `fullaccess` のAPIキー認証（JWT発行を含む）に適用され、embeddedとJWT認証は対象外です
