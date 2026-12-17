# エンドポイント
### パラメーター表記について

各エンドポイントのパラメーターテーブルで使用される記号の意味：

| 記号 | 意味 | 説明 |
|---|---|---|
| ✓ | 必須 | 必ず指定が必要なパラメーター |
| * | 認証必須 | 認証のため必要だが、複数の認証方法のうちいずれか1つを指定 |
| - | 任意 | 省略可能なパラメーター |

**認証パラメーターについて:**

- `api_key`と`jwt`の「\*」は認証情報が必要であることを示します。エンドポイントに対応する種類・権限のキーまたはJWTを1つ指定してください
- `readonly` / `fullaccess` のAPIキーは `X-Api-Key` ヘッダーで送信します。URLの `api_key` は例外組織で互換設定が有効な場合に限り利用できます
- 両方を同時に指定した場合は、[認証方法の優先順位](02-authentication.md)に従って処理されます
- 認証ヘッダーまたはCookieを使用する場合は、対応するクエリパラメーターは不要です：
    - `Authorization: Bearer`ヘッダー使用時 → `jwt`パラメーター不要
    - `X-Api-Key`ヘッダー使用時 → `api_key`パラメーター不要
    - `filmajwt` Cookie使用時 → `jwt`パラメーター不要

**embeddedの利用範囲:**

| 認証情報 | 利用できるエンドポイント |
|---|---|
| embedded APIキー | `POST /filmaapi/token` のみ |
| embeddedから発行したJWT | Player・DASH・HLSのGET/HEAD、HLSメディア配信、DRMライセンスのPOST |

embeddedはStorage・Customers・Entitlements・ダウンロードAPIを利用できません。再生JWTはトークン情報取得・再発行・リフレッシュにも利用できません。以下の一般APIの認証欄は、この制限を前提に読んでください。

**動画JWTの利用範囲:**

動画JWTは対象動画の再生専用で、利用範囲と403エラーの詳細は [認証](02-authentication.md) を参照してください。

### Uploads API

外部サービスのサーバーがfullaccess権限でアップロードを開始し、ブラウザはアップロード単位の短期トークンでFilmaへ直接チャンクを送信します。全チャンクがそろうと自動で結合・登録されます。完了要求は不要です。サーバーは状態を照会して、再生に使う親Mediafileの`mediafile_id`を取得します。

- 開始・状態照会はサーバー側の`X-Api-Key: <fullaccessキー>`によるAPIキー認証だけを受け付けます。APIユーザーのJWT（filmajwt Cookieを含む）やURL由来のAPIキーで認証した要求は403 `api_key_required`になります。fullaccessキーはブラウザに渡さないでください。
- チャンクのGET/POSTは`X-Upload-Token: <upload_token>`だけで認証します。APIキー・JWT認証は通りません。
- 応答はJSONです。未受信チャンクの確認に対する204だけは本文を返しません。エラーは`{"error":"コード","message":"説明"}`です。
- 応答時刻はJSTを明示したISO 8601（例：`2026-12-15T10:00:00+09:00`）です。
- 基本チャンクサイズは2MB（`2097152`バイト）固定、番号は1から、推奨同時送信数は`max_parallel: 5`です。
- **総数は切り上げではなく`max(floor(total_size / chunk_size), 1)`**です。最終チャンクのサイズは`total_size - chunk_size * (total_chunks - 1)`です。2MB未満のファイルは1チャンクとなり、2MB以上のファイルでは最終チャンクが2MB以上4MB未満になる場合があります。例えば5MB（`5242880`バイト）は2MBと3MBの2チャンクです。

#### アップロードから再生までの流れ

![利用者のブラウザ、外部サービスのサーバー、Filmaの間のやりとり](img/uploads_flow.svg)

1. サーバーがfullaccessキーでアップロードを開始し、返ってきた`upload_token`・`chunk_url`・`chunk_size`など、送信に必要な値をブラウザに渡します。fullaccessキーは渡しません。
2. ブラウザは全チャンクをFilmaへ直接送ります。動画のデータは外部サービスのサーバーを経由しません。
3. サーバーは`status`が`ready`になるまで状態を照会し、`mediafile_id`を受け取ります。
4. 公開した動画は、サーバーがembeddedキーで[再生用のJWTを発行](#jwt)して再生します。自動で公開するには、開始時に`publish_on_ready: true`を指定します。

ページの再読み込み、通信の切断、`upload_token`の期限切れのときは、サーバーが同じ`idempotency_key`・同じ条件で開始をもう一度呼びます。受信中であれば同じ`upload_id`で新しい`upload_token`が返るので、ブラウザは未受信のチャンクだけを送ります。

#### アップロード開始

```
POST /filmaapi/uploads
```

JSON本文で以下を指定します。

| パラメータ名 | 型 | 必須 | 説明 |
|---|---|---|---|
| idempotency_key | string | ✓ | 組織内で一意の冪等キー。1〜128文字 |
| folder_key | string | 条件付き | 1〜64文字。folder_idとどちらか一方だけ指定 |
| folder_id | integer | 条件付き | 自組織のフォルダID（新規開始時は有効なフォルダに限る）。folder_keyとどちらか一方だけ指定 |
| folder_name | string | - | 1〜100文字。folder_keyで新しくフォルダを作る場合の名前。省略時はfolder_key |
| filename | string | ✓ | 1〜200文字。`/`・`\`・制御文字を含まず、File.basenameと一致する表示ファイル名 |
| total_size | integer | ✓ | 総バイト数。1〜55,000,000,000 |
| encode_drm | boolean | - | DRMエンコードを指定。既定false。JSONのtrue/falseまたは文字列"true"/"false" |
| publish_on_ready | boolean | - | 作成するFilmaFileを公開にする。既定false。真偽値の形式はencode_drmと同じ |

新しい冪等キーで開始する場合、`folder_key`が自組織の有効なフォルダに一致すればそのフォルダを使用し、無ければ作成します。同時作成の競合時も同じフォルダを使用します。論理削除済みフォルダのキーは再利用できます。`folder_name`は既存フォルダを改名しません。`folder_id`に対応する有効なフォルダが自組織に無ければ404です。DRMが禁止された組織からの新規開始要求で`encode_drm: true`を指定すると400です。

新規作成は201、同じ組織・同じ`idempotency_key`で条件が一致する再要求は200です。既存行がある場合、有効なフォルダの検索・作成やDRM許可の再判定は行いません。`filename`・`total_size`・登録先フォルダ・`encode_drm`・`publish_on_ready`のどれかが違う場合は409 `idempotency_conflict`になり、フォルダは作成しません。フォルダは、`folder_id`指定なら既存行の登録先IDと、`folder_key`指定なら既存行の登録先フォルダのキー（論理削除済みも含む）と比較します。同時作成で冪等キーが競合した場合も、既存行を取得して同じ比較を行います。

条件が一致した行は失効・結合再開を確認してから応答します。受信期限切れでexpiredになった行は410です。failedの行は期限超過後もfailedのままです。内部状態がuploadingで登録先フォルダが無効・削除済み・存在しない場合は、トークンを発行せず404 `folder_not_found`を返します。有効なフォルダへの受信中アップロードには、同じ`upload_id`で新しいトークンを発行し、古いトークンを無効にします。内部状態がuploading以外ならトークンは発行せず、`upload_token`・`token_expires_at`はnullです。結合中のまま1時間以上経過した行は、全チャンクがあれば結合を再試行します。

同じ冪等キーで再要求した際、期限内のuploadingで全チャンクが保存済みなら、状態更新前に停止したものとして結合を再開します。

登録後のFilmaFileが削除済み・無効、または存在しない場合、同じ冪等キー・同じ条件での再要求には、登録先フォルダも削除済みであっても200で同じ`upload_id`、`status: "deleted"`、`upload_token: null`を返します。新しいアップロードやフォルダは作成しません。

開始要求の際に、同じ組織で`expires_at`を過ぎたアップロードのうち、次の3種類を合わせて最大20件、`expires_at`・IDの昇順で一度だけ取得して片付けます。

- uploadingの行はexpiredにし、チャンクの置き場を削除します。
- failedで片付け済みの印（`token_digest`のNULL化）がない行は、置き場ディレクトリを削除します。statusはfailedのまま、失敗工程・メッセージも保持します。
- expiredまたはregisteredで片付け済みの印がなく、`token_expires_at`も過ぎた行は、状態を変えずに置き場ディレクトリを削除します。有効なトークンによるチャンクAPIの410／200を維持するため、トークンの失効を待ちます。joiningは片付け対象にしません。

failed・expired・registeredは、置き場が残っていないことを確認し、状態が変わっていない行の`token_digest`と`token_expires_at`をNULLにして片付け済みとします。置き場が既にない場合も同様です。片付け済みの行は次回以降の候補から除外し、削除できずに置き場が残った行は再試行の対象に残します。置き場の有無にかかわらず、取得した行を20件の上限に含めます。サーバー用APIキーによる状態・エラー情報の照会は引き続き可能です。

受信中からexpiredへ変更した直後や、登録後の照会時には、従来どおり置き場を即時削除します。状態確定後に処理が中断して置き場が残っても、上記の条件を満たした後の開始要求で片付けを再試行します。

失敗時のチャンクは調査のため期限までは保持し、期限を過ぎた後の開始要求に伴う片付けで削除します。定期削除のcronはなく、期限到達と同時に削除されるわけではありません。

```bash
curl -X POST 'https://filma.biz/filmaapi/uploads' \
  -H 'X-Api-Key: YOUR_FULLACCESS_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"idempotency_key":"video-123","folder_key":"shop-001","folder_name":"サンプル店舗","filename":"movie.mp4","total_size":5242880,"encode_drm":false,"publish_on_ready":true}'
```

**応答例（201。再要求は同じ形式で200）：**

```json
{
  "upload_id": "upl_0123456789abcdef0123456789abcdef0123456789abcdef",
  "status": "uploading",
  "chunk_url": "https://filma.biz/filmaapi/chunks/upl_0123456789abcdef0123456789abcdef0123456789abcdef",
  "upload_token": "SHORT_LIVED_UPLOAD_TOKEN",
  "token_expires_at": "2026-12-16T10:00:00+09:00",
  "chunk_size": 2097152,
  "total_chunks": 2,
  "max_parallel": 5,
  "folder_id": 123,
  "expires_at": "2026-12-22T10:00:00+09:00"
}
```

`upload_id`は`upl_`に小文字英数字が続く識別子です。トークンの有効期限は発行から24時間、アップロードの受信期限は作成から7日です。再発行で受信期限は延長されません。`chunk_url`はリクエストのscheme・hostから生成します。`status`の値は後述の状態照会と共通です。

| HTTP | error | 意味 |
|---|---|---|
| 400 | invalid_params | 必須項目不足、型・長さ・ファイル名の不正、folder_keyとfolder_idの両方指定／両方省略 |
| 400 | file_too_large | total_sizeが55,000,000,000を超過 |
| 400 | drm_not_allowed | 新規開始要求で組織がDRM指定を禁止 |
| 403 | api_key_required | 認証がX-Api-Keyヘッダー由来のAPIキー認証ではない |
| 403 | fullaccess_required | アップロードの開始・状態照会にはfullaccess権限のキーが必要 |
| 404 | folder_not_found | 新規開始時に自組織の有効なフォルダが見つからない、または再要求の状態確認後もuploadingで登録先フォルダが有効でない |
| 409 | idempotency_conflict | 同じ冪等キーでアップロード条件が異なる |
| 410 | upload_expired | 冪等キーに対応するアップロードがexpiredになっている |

#### チャンクの受信状況・送信

```
GET  /filmaapi/chunks/:upload_id
POST /filmaapi/chunks/:upload_id
```

すべての要求に`X-Upload-Token`ヘッダーが必要です。トークンはSHA-256のダイジェストで照合し、有効期限も検証します。開始ユーザーまたはその組織を無効化すると、発行済みのトークンも401になります。

ブラウザからの要求では、`Origin`のホストが開始ユーザーの`api_access_domains`（改行区切り）のいずれかと完全一致、またはそのサブドメインである場合に、`access-control-allow-origin: <Origin>`と`vary: Origin`を付けます。この条件はエラー応答にも適用します。OPTIONSは共通CORSミドルウェアが処理し、`X-Upload-Token`のプリフライトを許可します。

**GET：一覧**

`chunk_number`も`resumableChunkNumber`も指定しないときは200で以下を返します。`received_chunks`は個数、`received_ranges`は両端を含む受信済み番号の連続範囲を昇順にした配列です。未受信は`[]`、結合・登録済み以降は`[[1, total_chunks]]`です。

```json
{
  "upload_id": "upl_0123456789abcdef0123456789abcdef0123456789abcdef",
  "status": "uploading",
  "chunk_size": 2097152,
  "total_chunks": 2,
  "received_chunks": 1,
  "received_ranges": [[1, 1]]
}
```

**GET：単一チャンクの確認**

`?chunk_number=N`（別名`resumableChunkNumber`）を付けると、受信済みなら200、未受信なら204（本文なし）を返します。結合中・登録済みは常に200です。番号は1〜total_chunksの整数です。

**POST：multipartで送信**

| パラメータ名 | 別名 | 必須 | 説明 |
|---|---|---|---|
| file | なし | ✓ | チャンクの実データ |
| chunk_number | resumableChunkNumber | ✓ | 1〜total_chunksの整数 |
| total_size | resumableTotalSize | - | 指定した場合は開始時のtotal_sizeとの一致が必要 |
| total_chunks | resumableTotalChunks | - | 指定した場合は開始時のtotal_chunksとの一致が必要 |

中立名と別名を両方指定して値が違う場合は400です。`file`の実サイズを番号から計算されるサイズと比較します。`resumableCurrentChunkSize`には依存せず、`resumableFilename`など表にない項目は無視します。クライアントが送ったファイル名はチャンクのパスに使用しません。

チャンクは`.upload-<upload_id>/upload<安全な拡張子>.part<番号>`へ一時名でコピーしてからrenameします。同じサイズのパートが既にあれば上書きしません。最終番号のパートが保存済みのときだけ総数を確認し、全チャンクがそろったら条件付きUPDATEで結合権を取得した要求だけが結合します。別要求が結合ロックを保持して結果が返らない場合は失敗扱いにしません。

内部状態がjoining・registeredなら保存せず200、failed・expiredなら410です。受信中のまま7日の期限を過ぎた場合も410です。結合・登録で入力検証やDB制約違反などの想定される失敗が起きた場合は失敗工程を記録し、チャンクは調査用に保持します。デッドロック・接続断など一時的なDB障害はfailedにせず、joiningのまま標準の例外処理へ伝播します。1時間以上経過した後の開始・状態照会で、全チャンクがあれば結合を再試行します。failedでは`expires_at`を過ぎると開始APIの片付けで置き場だけを削除し、failed状態とエラー情報は残します。登録には映像コーデック（vcodec）と音声コーデック（acodec）の両方が必要です。どちらかがない場合は結合時にfailed（stage: format）となります。

登録後にファイルが削除され、APIのstatusがdeletedになっても、チャンクAPIでは登録済みと同じ扱いです。有効なアップロードトークンでの送信・照会は200となり、チャンクの保存や再結合は行いません。

```bash
curl -X POST 'https://filma.biz/filmaapi/chunks/upl_0123456789abcdef0123456789abcdef0123456789abcdef' \
  -H 'X-Upload-Token: SHORT_LIVED_UPLOAD_TOKEN' \
  -F 'chunk_number=1' -F 'file=@chunk1.bin'
```

**POSTの200応答：**

```json
{
  "upload_id": "upl_0123456789abcdef0123456789abcdef0123456789abcdef",
  "chunk_number": 1,
  "total_chunks": 2,
  "status": "uploading"
}
```

POST応答に`received_chunks`は含めません。進捗はGETの一覧または状態照会で確認してください。チャンクAPIの監査ログは4xxの拒否だけを記録し、トークン検証後の拒否には組織・開始ユーザーを記録します。成功したチャンクの送信やトークン本体は記録しません。

| HTTP | error | 意味 |
|---|---|---|
| 400 | invalid_chunk | 番号の不正、file不足、実サイズ・totalの不一致、中立名と別名の不一致 |
| 401 | invalid_upload_token | トークンの不一致・期限切れ、開始ユーザーまたは組織の無効化 |
| 404 | not_found | IDなし、または存在しないupload_id |
| 410 | upload_closed | 受信期限切れ、または失敗・失効によって受付終了 |

#### アップロードの状態照会

```
GET /filmaapi/uploads/:upload_id
```

X-Api-KeyヘッダーによるAPIキー認証とfullaccess権限が必要です。APIユーザーのJWT・Cookie認証やURL由来のキーによる認証は403 `api_key_required`になります。自組織の行だけを取得し、他組織のID・存在しないID・IDなしは404 `not_found`になります。

| 応答フィールド | 内容 |
|---|---|
| upload_id | アップロードID |
| status | uploading / processing / ready / failed / expired / deleted |
| filename / total_size | 表示ファイル名／総バイト数 |
| folder_id / folder_key | 登録先フォルダID／キー（キー未設定はnull） |
| received_chunks / total_chunks | 受信済みの個数／総数。登録済みは総数と同じ |
| filma_file_id | 登録されたFilmaFileのID。登録前はnull。削除後も突き合わせ用に返す |
| mediafile_id | FilmaFileに対応する親MediafileのID。登録前またはFilmaFileが存在しない場合はnull。論理削除後も返す |
| drm | アップロード開始時のencode_drm |
| published | FilmaFileが有効（enabledがenabled）な場合だけ公開期限を考慮した公開状態。それ以外はfalse |
| error | failedのときだけ`{stage, retryable, drm, message}`。それ以外はnull |
| expires_at / created_at / updated_at | 受信期限／作成日時／更新日時。すべてJSTのISO 8601 |

登録後にStorage APIや管理画面でDRM化しても、Uploadsの`status`はreadyのまま変わらず、応答の`drm`もアップロード開始時の指定値のままです。DRM化の進行状況は[登録済み動画のDRM化](#storage-drm)で確認してください。

`status`は照会するたびに次の順序で判定します。

| 状態・条件 | APIのstatus | error |
|---|---|---|
| 受信中に受信期限を超過 | expired | null |
| 受信中または結合中 | uploading | null |
| 結合・登録に失敗 | failed | 記録した工程とメッセージ |
| 登録後にファイルが削除された | deleted（終端） | null |
| 登録後の初回エンコードが正常完了 | ready | null |
| 登録後の転送に失敗 | failed | stage: transfer、retryable: false |
| 登録後の初回エンコードに失敗 | failed | stage: encode、retryable: false |
| 登録後に上記以外 | processing | null |

`deleted`は、登録後に管理画面や`DELETE /filmaapi/storage/{id}`などでファイルが削除されたことを表す終端状態です。タスクの完了・失敗より先に判定するため、登録後のprocessing・ready・タスク失敗によるfailedからdeletedへ遷移します。`published`はfalse、`error`はnullとなり、同じ冪等キーの再要求やチャンク送信で受信中には戻りません。内部状態はregisteredのままとし、照会時にFilmaFileの有効状態から判定します。

期限内のuploadingで全チャンクが保存済みの場合も、この照会で結合を再開します。joiningのまま1時間以上経過した場合は結合中に停止したものとみなし、全チャンクがあれば結合を再試行します。どちらも結合直前に登録先フォルダが有効か確認し、無効なら結合せずfailed（stage: register、message: `アップロード先のフォルダが削除されています。`）にします。

エンコードの状態は初回アップロードに伴う処理だけで判断し、後から開始したDRM化は含めません。自動再試行の待機中・実行中はprocessingとなり、再試行後も失敗した場合はfailedとなります。

| error.stage | 原因 | retryable |
|---|---|---|
| join | チャンク不足・サイズ不一致・I/O | true |
| format | ffmpegで読めない、または必須の映像コーデック（vcodec）・音声コーデック（acodec）のどちらかがない | false |
| resolution | 幅または高さが3840pxを超える | false |
| size | サイズ上限超過 | false |
| register | 登録失敗 | false |
| transfer | 転送に失敗 | false |
| encode | 初回エンコードに失敗 | false |

`error.drm`は開始時の`encode_drm`です。`retryable`は失敗の分類であり、failedの同じ行を開始要求で受信中に戻す機能ではありません。

登録された`mediafile_id`による再生トークン発行は、既存の[JWT認証API](#jwtapi)（`POST /filmaapi/token`）を使用します。

### JWT認証API

JWTトークンの発行・情報取得・更新を行います。

#### JWTトークン発行

```
POST /filmaapi/token
```

APIキーを使用してJWTトークンを発行します。発行されたJWTトークンは、JSONレスポンスで返却されると同時に、HTTPS環境では自動的にCookieとしても設定されます。ただし `embedded` のJWTはCookieへ設定せず、JSONレスポンスだけで返します。

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー。サーバー用キーはX-Api-Keyヘッダーで指定。embeddedはクエリ指定も可能 |
| expires_in | integer | - | 3600 | 通常のJWT有効期限（秒）。最大7日間（604800秒）。embeddedでは指定不可 |
| jwt_expires_at | string | - | - | JWT有効期限をISO 8601形式で指定（expires_inより優先）。embeddedでは指定不可 |
| mediafile_id | integer | 条件付き | - | Mediafile ID（Storage APIのFilmaFile IDとは別）。指定時は対象動画の再生専用JWTを発行。embeddedでは必須。サーバー用キーでは省略可能 |
| playback_token | boolean | - | false | trueで再生時間に応じた有効期間の動画限定JWTを発行（mediafile_idが必要）。embeddedは省略しても再生専用 |

**ページ埋め込み用キー（embedded）:**

- `mediafile_id` は正の整数で必須です。同じ組織の有効・公開中の動画だけ指定できます。
- `expires_in`、`jwt_expires_at`、`show_all` の指定は400で拒否します。
- 有効期間は動画の長さ＋10%の余裕（余裕は10〜30分）、最低1時間、最大7日でサーバーが決定します。
- 現行プレイヤーの `playback_token=true` に対応します。省略しても必ず再生専用JWTを発行します。
- JWTには `api_type: embedded`、`auth_method: embed_key`、`scope: playback`、対象組織と動画を設定します。
- APIキーによるJWT発行以外の操作は403になります。発行したJWTもplayer・DASH・HLS・DRMに限定され、一般API・ダウンロード・トークン情報取得・再発行・refreshは403になります。

```bash
curl -X POST 'https://filma.biz/filmaapi/token?api_key=YOUR_EMBEDDED_KEY' \
  -d 'mediafile_id=12345&playback_token=true'
```

**認証:** APIキー認証（X-Api-Keyヘッダーまたは`api_key`クエリ）

`readonly` / `fullaccess` のクエリ認証は、移行対象として指定された例外組織で `legacy_query_auth_enabled=true` の場合だけ許可します。それ以外はHTTP 403・`api_key_query_auth_disabled` を返すため、`X-Api-Key` ヘッダーを使用してください。`embedded` のクエリ認証はこの設定の対象外です。

**リクエスト例:**

**サーバー用キーによるJWT発行（readonly / fullaccess）**

一覧取得にも使うJWTを取得する場合、`mediafile_id` は指定しません。

```bash
curl -X POST "https://filma.biz/filmaapi/token" \
  -H "X-Api-Key: YOUR_READONLY_KEY" \
  -H "Content-Type: application/json"
```

**サーバー用キーによるメディアファイル固有JWT発行**
```bash
curl -X POST "https://filma.biz/filmaapi/token" \
  -H "X-Api-Key: YOUR_READONLY_KEY" \
  -H "Content-Type: application/json" \
  -d '{"mediafile_id": 12345, "expires_in": 7200}'
```

**レスポンス例:**

**成功時（HTTP 200、上記のメディアファイル固有JWTの例）**
```json
{
  "token": "JWT_TOKEN",
  "token_type": "Bearer",
  "expires_in": 7200,
  "expires_at": 1790902800,
  "user_id": 1,
  "organization_id": 1,
  "api_type": "readonly",
  "auth_method": "api_key",
  "mediafile_id": 12345,
  "filma_signed_url_id": null
}
```

**JWTペイロード構造:**

発行されたJWTトークンには以下の情報が含まれます：

```json
{
  "user_id": 1,
  "api_type": "readonly",
  "auth_method": "api_key",
  "mediafile_id": 12345,
  "iat": 1790895600,
  "exp": 1790902800
}
```

| フィールド名 | 型 | 説明 |
|---|---|---|
| user_id | integer | ユーザーID |
| api_type | string | API権限レベル（readonly, fullaccess, embedded） |
| scope | string | embeddedの場合はplayback固定 |
| organization_id | integer | embeddedの場合は対象組織ID |
| auth_method | string | 認証方法（api_key, session_login, jwt_refresh等。embeddedはembed_key） |
| mediafile_id | integer \| null | メディアファイル固有JWT時のファイルID。指定時は対象動画の再生専用 |
| iat | integer | トークン発行時刻（UnixTimestamp） |
| exp | integer | トークン有効期限（UnixTimestamp） |

**メディアファイル固有JWT:**

- 対象動画の再生専用で、用途制限は [認証](02-authentication.md) を参照してください。
- ストリーミングやプレイヤーアクセス時に、JWTのmediafile_idとリクエストされたファイルIDが一致しない場合は基本的に403エラー
- 例外として、DASHストリーミングでは「同一親メディア配下の音声」「同一解像度の動画」に限り別IDのアクセスを許可

**JWTトークンCookie設定（HTTPS環境、embedded以外）:**
```
Set-Cookie: filmajwt=eyJhbGciOiJIUzI1NiJ9...; Expires=Mon, 01 Jan 2024 12:00:00 GMT; Path=/; Secure; HttpOnly; SameSite=Lax
```

**Cookieの特徴:**

- **自動設定**: 通常のJWT発行時にHTTPS応答へCookieを設定。embeddedはJSON応答のみで、既存のCookieを上書きしない
- **セキュリティ**: `HttpOnly`でJavaScriptからのアクセスを防止
- **SameSite=Lax**: サイト間のCookie送信を制限
- **期限**: JWTトークンと同じ有効期限
- **利便性**: 次回以降のAPIアクセスでCookie認証が利用可能

ブラウザによるCookieの保存・送信は、サイトの関係やfetchの `credentials` 設定、ブラウザのCookieポリシーにも依存します。外部サイトのiframeやfetchでCookieが送信されるとは限らないため、JWTをヘッダーまたはURLへ明示的に渡してください。

**エラー時（HTTP 401）:**
```json
{
  "error": "api_key_authentication_failed",
  "message": "API認証に失敗しました"
}
```

#### JWTトークン情報取得

```
GET /filmaapi/token
```

現在の認証情報を取得します。`readonly` / `fullaccess` のAPIキーまたは動画指定なしJWTを使用できます。embeddedのキー・JWTでは利用できません。

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| jwt | string | * | - | JWTトークン（Authorizationヘッダー、Cookie、またはクエリで指定）。APIキー認証時は不要 |
| api_key | string | * | - | サーバー用APIキー（X-Api-Keyヘッダーで指定）。JWT認証時は不要 |

**認証:** APIキー認証、動画指定なしJWT認証、またはそのCookie認証（embeddedは不可）

**リクエスト例:**

```bash
curl -H "Authorization: Bearer <jwt_token>" \
  "https://filma.biz/filmaapi/token"
```

**レスポンス例:**

**成功時（HTTP 200）**
```json
{
  "user_id": 1,
  "organization_id": 1,
  "api_type": "readonly",
  "auth_method": "jwt",
  "authenticated": true
}
```

#### JWTトークンリフレッシュ

```
POST /filmaapi/token/refresh
```

有効な `readonly` / `fullaccess` の動画指定なしJWTを使用して新しいトークンを発行します。embeddedの再生JWTは更新できません。期限切れのJWTはリフレッシュできないため、APIキーで再取得してください。

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| jwt | string | * | - | 現在のJWTトークン（Authorizationヘッダー、Cookie、またはクエリで指定） |
| expires_in | integer | - | 3600 | 新しいJWT有効期限（秒）。最大7日間（604800秒） |

**認証:** JWT認証、またはCookie認証

**リクエスト例:**

```bash
curl -X POST "https://filma.biz/filmaapi/token/refresh" \
  -H "Authorization: Bearer <current_jwt_token>" \
  -H "Content-Type: application/json"
```

**レスポンス例:**

**成功時（HTTP 200）**
```json
{
  "token": "NEW_JWT_TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "expires_at": 1790899200,
  "user_id": 1,
  "organization_id": 1,
  "api_type": "readonly",
  "auth_method": "jwt_refresh",
  "mediafile_id": null,
  "filma_signed_url_id": null,
  "refreshed_at": "2026-10-01T23:00:00Z"
}
```

### Storage API

`readonly` / `fullaccess` のAPIキーまたは動画指定なしJWTでファイルの管理と配信を行い、返される再生URLのJWTは対象動画の再生専用です。embeddedのキー・JWTでは利用できません。

登録済み動画のDRM化の開始・状況照会だけは、`X-Api-Key`ヘッダー由来のfullaccessキーが必要です。

#### 共通パラメータ

**jwt_expires_at パラメータについて:**

`jwt_expires_at`パラメータは、API応答で返されるプレイヤーURLや埋め込みコードに使用されるJWTトークンの有効期限を指定するためのパラメータです。

| 項目 | 説明 |
|---|---|
| **形式** | ISO 8601形式の日時文字列（例：`2024-12-31T23:59:59Z`） |
| **目的** | 生成されるJWTトークンの有効期限を制御 |
| **デフォルト値** | 未指定時は現在時刻+1時間 |
| **使用場面** | プレイヤーURL、埋め込みコード生成時 |

**使用例:**

```bash
# 2024年12月31日 23:59:59 UTC まで有効なJWTを含むプレイヤーURLを生成
curl -H "X-Api-Key: your_api_key" \
  "https://filma.biz/filmaapi/storage/12345?jwt_expires_at=2024-12-31T23:59:59Z"
```

**動作:**

- 指定された日時まで有効なJWTトークンが自動生成される
- 生成されたJWTは該当メディアファイルの再生専用（mediafile_id付き）
- プレイヤーURLと埋め込みコードに含まれるすべてのJWTトークンに適用
- 無効な日時形式の場合は400エラー

**注意事項:**

- 過去の日時を指定した場合、即座に期限切れとなる
- 最大有効期限は7日間（システム制限）
- JWTトークンの有効期限はストリーミング再生時間を考慮して設定することを推奨

#### 共通レスポンス項目

##### ユーザーメタデータ

Filma APIでは、管理画面で入力されたカスタムメタデータを `user_metadata` フィールドとして取得できます。

**メタデータの構造:**

```json
// メタデータが設定されている場合
{
  "user_metadata": {
    "tags": ["製品紹介", "プロモーション", "2024年春"],
    "category": "マーケティング"
  }
}

// 一部のメタデータのみ設定されている場合
{
  "user_metadata": {
    "tags": ["企業紹介"],
    "category": null
  }
}

// メタデータが未設定の場合
{
  "user_metadata": {}
}
```

**基本フィールド:**

- **`tags`**: タグの配列（未設定時は `null`）
- **`category`**: カテゴリ（未設定時は `null`）

**未設定時の動作:**

- **`user_metadata` 自体が未設定の場合**: 空のオブジェクト `{}` を返す
- **`tags` が未設定の場合**: `null` を返す
- **`category` が未設定の場合**: `null` を返す

**拡張性:**

`user_metadata` は管理画面で追加されたすべてのカスタムメタデータを自動的に含むため、将来的に新しいメタデータフィールドが追加されても、APIコードの変更なしに自動的に対応されます。

#### ファイル一覧取得

```
GET /filmaapi/storage
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |
| page | integer | - | 1 | ページ番号 |
| per_page | integer | - | 20 | 1ページあたりの件数（最大100） |
| folder_id | integer | - | - | フォルダID（指定時は該当フォルダのファイルのみ取得） |
| tags | string \| array | - | - | タグフィルタリング（指定時は該当タグを含むファイルのみ取得） |
| category | string | - | - | カテゴリフィルタリング（指定時は該当カテゴリのファイルのみ取得） |
| show_all | boolean | - | false | 全ファイル表示フラグ（fullaccess権限のみ有効） |

**認証:** APIキー認証、JWT認証、またはCookie認証のいずれか

**注意:**

- デフォルトでは公開されたファイルのみ取得
- `show_all=true`かつfullaccess権限の場合、非公開ファイルも含めて全ファイル取得

**フィルタリング機能:**

- **タグフィルタリング**: `tags`パラメータで指定されたタグのいずれかを含むファイルを取得
      - 単一タグ: `?tags=製品紹介`
      - 複数タグ: `?tags[]=製品紹介&tags[]=プロモーション`
- **カテゴリフィルタリング**: `category`パラメータで指定されたカテゴリのファイルを取得
      - 例: `?category=マーケティング`
- **複合フィルタリング**: タグとカテゴリを組み合わせてフィルタリング可能
      - 例: `?tags=製品紹介&category=マーケティング`

**レスポンス例:**

```json
{
  "items": [
    {
      "id": 12345,
      "filename": "sample_video.mp4",
      "mediafile_id": 12345,
      "folder_id": 100,
      "folder_name": "動画フォルダ",
      "created_at": "2024-01-01T10:00:00Z",
      "updated_at": "2024-01-01T10:00:00Z",
      "creator": "山田太郎",
      "updater": "山田太郎",
      "published": true,
      "published_until": "2024-12-31T23:59:00Z",
      "published_with_expiry": true,
      "published_status_text": "公開（2024/12/31 23:59まで）",
      "drm": true,
      "screen_shots": [
        "https://example.com/storage/screenshot1.jpg",
        "https://example.com/storage/screenshot2.jpg",
        "https://example.com/storage/screenshot3.jpg"
      ],
      "user_metadata": {
        "tags": ["製品紹介", "プロモーション", "2024年春"],
        "category": "マーケティング"
      }
    }
  ],
  "pagination": {
    "current_page": 1,
    "per_page": 20,
    "total_count": 150,
    "total_pages": 8
  }
}
```

**レスポンスフィールド詳細:**

| フィールド名 | 型 | 説明 |
|---|---|---|
| items | array | ファイル情報の配列 |
| items[].id | integer | ファイルの一意識別子 |
| items[].filename | string | ファイル名 |
| items[].mediafile_id | integer | メディアファイルID（プレイヤーやストリーミングで使用） |
| items[].folder_id | integer | 所属フォルダのID |
| items[].folder_name | string | 所属フォルダの名前 |
| items[].created_at | string | ファイル作成日時（ISO 8601形式） |
| items[].updated_at | string | ファイル更新日時（ISO 8601形式） |
| items[].creator | string | ファイル作成者名 |
| items[].updater | string | ファイル更新者名 |
| items[].published | boolean | 公開状態（true: 公開設定, false: 非公開設定） |
| items[].published_until | string \| null | 公開期限（ISO 8601形式、nullの場合は期限なし） |
| items[].published_with_expiry | boolean | 公開期限を考慮した実際の公開状態 |
| items[].published_status_text | string | 公開状態の表示文字列（「公開」「公開（期限付き）」「公開期限切れ」「非公開」） |
| items[].drm | boolean | DRM有無（メディアファイルまたは派生ファイルにDRMが含まれる場合はtrue） |
| items[].screen_shots | array | スクリーンショット画像のURL配列 |
| items[].user_metadata | object | 管理画面で入力されたカスタムメタデータ（未設定時は空オブジェクト `{}`） |
| items[].user_metadata.tags | array \| null | タグの配列（未設定時は `null`） |
| items[].user_metadata.category | string \| null | カテゴリ（未設定時は `null`） |
| pagination | object | ページング情報 |
| pagination.current_page | integer | 現在のページ番号 |
| pagination.per_page | integer | 1ページあたりの件数 |
| pagination.total_count | integer | 総ファイル数 |
| pagination.total_pages | integer | 総ページ数 |

#### ファイル再生情報取得

```
GET /filmaapi/storage/{id}
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |
| id | integer | ✓ | - | ファイルID |
| show_all | boolean | - | false | 全ファイル表示フラグ（fullaccess権限のみ有効） |
| jwt_expires_at | string | - | 現在時刻+1時間 | 生成されるJWTトークンの有効期限をISO 8601形式で指定 |

**認証:** APIキー認証、JWT認証、またはCookie認証のいずれか

**注意:**

- デフォルトでは公開されたファイルのみアクセス可能
- `show_all=true`かつfullaccess権限の場合、非公開ファイルもアクセス可能

**レスポンス例:**

```json
{
  "url": "https://example.com/filmaapi/player/12345?jwt=eyJhbGciOiJIUzI1NiJ9...",
  "embed_code": "<script src=\"https://example.com/dash_player/js/xcream_player.min.js\"></script>\n<link rel=\"stylesheet\" type=\"text/css\" href=\"https://example.com/dash_player/css/style.css\">\n<div id=\"video-12345\" class=\"filma-video\" data-drm=\"true\" style=\"width: 100%;\"></div>\n<script>\n  document.addEventListener('DOMContentLoaded', function() {\n    let elem = document.getElementById('video-12345');\n    if (elem == null) {\n      return;\n    }\n    if (isSafari()) {\n      elem.dataset.src = 'https://example.com/filmaapi/hls/12345.m3u8?jwt=eyJhbGciOiJIUzI1NiJ9...';\n    } else {\n      elem.dataset.src = 'https://example.com/filmaapi/dash/12345.mpd?jwt=eyJhbGciOiJIUzI1NiJ9...';\n    }\n    init_xcream_player('video-12345');\n  });\n</script>",
  "simple_embed_code": "<div id=\"video-12345\" class=\"filma-video\" data-drm=\"true\" style=\"width: 100%;\"></div>",
  "mediafile_id": 12345,
  "drm": true,
  "screen_shots": [
    "https://example.com/storage/screenshot1.jpg",
    "https://example.com/storage/screenshot2.jpg",
    "https://example.com/storage/screenshot3.jpg"
  ],
  "user_metadata": {
    "tags": ["製品紹介", "プロモーション", "2024年春"],
    "category": "マーケティング"
  }
}
```

**レスポンスフィールド詳細:**

| フィールド名 | 型 | 説明 |
|---|---|---|
| url | string | プレイヤーページのURL（JWTトークン付き） |
| embed_code | string | 完全なHTMLプレイヤー埋め込みコード（JS/CSS込み） |
| simple_embed_code | string | シンプルなHTML埋め込みコード（JS/CSSは別途読み込みが必要） |
| mediafile_id | integer | エンコード済みファイルの識別子 |
| drm | boolean | DRM有無（メディアファイルまたは派生ファイルにDRMが含まれる場合はtrue） |
| screen_shots | array | スクリーンショット画像のURL配列 |
| user_metadata | object | 管理画面で入力されたカスタムメタデータ（未設定時は空オブジェクト `{}`） |
| user_metadata.tags | array \| null | タグの配列（未設定時は `null`） |
| user_metadata.category | string \| null | カテゴリ（未設定時は `null`） |

**補足:**

- `url` / `embed_code` / `simple_embed_code` に含まれるJWTは **mediafile_id付き** で発行されます

**完全な埋め込みコード（embed_code）**: スクリプトとCSSが含まれているため、そのままページに貼り付けるだけで動作します。

**シンプルな埋め込みコード（simple_embed_code）**: HTMLの`<div>`要素のみです。以下のJavaScriptとCSSを別途HTMLに読み込む必要があります：

```html
<script src="https://filma.biz/dash_player/js/xcream_player.min.js"></script>
<link rel="stylesheet" type="text/css" href="https://filma.biz/dash_player/css/style.css">
<script>
  // 初期化処理
  document.addEventListener('DOMContentLoaded', function() {
    init_xcream_player('video-12345'); // video-{mediafile_id}を指定
  });
</script>
```

**JWT認証について**: 生成されるプレイヤーURLと埋め込みコードには、リクエストした時点でのユーザー権限に基づいた専用JWTトークンが含まれます。このJWTは該当メディアファイルのみアクセス可能で、セキュリティが強化されています。

#### ファイルメタデータ取得

```
GET /filmaapi/storage/metadata/{id}
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |
| id | integer | ✓ | - | ファイルID |
| show_all | boolean | - | false | 全ファイル表示フラグ（fullaccess権限のみ有効） |
| jwt_expires_at | string | - | 現在時刻+1時間 | 生成されるJWTトークンの有効期限をISO 8601形式で指定 |

**認証:** APIキー認証、JWT認証、またはCookie認証のいずれか

**注意:**

- デフォルトでは公開されたファイルのみアクセス可能
- `show_all=true`かつfullaccess権限の場合、非公開ファイルもアクセス可能

**レスポンス例:**

```json
{
  "id": 12345,
  "mediafile_id": 12345,
  "name": "sample_video.mp4",
  "folder_id": 100,
  "folder_name": "動画フォルダ",
  "created_at": "2024-01-01T10:00:00Z",
  "updated_at": "2024-01-01T10:00:00Z",
  "creator": "山田太郎",
  "updater": "山田太郎",
  "published": true,
  "published_until": "2024-12-31T23:59:00Z",
  "published_with_expiry": true,
  "published_status_text": "公開（2024/12/31 23:59まで）",
  "drm": true,
  "screen_shots": [
    "https://example.com/storage/screenshot1.jpg",
    "https://example.com/storage/screenshot2.jpg",
    "https://example.com/storage/screenshot3.jpg"
  ],
  "user_metadata": {
    "tags": ["製品紹介", "プロモーション", "2024年春"],
    "category": "マーケティング"
  },
  "player_data": [
     {
       "mediafile_id": 67890,
       "resolution_string": "HD 1280x720",
       "filesize_megabyte": 150.5,
       "bitrate_human": "2.5 Mbps",
       "drm": true,
       "player_url": "https://example.com/filmaapi/player/67890?jwt=eyJhbGciOiJIUzI1NiJ9...",
       "player_embedding_html": "<script src=\"https://example.com/dash_player/js/xcream_player.min.js\"></script>\n<link rel=\"stylesheet\" type=\"text/css\" href=\"https://example.com/dash_player/css/style.css\">\n<div id=\"video-67890\" class=\"filma-video\" data-drm=\"true\" style=\"width: 100%;\"></div>\n<script>\n  document.addEventListener('DOMContentLoaded', function() {\n    let elem = document.getElementById('video-67890');\n    if (elem == null) {\n      return;\n    }\n    if (isSafari()) {\n      elem.dataset.src = 'https://example.com/filmaapi/hls/67890.m3u8?jwt=eyJhbGciOiJIUzI1NiJ9...';\n    } else {\n      elem.dataset.src = 'https://example.com/filmaapi/dash/67890.mpd?jwt=eyJhbGciOiJIUzI1NiJ9...';\n    }\n    init_xcream_player('video-67890');\n  });\n</script>",
       "player_embedding_html_simple": "<div id=\"video-67890\" class=\"filma-video\" data-drm=\"true\" style=\"width: 100%;\"></div>",
       "screen_shots": [
         "https://example.com/storage/screenshot1.jpg",
         "https://example.com/storage/screenshot2.jpg",
         "https://example.com/storage/screenshot3.jpg"
       ]
     }
   ]
}
```

**レスポンスフィールド詳細:**

| フィールド名 | 型 | 説明 |
|---|---|---|
| id | integer | ファイルの一意識別子 |
| mediafile_id | integer | メディアファイルID（プレイヤーやストリーミングで使用） |
| name | string | ファイル名 |
| folder_id | integer | 所属フォルダのID |
| folder_name | string | 所属フォルダの名前 |
| created_at | string | ファイル作成日時（ISO 8601形式） |
| updated_at | string | ファイル更新日時（ISO 8601形式） |
| creator | string | ファイル作成者名 |
| updater | string | ファイル更新者名 |
| published | boolean | 公開状態（true: 公開設定, false: 非公開設定） |
| published_until | string \| null | 公開期限（ISO 8601形式、nullの場合は期限なし） |
| published_with_expiry | boolean | 公開期限を考慮した実際の公開状態 |
| published_status_text | string | 公開状態の表示文字列（「公開」「公開（期限付き）」「公開期限切れ」「非公開」） |
| drm | boolean | DRM有無（メディアファイルまたは派生ファイルにDRMが含まれる場合はtrue） |
| screen_shots | array | ファイル全体のスクリーンショット画像URL配列 |
| user_metadata | object | 管理画面で入力されたカスタムメタデータ（未設定時は空オブジェクト `{}`） |
| user_metadata.tags | array \| null | タグの配列（未設定時は `null`） |
| user_metadata.category | string \| null | カテゴリ（未設定時は `null`） |
| player_data | array | エンコード済みファイル（解像度別）の情報配列 |
| player_data[].mediafile_id | integer | エンコード済みファイルのメディアファイルID |
| player_data[].resolution_string | string | 解像度の表示文字列（例：「HD 1280x720」） |
| player_data[].filesize_megabyte | number | ファイルサイズ（MB） |
| player_data[].bitrate_human | string | ビットレートの人間が読める形式（例：「2.5 Mbps」） |
| player_data[].drm | boolean | DRM有無（該当メディアファイルのDRM状態） |
| player_data[].player_url | string | 該当解像度ファイルのプレイヤーページURL（JWTトークン付き） |
| player_data[].player_embedding_html | string | 該当解像度ファイル用の完全な埋め込みHTMLコード（JS/CSS込み） |
| player_data[].player_embedding_html_simple | string | 該当解像度ファイル用のシンプルな埋め込みHTMLコード（JS/CSSは別途読み込みが必要） |
| player_data[].screen_shots | array | 該当解像度ファイルのスクリーンショット画像URL配列 |

**player_dataについて:**

- `player_data[].player_url` / `player_data[].player_embedding_html` に含まれるJWTは **mediafile_id付き** で発行されます
- 音声のみのファイルは含まれません
- 動画ファイルのみが対象となります
- 解像度の低い順から配列に格納されます

#### ストレージ情報取得

```
GET /filmaapi/storage/metadata
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |

**認証:** APIキー認証、JWT認証、またはCookie認証のいずれか

**レスポンス:**
```json
[]
```

*注: 現在は空の配列を返します。*

#### メタデータオプション取得

```
GET /filmaapi/storage/metadata_options
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |
| show_all | boolean | - | false | 全ファイル表示フラグ（fullaccess権限のみ有効） |

**認証:** APIキー認証、JWT認証、またはCookie認証のいずれか

**注意:**

- デフォルトでは公開されたファイルのみ対象
- `show_all=true`かつfullaccess権限の場合、非公開ファイルも含めて全ファイル対象
- メタデータが設定されているファイルのみを対象として集計

**レスポンス例:**

```json
{
  "total_files_with_metadata": 25,
  "metadata_keys": {
    "tags": {
      "count": 15,
      "unique_values": ["製品紹介", "プロモーション", "企業紹介", "2024年春", "マーケティング"],
      "total_unique_values": 5
    },
    "category": {
      "count": 12,
      "unique_values": ["マーケティング", "教育", "エンターテイメント", "技術"],
      "total_unique_values": 4
    },
    "priority": {
      "count": 8,
      "unique_values": ["高", "中", "低"],
      "total_unique_values": 3
    },
    "department": {
      "count": 6,
      "unique_values": ["営業部", "マーケティング部", "開発部"],
      "total_unique_values": 3
    }
  }
}
```

**レスポンスフィールド詳細:**

| フィールド名 | 型 | 説明 |
|---|---|---|
| total_files_with_metadata | integer | メタデータが設定されているファイルの総数 |
| metadata_keys | object | 動的に収集されたメタデータキーの詳細情報 |
| metadata_keys.{key} | object | 各メタデータキーの詳細情報 |
| metadata_keys.{key}.count | integer | そのキーが使用されているファイル数 |
| metadata_keys.{key}.unique_values | array | そのキーのユニークな値の配列（アルファベット順） |
| metadata_keys.{key}.total_unique_values | integer | そのキーのユニークな値の総数 |

#### フォルダ一覧取得

```
GET /filmaapi/storage/folders
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |

**認証:** APIキー認証、JWT認証、またはCookie認証のいずれか

**レスポンス例:**

```json
[
  {
    "id": 100,
    "name": "動画フォルダ",
    "created_at": "2024-01-01T10:00:00Z",
    "updated_at": "2024-01-01T10:00:00Z",
    "creator": "山田太郎",
    "updater": "山田太郎"
  },
  {
    "id": 101,
    "name": "教育動画",
    "created_at": "2024-01-02T11:00:00Z",
    "updated_at": "2024-01-02T11:00:00Z",
    "creator": "佐藤花子",
    "updater": "佐藤花子"
  }
]
```

**レスポンスフィールド詳細:**

| フィールド名 | 型 | 説明 |
|---|---|---|
| id | integer | フォルダの一意識別子 |
| name | string | フォルダ名 |
| created_at | string | フォルダ作成日時（ISO 8601形式） |
| updated_at | string | フォルダ更新日時（ISO 8601形式） |
| creator | string | フォルダ作成者名 |
| updater | string | フォルダ更新者名 |

#### フォルダ詳細取得

```
GET /filmaapi/storage/folders/{id}
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |
| id | integer | ✓ | - | フォルダID |

**認証:** APIキー認証、JWT認証、またはCookie認証のいずれか

**レスポンス例:**

```json
{
  "id": 100,
  "name": "動画フォルダ",
  "created_at": "2024-01-01T10:00:00Z",
  "updated_at": "2024-01-01T10:00:00Z",
  "creator": "山田太郎",
  "updater": "山田太郎"
}
```

**レスポンスフィールド詳細:**

| フィールド名 | 型 | 説明 |
|---|---|---|
| id | integer | フォルダの一意識別子 |
| name | string | フォルダ名 |
| created_at | string | フォルダ作成日時（ISO 8601形式） |
| updated_at | string | フォルダ更新日時（ISO 8601形式） |
| creator | string | フォルダ作成者名 |
| updater | string | フォルダ更新者名 |

#### ファイルアップロード

ファイルのアップロードは、Storage APIではなく[Uploads API](#uploads-api)で行います。

- 開始：`POST /filmaapi/uploads`
- チャンクの送信：`/filmaapi/chunks/:upload_id`
- 状態の照会：`GET /filmaapi/uploads/:upload_id`

`POST /filmaapi/storage`は提供していません（404を返します）。

<a id="storage-drm"></a>

#### 登録済み動画のDRM化

登録済みのDRMなし動画を、全解像度のDRM付き動画へ作り直します。管理画面の「DRM化する」と同じ処理です。

- **元に戻せません。** 完了すると、DRMなしの配信ファイルとダウンロード用mp4が削除されます。
- 削除されるのはエンコード済みのファイルだけで、元の動画ファイルは暗号化されずに残り、権限があればDownload API（`GET /filmaapi/download/{親のmediafile_id}`）で取得できます。
- 完了するまでは、今のDRMなしの動画を再生できます。
- 親の`mediafile_id`は変わりません。ファイルメタデータ取得（`GET /filmaapi/storage/metadata/{id}`）で得た解像度別の`player_data[].mediafile_id`は変わるため、完了後に取り直してください。
- 新しいアップロードより処理の優先度が低く、混雑時は開始まで待つ場合があります。
- [Uploads API](#uploads-api)の`status`はreadyのままで、応答の`drm`もアップロード時の指定値のままです。DRM化の状態は以下の状況照会で確認してください。
- 同じファイルに再送・同時送信しても二重に開始しません。DRM化に失敗した場合は、再度POSTしてやり直せます。

**認証・対象:**

開始・状況照会とも、サーバー側から`X-Api-Key: <fullaccessキー>`を送信してください。APIユーザーJWT（filmajwt Cookieを含む）やURL由来のAPIキーによる認証は利用できません。fullaccessキーはブラウザに渡さないでください。既存のIP・ドメイン制限、キー・JWTの用途制限も適用されます。

自組織の削除されていないファイルが対象です。非公開・公開期限切れのファイルも、`show_all`なしで利用できます。URLのIDはFilmaFile IDです。Mediafile IDとは区別してください。

##### DRM化の開始

```text
POST /filmaapi/storage/drm/{filma_file_id}
```

リクエスト本文は不要です。初回エンコードが正常完了し、ほかのエンコードが処理中でない動画を開始できます。新規受付は202、すでにprocessingまたはreadyなら200で現在の状態を返します。処理中・完了済みの判定を先に行い、新規開始が必要な場合に組織のDRM許可、動画の準備状況の順で確認します。

```bash
curl -X POST 'https://filma.biz/filmaapi/storage/drm/12345' \
  -H 'X-Api-Key: your_fullaccess_api_key'
```

受付時の応答例（202）:

```json
{
  "filma_file_id": 12345,
  "mediafile_id": 67890,
  "status": "processing",
  "error": null
}
```

##### DRM化の状況照会

```text
GET /filmaapi/storage/drm/{filma_file_id}
```

成功時は200です。状態がfailedでも、照会自体のHTTPステータスは200になります。

変換中は、Storage APIの再生情報・メタデータの`drm`が、完了前にtrueになることがあります。完了の判定には、この状況照会の`status`がreadyになったことを確認してください。

```bash
curl 'https://filma.biz/filmaapi/storage/drm/12345' \
  -H 'X-Api-Key: your_fullaccess_api_key'
```

| 応答フィールド | 型 | 内容 |
|---|---|---|
| filma_file_id | integer | 対象のFilmaFile ID |
| mediafile_id | integer | 対象の親Mediafile ID |
| status | string | 下表のDRM状態 |
| error | object / null | failedのときだけ`{ "message": "DRM化に失敗しました。もう一度実行できます。" }`。それ以外はnull。内部ログは含みません |

状態は表の上から順に判定します。

| status | 意味 |
|---|---|
| processing | DRM付き動画の作成が待機中・実行中・自動再試行中。アップロード時のDRM指定による処理も含みます。一部の解像度だけ完成していてもprocessingです |
| ready | DRM付きの動画が利用可能で、DRMの処理が残っておらず、直近のDRM付き動画の作成も失敗していません |
| failed | 直近のDRM化が失敗しています。DRMなしの動画はそのまま再生でき、POSTで再実行できます |
| none | 上記以外。DRM付きの動画はまだありません |

`ready`はDRM化が済んでいることを示し、再生できることは示しません。組織でDRMが許可されていない場合は、`ready`でも再生は403（理由コード`drm_not_allowed`）になります。

##### DRM化APIのエラー

拒否時は`{ "error": "コード", "message": "説明" }`を返します。

| HTTP | error | 原因・対処 |
|---|---|---|
| 400 | drm_not_allowed | 新規開始時に組織でDRM化が許可されていません |
| 403 | api_key_required | X-Api-Keyヘッダー由来のAPIキー認証が必要です |
| 403 | fullaccess_required | fullaccess権限のキーが必要です |
| 404 | not_found | 他組織・削除済み・存在しないファイル、IDなし、数字以外のID。公開状態はこの判定に影響しません |
| 409 | not_ready | 初回エンコードが未開始・未完了・失敗、または別のエンコードが未完了です |

共通認証で先に拒否される場合のコードは[エラーレスポンス](06-error-responses.md)を参照してください。動画JWTでは403 `media_token_playback_only`になります。

#### ファイル削除

```
DELETE /filmaapi/storage/{id}
```

**権限:** fullaccess権限が必要

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |
| id | integer | ✓ | - | ファイルID |

**認証:** APIキー認証、JWT認証、またはCookie認証のいずれか

**レスポンス例:**

```json
{
  "id": 12345,
  "status": "deleted",
  "filename": "sample_video.mp4"
}
```

**レスポンスフィールド詳細:**

| フィールド名 | 型 | 説明 |
|---|---|---|
| id | integer | 削除されたファイルの識別子 |
| status | string | 削除ステータス（常に「deleted」） |
| filename | string | 削除されたファイル名 |

**削除について:**

- 削除されたファイルは、通常のAPI呼び出しでは取得できなくなります
- 削除されたファイルは、配信対象外として扱われます

### Player API

動画プレイヤーの表示を行います。embeddedの場合は先に `POST /filmaapi/token` で再生JWTを取得し、そのJWTを渡してください。APIキーによる直接再生はできません。embeddedのJWTはプレイヤーや配信処理で期限を延長しません。

#### プレイヤー表示

```
GET /filmaapi/player/{id}
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |
| id | integer | ✓ | - | エンコードファイルID |
| show_all | boolean | - | false | 全ファイル表示フラグ（fullaccess権限のみ有効） |

**認証:** APIキー認証、JWT認証、またはCookie認証のいずれか

**エンコードファイルIDについて:**

- `GET /filmaapi/storage/{id}`の`mediafile_id`フィールドで取得可能
- ファイルメタデータ取得の`player_data[].player_url`からも確認可能

**レスポンス:**

- HTMLプレイヤー画面

**注意:**

- デフォルトでは公開されたファイルのみアクセス可能
- `show_all=true`かつfullaccess権限の場合、非公開ファイルもアクセス可能
- HTMLプレイヤー画面の返却成功はアクセスログへ記録されません。認証・公開状態・視聴権の確認で拒否された場合だけ、`player`種別の拒否ログとして記録されます
- 期限付きURLから再生継続用JWTへ交換した場合は、元の期限付きURL IDを引き継ぎ、後続のルートMPD/HLSアクセスを期限付きURL経由として記録します
- DRMを利用できない組織（Standardプランなど）のDRM付き動画は、Player・DASH・HLSのいずれも403（理由コード`drm_not_allowed`）を返し、再生できません。DRMなしの動画は再生できます

### Download API

ファイルのダウンロード先となる署名付きURLへリダイレクトします。embeddedのキー・JWTでは利用できません。

APIキー、動画指定なしJWT、会員JWT、ダウンロード用の期限付きURLで行い、ストリーミング用の期限付きURLは使用できません。

```
GET /filmaapi/download/{id}
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |
| id | integer | ✓ | - | メディアファイルID |

**認証:** APIキー認証、JWT認証、またはCookie認証のいずれか

**レスポンス:**

- 認証成功時は署名付きダウンロードURLへのHTTP 302リダイレクト

**アクセスログ:**

- 署名付きダウンロードURLを生成し、HTTP 302リダイレクトを確定した時点で`download`種別の「成功」として記録されます
- 読み取り可能なStorageがなくダウンロード先を生成できない場合は「失敗」として記録されます
- ブラウザでのキャンセルや保存ダイアログの操作はサーバーから確認できないため、ファイルが実際にクライアント端末へ保存されていない場合も「成功」として記録されます

### DASH API

DASH形式での動画配信を行います。

ルートMPDのGETは、通常のプレイヤー画面と埋め込みHTML・APIのどの経路でもプレイヤー入口として1件記録されます。`/filmaapi/player`はHTML表示成功を記録せず、マニフェストへ到達する前の拒否だけを記録します。

#### DASH配信

```
GET /filmaapi/dash/{id}.mpd
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |
| id | integer | ✓ | - | エンコードファイルID |
| show_all | boolean | - | false | 全ファイル表示フラグ（fullaccess権限のみ有効） |

**認証:** APIキー認証、JWT認証、またはCookie認証のいずれか

**エンコードファイルIDについて:**

- `GET /filmaapi/storage/{id}`の`mediafile_id`フィールドで取得可能
- ファイルメタデータ取得の`player_data[].player_url`からも確認可能

**注意:**

- デフォルトでは公開されたファイルのみアクセス可能
- `show_all=true`かつfullaccess権限の場合、非公開ファイルもアクセス可能

### HLS API

HLS形式での動画配信を行います。

ルートのHLSマスタープレイリストGETは、通常のプレイヤー画面と埋め込みHTML・APIのどの経路でもプレイヤー入口として1件記録されます。`/filmaapi/player`のHTML表示成功、HLSメディアプレイリスト、HEADは記録対象外です。

#### HLS配信

```
GET /filmaapi/hls/{id}.m3u8
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |
| id | integer | ✓ | - | エンコードファイルID |
| show_all | boolean | - | false | 全ファイル表示フラグ（fullaccess権限のみ有効） |

**認証:** APIキー認証、JWT認証、またはCookie認証のいずれか

#### HLSメディア配信

```
GET /filmaapi/hls/media/{id}.m3u8
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |
| id | integer | ✓ | - | エンコードファイルID |
| show_all | boolean | - | false | 全ファイル表示フラグ（fullaccess権限のみ有効） |

**認証:** APIキー認証、JWT認証、またはCookie認証のいずれか

#### HLSヘッダー取得

```
HEAD /filmaapi/hls/{id}.m3u8
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |
| id | integer | ✓ | - | エンコードファイルID |
| show_all | boolean | - | false | 全ファイル表示フラグ（fullaccess権限のみ有効） |

**認証:** APIキー認証、JWT認証、またはCookie認証のいずれか

**エンコードファイルIDについて（HLS API共通）:**

- `GET /filmaapi/storage/{id}`の`mediafile_id`フィールドで取得可能
- ファイルメタデータ取得の`player_data[].player_url`からも確認可能

**注意（HLS API共通）:**

- デフォルトでは公開されたファイルのみアクセス可能
- `show_all=true`かつfullaccess権限の場合、非公開ファイルもアクセス可能

### DRMライセンス API

DRM（Widevine/FairPlay/PlayReady）ライセンスの取得を行います。
Filma APIキー認証またはJWT認証が必要です。

Widevine・FairPlayライセンス要求がFilmaサーバー内で失敗した場合は、`[Filma][DRM_LICENSE_FAILURE]`タグ、DRM方式、処理段階、固定理由コード、HTTP状態、認証済みのMediafile・組織・会員ID、アクセス先URL、送信元IPアドレスをEgalite技術ログへ記録します。Widevineのライセンス発行段階（`phase=license_issuance`）で`license_server_rejected`または`license_data_missing`となった場合は、固定理由コードの直後に要求種別（`request_type=certificate`は証明書要求、`request_type=license`はライセンス要求）を追加します。Widevineライセンスサーバーが拒否した場合は、サーバーが返した状態コード（`server_status`、英数字と`_`のみ・最大64文字）をHTTP状態の直後に追加します。状態コードの英数字と`_`以外は`_`に置換し、未設定または空の場合は`missing`を記録します。この状態コードのみを抽出して記録し、JWT、APIキー、ライセンス要求・応答本文、URLのクエリ文字列は記録しません。DRM失敗はアクセス解析の成否には反映しません。現在のプレイヤーが外部ライセンスサーバーへ直接要求するPlayReadyと、Filmaサーバーへ到達しないクライアント側エラーは記録対象外です。

**DRMを利用できない組織（DRMライセンス共通）:**

- 動画が所属する組織でDRMが許可されていない場合（Standardプランなど）は、ライセンスを発行せず403（理由コード`drm_not_allowed`）を返します。PlayReadyは`authorization`が`false`のXMLを返します

**JWTのmediafile_idについて（DRMライセンス共通）:**

- JWTに`mediafile_id`が含まれている場合は、原則として同一IDのメディアのみ許可されます
- ただし、親メディアのJWTは同一親配下のDASH子メディアに限り許可されます
- 子メディアのJWTは音声トラックは常に許可され、動画は同一解像度のみ許可されます

#### Widevineライセンス

```
POST /filmaapi/license/widevine
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |

**リクエストボディ:**

- Widevineライセンス要求（バイナリ）
- 証明書要求も同じエンドポイントで処理されます

**レスポンス:**

- ライセンス（バイナリ）

**注意:**

- 認証情報（api_key / jwt）を付与しない場合は401になります

#### FairPlayライセンス（FPS）

```
POST /filmaapi/license/fps
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| KID | string | ✓ | - | キーID |
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |

**リクエストボディ:**

- `spc`（フォーム形式）を送信します

**レスポンス:**

- CKC（バイナリ）

**注意:**

- 認証情報（api_key / jwt）を付与しない場合は401になります
- KID未指定の場合は400になります

#### PlayReadyライセンス

```
GET /filmaapi/license/playready
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
|---|---|---|---|---|
| key_id | string | ✓ | - | メディアファイルのキーID |
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |

**レスポンス:**

- ライセンス情報（XML）
- `Content-Type: text/xml; charset=UTF-8`

**注意:**

- 認証情報（api_key / jwt）を付与しない場合は401になります
- `key_id` 未指定の場合はXML形式のエラー（HTTP 400）を返します

### Customers API

#### 会員一覧取得

```
GET /filmaapi/customers
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
| --- | --- | --- | --- | --- |
| X-Api-Key（ヘッダー） | string | ✓ | - | fullaccess キー |
| page | integer | - | 1 | ページ番号 |
| per_page | integer | - | 20 | 1ページあたりの件数（最大100） |
| query | string | - | - | 氏名・メールアドレスでの部分一致検索 |
| status | string | - | - | `enabled` / `disabled` などの状態 |

**認証:** `X-Api-Key` ヘッダーの fullaccess キーのみ。JWT・URL のキー・readonly は不可。

**レスポンス例:**

```json
{
  "records": [
    {
      "id": 123,
      "email": "user@example.com",
      "name": "田中 太郎",
      "status": "enabled",
      "created_at": "2025-11-10T12:00:00Z",
      "updated_at": "2025-11-12T09:30:00Z"
    }
  ],
  "pagination": {
    "current_page": 1,
    "per_page": 20,
    "total_count": 52,
    "total_pages": 3
  }
}
```

**レスポンスフィールド詳細:**

| フィールド名 | 型 | 説明 |
| --- | --- | --- |
| records | array | 会員レコードの配列 |
| records[].id | integer | 会員ID |
| records[].email | string | メールアドレス |
| records[].name | string | 氏名 |
| records[].status | string | `enabled` / `disabled` などの状態 |
| records[].created_at | string | 作成日時（ISO8601） |
| records[].updated_at | string | 更新日時（ISO8601） |
| pagination | object | ページング情報 |
| pagination.current_page | integer | 現在のページ番号 |
| pagination.per_page | integer | 1ページあたりの件数 |
| pagination.total_count | integer | 全件数 |
| pagination.total_pages | integer | 総ページ数 |

#### 会員詳細取得

```
GET /filmaapi/customers/{id}
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
| --- | --- | --- | --- | --- |
| X-Api-Key（ヘッダー） | string | ✓ | - | fullaccess キー |
| id | integer | ✓ | - | 対象会員ID |

**認証:** `X-Api-Key` ヘッダーの fullaccess キーのみ。JWT・URL のキー・readonly は不可。

**レスポンス例:**

```json
{
  "id": 123,
  "email": "user@example.com",
  "name": "田中 太郎",
  "status": "enabled",
  "created_at": "2025-11-10T12:00:00Z",
  "updated_at": "2025-11-12T09:30:00Z",
  "notes": "VIP顧客",
  "shop_memberships": [
    {
      "shop_id": 1,
      "shop_name": "Filmaショップ",
      "expires_at": null
    }
  ]
}
```

**レスポンスフィールド詳細:**

| フィールド名 | 型 | 説明 |
| --- | --- | --- |
| id | integer | 会員ID |
| email | string | メールアドレス |
| name | string | 氏名 |
| status | string | `enabled` / `disabled` などの状態 |
| created_at / updated_at | string | 作成・更新日時（ISO8601） |
| notes | string | メモ |
| shop_memberships | array | 所属ショップ情報 |
| shop_memberships[].shop_id | integer | ショップID |
| shop_memberships[].shop_name | string | ショップ名 |
| shop_memberships[].expires_at | string | 所属期限（ISO8601 / null） |

#### 会員作成（デフォルトショップ所属）

```
POST /filmaapi/customers
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
| --- | --- | --- | --- | --- |
| X-Api-Key（ヘッダー） | string | ✓ | - | fullaccess キー |

**パラメータ（JSON Body）:**

| フィールド名 | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| email | string | ✓ | 会員のメールアドレス（組織内で一意） |
| name | string | ✓ | 会員名 |
| notes | string | - | 管理用メモ |

**認証:** `X-Api-Key` ヘッダーの fullaccess キーのみ。JWT・URL のキー・readonly は不可。

**処理内容:**

- 指定されたメールアドレス・氏名で会員を作成（既存メールはエラー）
- 組織のデフォルトショップに会員を所属させる（設定がない場合はエラー）
- 会員向けマイページのURLを生成して返却

**レスポンス例:**

```json
{
  "customer": {
    "id": 789,
    "email": "user@example.com",
    "name": "田中 太郎",
    "status": "enabled",
    "created_at": "2025-11-12T03:00:00Z",
    "shop_memberships": [
      { "shop_id": 45, "shop_name": "Tokyo Shop", "expires_at": null }
    ]
  },
  "customer_portal_url": "https:/filma.biz/filmacustomer?shop_id=45"
}
```

**レスポンスフィールド詳細:**

| フィールド名 | 型 | 説明 |
| --- | --- | --- |
| customer | object | 生成された会員情報（会員詳細取得と同じフィールド） |
| customer_portal_url | string | 会員がログインするためのマイページURL |

**エラーレスポンス例:**

| ステータス | メッセージ | 説明 |
| --- | --- | --- |
| 400 | `default_shop_required` | 組織にデフォルトショップが設定されていない |
| 422 | `email_taken` | 同じメールアドレスの会員が既に存在 |


#### 会員向け視聴権一覧

```
GET /filmaapi/customers/entitlements/{id}
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
| --- | --- | --- | --- | --- |
| X-Api-Key（ヘッダー） | string | ✓ | - | fullaccess キー |
| id | integer | ✓ | - | 対象会員ID |

**認証:** `X-Api-Key` ヘッダーの fullaccess キーのみ。JWT・URL のキー・readonly は不可。

**レスポンス例:**

```json
{
  "records": [
    {
      "id": 789,
      "scope_type": "item",
      "item_id": 123,
      "status": "active",
      "starts_at": "2025-11-12T00:00:00Z",
      "expires_at": null,
      "source": "manual"
    }
  ]
}
```

**レスポンスフィールド詳細:**

| フィールド名 | 型 | 説明 |
| --- | --- | --- |
| id | integer | 視聴権ID |
| scope_type | string | `sku` / `item` / `shop` のいずれか |
| item_id / sku_id / shop_id | integer | 対象ID（scopeに応じてセット） |
| customer_id | integer | 対象会員ID |
| status | string | 視聴権の状態 |
| starts_at / expires_at | string | 開始・終了日時（ISO8601） |
| source | string | 付与理由 |
| notes | string | メモ |

#### 視聴権の手動付与

```
POST /filmaapi/customers/entitlements/{id}
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
| --- | --- | --- | --- | --- |
| X-Api-Key（ヘッダー） | string | ✓ | - | fullaccess キー |
| id | integer | ✓ | - | 対象会員ID |

**パラメータ（JSON Body）:**

| フィールド名 | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| scope_type | string | ✓ | `sku` / `item` / `shop` |
| sku_id / item_id / shop_id | integer | scopeに応じて | 付与対象ID |
| starts_at | string | - | ISO8601形式の開始日時 |
| expires_at | string | - | ISO8601形式の終了日時 |
| status | string | - | 初期状態（デフォルト: `active`） |
| source | string | - | 付与理由（デフォルト: `manual`） |
| notes | string | - | メモ |

**認証:** `X-Api-Key` ヘッダーの fullaccess キーのみ。JWT・URL のキー・readonly は不可。

**レスポンス例:**

```json
{
  "id": 790,
  "scope_type": "item",
  "item_id": 123,
  "sku_id": null,
  "shop_id": null,
  "customer_id": 456,
  "status": "active",
  "starts_at": "2025-11-12T00:00:00Z",
  "expires_at": null,
  "source": "manual",
  "notes": "テスト付与"
}
```

※ レスポンスは「視聴権の詳細取得」と同じフィールドを返却します。



### Entitlements API

#### 視聴プラン一覧検索

```
GET /filmaapi/entitlements/items
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
| --- | --- | --- | --- | --- |
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |
| q | string | - | - | 視聴プラン名またはIDでの検索文字列 |

**認証:** APIキー認証または管理者JWT認証

**レスポンス例:**

```json
{
  "records": [
    {
      "id": 123,
      "label": "夏のドキュメンタリー",
      "detail": "状態: enabled / SKU数: 2 / 更新: 2025/11/12 14:35"
    }
  ]
}
```

**レスポンスフィールド詳細:**

| フィールド名 | 型 | 説明 |
| --- | --- | --- |
| id | integer | 視聴プランID |
| label | string | 視聴プラン名 |
| detail | string | 状態・SKU数・更新日時を含む説明テキスト |

#### SKU一覧検索

```
GET /filmaapi/entitlements/skus
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
| --- | --- | --- | --- | --- |
| api_key | string | * | - | APIキー（JWT認証時は不要） |
| jwt | string | * | - | JWTトークン（APIキー認証時は不要） |
| item_id | integer | - | - | 絞り込み対象の視聴プランID |
| q | string | - | - | SKU名またはIDでの検索文字列 |

**認証:** APIキー認証または管理者JWT認証

**レスポンス例:**

```json
{
  "records": [
    {
      "id": 456,
      "label": "HD 1080p",
      "detail": "夏のドキュメンタリー / 1200 JPY / 状態: enabled"
    }
  ]
}
```

**レスポンスフィールド詳細:**

| フィールド名 | 型 | 説明 |
| --- | --- | --- |
| id | integer | SKU ID |
| label | string | SKU名 |
| detail | string | 対象視聴プラン名、価格、状態などを含む説明テキスト |

#### 視聴権の詳細取得

```
GET /filmaapi/entitlements/{id}
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
| --- | --- | --- | --- | --- |
| X-Api-Key（ヘッダー） | string | ✓ | - | fullaccess キー |
| id | integer | ✓ | - | 対象視聴権ID |

**認証:** `X-Api-Key` ヘッダーの fullaccess キーのみ。JWT・URL のキー・readonly は不可。

**レスポンス例:**

```json
{
  "id": 790,
  "scope_type": "item",
  "item_id": 123,
  "status": "active",
  "starts_at": "2025-11-12T00:00:00Z",
  "expires_at": null,
  "source": "manual",
  "notes": "テスト付与"
}
```

**レスポンスフィールド詳細:**

| フィールド名 | 型 | 説明 |
| --- | --- | --- |
| id | integer | 視聴権ID |
| scope_type | string | `sku` / `item` / `shop` |
| item_id / sku_id / shop_id | integer | 対象ID（scopeに応じて） |
| customer_id | integer | 対象会員ID |
| status | string | 視聴権の状態 |
| starts_at / expires_at | string | 開始・終了日時（ISO8601） |
| source | string | 付与元 |
| notes | string | メモ |


#### 視聴権の更新

```
PUT /filmaapi/entitlements/{id}
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
| --- | --- | --- | --- | --- |
| X-Api-Key（ヘッダー） | string | ✓ | - | fullaccess キー |
| id | integer | ✓ | - | 視聴権ID |

**パラメータ（JSON Body）:**

| フィールド名 | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| starts_at | string | - | 開始日時（省略時は変更なし） |
| expires_at | string | - | 終了日時 |
| status | string | - | `active` / `pending` / `revoked` など |
| source | string | - | 付与理由 |
| notes | string | - | メモ |

**認証:** `X-Api-Key` ヘッダーの fullaccess キーのみ。JWT・URL のキー・readonly は不可。

**レスポンス例:**

```json
{
  "id": 790,
  "scope_type": "item",
  "item_id": 123,
  "sku_id": null,
  "shop_id": null,
  "customer_id": 456,
  "status": "active",
  "starts_at": "2025-11-12T00:00:00Z",
  "expires_at": "2025-12-31T23:59:59Z",
  "source": "manual",
  "notes": "メモ"
}
```

※ レスポンスは「視聴権の詳細取得」と同じフィールドを返却します。

#### 視聴権の剥奪

```
DELETE /filmaapi/entitlements/{id}
```

**パラメータ:**

| パラメータ名 | 型 | 必須 | デフォルト | 説明 |
| --- | --- | --- | --- | --- |
| X-Api-Key（ヘッダー） | string | ✓ | - | fullaccess キー |
| id | integer | ✓ | - | 視聴権ID |

**認証:** `X-Api-Key` ヘッダーの fullaccess キーのみ。JWT・URL のキー・readonly は不可。

**レスポンス例:**

```json
{
  "id": 790,
  "scope_type": "item",
  "item_id": 123,
  "sku_id": null,
  "shop_id": null,
  "customer_id": 456,
  "status": "revoked",
  "starts_at": "2025-11-12T00:00:00Z",
  "expires_at": null,
  "source": "manual",
  "notes": "オペレーター剥奪"
}
```

※ レスポンスは「視聴権の詳細取得」と同じフィールドを返却します。
