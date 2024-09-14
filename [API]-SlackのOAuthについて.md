
- OAuth用のリンクをユーザーに踏ませることで、下記画面に遷移されます。
`https://slack.com/oauth/v2/authorize?scope=channels:history,channels:join,channels:read,chat:write,groups:history,groups:read,users:read&user_scope=&redirect_uri={redirect_uri}&client_id={client_id}&client_secret={client_secret}`
  - scope周りは変わる可能性大
- redirect_uri先に、アクセストークンがくっ付いたレスポンスが返ってくる
  - 例) GET /?code=7751590341888.7714676090775.3ae2d5f2f16377a2d47f1e51f6231c16565d612a0da9b406a7ee3e1e6c424151&state=

<img width="75%" src="https://github.com/user-attachments/assets/0ea911b4-0a94-4ef5-b375-d60472d2b4a6">

- このアクセストークン(code)を使って、`https://slack.com/api/oauth.v2.access` にリクエストを送ることで、Slack botで使えるtokenとリフレッシュトークンが取得できる
リクエストスキーマ
```json
{
  "client_id": <client_id>,
  "client_secret": <client_secret>,
  "code": <access_token>,
}
```

レスポンススキーマ

```json
{
    "ok": true,
    "access_token": "xoxe.xoxb-1-...", // New access token
    "expires_in": 43200, // 12 hours
    "refresh_token": "xoxe-1-...", // New refresh token
    "token_type": "bot",
    "scope": "commands,incoming-webhook",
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

- リフレッシュトークンは、 `https://slack.com/api/oauth.v2.access` に下記スキーマで送ることで、新たなトークンとリフレッシュトークンが取得可能
```json
{
  "client_id": <client_id>,
  "client_secret": <client_secret>,
  "grant_type": "refresh_token",
  "refresh_token": <refresh_token>
}
```

レスポンススキーマは先のとほぼ同じ
違いとしては、authed_userがない
