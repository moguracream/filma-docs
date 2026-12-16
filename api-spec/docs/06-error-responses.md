# エラーレスポンス

### HTTPステータスコード

| HTTPステータス | 説明 |
|---|---|
| 400 | パラメータ不正（embeddedでの必須ID未指定・禁止パラメータ指定など） |
| 401 | 認証エラー（APIキー/JWTトークンが無効または未指定） |
| 403 | 権限エラー（キー・JWTの用途制限、URL認証の禁止、IP・ドメイン制限、fullaccess権限不足など） |
| 404 | リソースが見つからない |
| 409 | 現在の状態では実行不可（アップロード条件の競合、DRM化の準備未完了など） |
| 500 | サーバー内部エラー |

### APIキー・JWTの制限エラー

JSONの `error` に以下のコードが返されます。

| HTTP | error | 原因と対処 |
|---|---|---|
| 400 | `mediafile_id_required` | embeddedのJWT発行に正の整数のMediafile IDが必要です。FilmaFile IDとは区別してください |
| 400 | `embedded_token_parameter_not_allowed` | embeddedで `expires_in`、`jwt_expires_at`、`show_all` を指定しています。falseなどの値でも拒否されるため、パラメータ自体を削除してください |
| 403 | `api_key_required` | Uploads APIの開始・状態照会、登録済み動画のDRM化API、会員・視聴権API（GET/HEADのitems・skus候補一覧を除く）には、X-Api-Keyヘッダー由来のAPIキー認証が必要です |
| 403 | `fullaccess_required` | Uploads APIの開始・状態照会、登録済み動画のDRM化API、会員・視聴権API（GET/HEADのitems・skus候補一覧を除く）にはfullaccess権限のキーが必要です |
| 403 | `api_key_query_auth_disabled` | サーバー用キーのURL認証が許可されていません。`X-Api-Key` ヘッダーへ変更してください |
| 403 | `api_key_ip_access_denied` | サーバー用キーの許可IP範囲外です。接続元不明・保存された許可リストの不正も含みます |
| 403 | `media_token_playback_only` | 動画JWTで再生以外の操作を要求しています（利用できる認証方法は [認証](02-authentication.md) を参照）。 |
| 403 | `embedded_key_token_only` | embeddedキーは `POST /filmaapi/token` のみ利用できます。再生には取得したJWTを使用してください |
| 403 | `embedded_token_playback_only` | embeddedのJWTで一般API・ダウンロード・トークン情報取得・再発行・更新を呼び出しています |
| 403 | `invalid_embedded_token` | embeddedに必要な用途・組織・動画IDなどの条件を満たしていません。種類変更前のJWTではなく、embeddedキーで再取得してください |
| 403 | `embedded_key_disabled` | embeddedのキーに対応するユーザーまたは組織が無効です。管理画面で状態を確認してください |

`api_key_query_auth_disabled` と `api_key_ip_access_denied` は、有効なJWTを同時に渡しても回避できません。詳細は [認証](02-authentication.md) を参照してください。

レスポンス例:

```json
{
  "error": "api_key_query_auth_disabled",
  "message": "Use the X-Api-Key header for this API key"
}
```

### 登録済み動画のDRM化エラー

開始・状況照会の仕様は[登録済み動画のDRM化](04-endpoints.md#storage-drm)を参照してください。拒否時のJSONは`{error, message}`です。

| HTTP | error | 原因と対処 |
|---|---|---|
| 400 | `drm_not_allowed` | 新規開始時に組織でDRM化が許可されていません |
| 404 | `not_found` | 他組織・削除済み・存在しないファイル、IDなし、数字以外のIDです |
| 409 | `not_ready` | 初回エンコードが正常完了していない、または別のエンコードが未完了です。準備完了後に再実行してください |

DRM化自体が失敗した場合、状況照会はHTTP 200、`status: "failed"`と利用者向けの`error.message`を返します。もう一度開始要求を送ると再実行できます。

### JWT認証エラーの詳細レスポンス

JWT認証で期限切れやその他のエラーが発生した場合、詳細なエラー情報がJSON形式で返されます：

```json
{
  "error": "jwt_authentication_failed",
  "message": "JWT認証に失敗しました",
  "details": {
    "timestamp": "2023-12-31T23:59:59Z",
    "request_id": "a1b2c3d4",
    "action_required": "refresh_token",
    "refresh_endpoint": "/filmaapi/token"
  }
}
```

期限切れのJWTは `POST /filmaapi/token/refresh` では更新できません。`readonly` / `fullaccess` ではサーバー側でAPIキーを使って再取得してください。リフレッシュは有効期間内の動画指定なしJWTのみ利用できます。embeddedの再生JWTは有効期間内でもリフレッシュできず、再取得にはembeddedキーと `mediafile_id` が必要です。
