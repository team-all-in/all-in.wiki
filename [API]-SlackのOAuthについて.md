- OAuth用のリンクをユーザーに踏ませることで、下記画面に遷移する  
`https://slack.com/oauth/v2/authorize?scope=channels:history,channels:join,channels:read,chat:write,groups:history,groups:read,users:read&user_scope=&redirect_uri={redirect_uri}&client_id={client_id}&client_secret={client_secret}`
  - scope周りは変わる可能性大
- redirect_uri先に、アクセストークンがくっ付いたレスポンスが返ってくる
  - 例) GET /?code=7751590341888.7714676090775.3ae2d5f2f16377a2d47f1e51f6231c16565d612a0da9b406a7ee3e1e6c424151&state=

<img width="50%" src="https://github.com/user-attachments/assets/0ea911b4-0a94-4ef5-b375-d60472d2b4a6">

- このアクセストークン(code)を使って、`https://slack.com/api/oauth.v2.access` にリクエストを送ることで、Slack botで使えるtokenとリフレッシュトークンが取得できる
リクエストスキーマ
```json
{
  "client_id": <client_id>,
  "client_secret": <client_secret>,
  "code": <access_token>,
}
```

- リフレッシュトークンは、 `https://slack.com/api/oauth.v2.access` に下記スキーマで送ることで、
```json
{
  "client_id": <client_id>,
  "client_secret": <client_secret>,
  "code": <access_token>,
}
```

