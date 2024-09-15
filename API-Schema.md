## メッセージ一覧 取得API
### Request
**POST**

認証: [アクセストークンによる認証](https://www.restack.io/docs/supabase-knowledge-supabase-verify-access-token) が必要
ヘッダーにアクセストークを付与
```json
[
  { 
    "app": "discord | slack",
    "server_id": "",
    "message_id": "",
    "channel_id": "",
  }
]
```
の配列

### Response
```json
[
  {
    "id": "メッセージのID",
    "app": "discord | slack",
    "sender_image": "画像URL",
    "sender_name": "送信者名",
    "server_image": "サーバーのアイコンURL"
    "server_name": "サーバー名",
    "channel_name": "チャンネル名",
    "content": "メッセージ内容",
    "message_link": "元メッセージへのリンク",
    "send_at": "送信時間"  // 例）2024-09-15T07:26:37Z
  },
  // 複数のメッセージオブジェクト
]
```

このレスポンススキーマの前提として、slack, discordはそれぞれイベントをトリガーにメッセージを取得してDBに保存してあるというのが含まれてる? - naruse
`sentiment`は[Unicode](https://ja.wikipedia.org/wiki/Unicode%E3%81%AEEmoji%E3%81%AE%E4%B8%80%E8%A6%A7#:~:text=%F0%9F%98%80-,U%2B1F600,-GRINNING%20FACE)で表せるもの使えばstringとしてレスポンスしてもいいと思ってる。
