# OAuthの手順

OAuth用のリンクをユーザーに踏ませることで、下記画面に遷移されます。

<img width="75%" src="https://github.com/user-attachments/assets/0ea911b4-0a94-4ef5-b375-d60472d2b4a6">

### OAuth用のリンク

`https://slack.com/oauth/v2/authorize?scope=channels:history,channels:join,channels:read,chat:write,groups:history,groups:read,users:read&user_scope=&redirect_uri={redirect_uri}&client_id={client_id}&client_secret={client_secret}`
- client_id, client_secret は、環境変数から取ってきます
  - 両方とも開発者側で発行できる一意の文字列です
  - ここから取ってこれます -> https://api.slack.com/apps/A07M0C1E95M/general
- scope: botが操作できることを決めている部分
  - ここは変わる可能性大です

レスポンスとしては、`redirect_uri`に指定したurlにアクセストークン(code)がくっ付いたレスポンスが返ってきます
- 例) GET `/?code=7751590341888.7714676090775.3ae2d5f2f16377a2d47f1e51f6231c16565d612a0da9b406a7ee3e1e6c424151&state=`

## token

上記で取得したアクセストークン(code)を使って `https://slack.com/api/oauth.v2.access` にリクエストを送ることで、Slack botで様々な操作をするためのtokenとリフレッシュトークンが取得できます

### リクエストスキーマ
```json
{
  "client_id": <client_id>,
  "client_secret": <client_secret>,
  "code": <access_token>,
}
```

### レスポンススキーマ
```json
{
    "ok": true,
    "access_token": "xoxe.xoxb-1-...", // botの操作で使うためのトークン.  DBにぶち込む
    "expires_in": 43200, // 12 hours
    "refresh_token": "xoxe-1-...",  // リフレッシュトークン. DBにぶち込む
    "token_type": "bot",
    "scope": "channels:history,channels:join,channels:read,chat:write,groups:history,groups:read,users:read",
    "bot_user_id": "U123456",
    "app_id": "A123456",
    "authed_user": {
        "id": "U07MEPH4AUA"
    }
    "team": {
        "name": "All-in",
        "id": "T07N3HCA1S4"
    },
    "enterprise": "name": null,
    "is_enterprise_install":false
}
```

## リフレッシュトークン

リフレッシュトークンは `https://slack.com/api/oauth.v2.access` に下記スキーマでリクエストを送ることで、新たなトークンとリフレッシュトークンが取得可能
```json
{
  "client_id": <client_id>,
  "client_secret": <client_secret>,
  "grant_type": "refresh_token",
  "refresh_token": <refresh_token>  // 上記で発行したリフレッシュトークン
}
```

レスポンススキーマは先のとほぼ同じで、違いとしては `authed_user` がないくらい
