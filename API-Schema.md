## メッセージ一覧 取得API
### Request
認証: [アクセストークンによる認証](https://www.restack.io/docs/supabase-knowledge-supabase-verify-access-token) が必要
```json
{ 
  "app": "discord" | "slack",
  "server_id": "",
  "message_id": "",
  "channel_id": "",
}
```
の配列

### Response
```json
[
  {
    "id": "メッセージのID",
    "app": "discord" | "slack",
    "sender_image": "画像URL",
    "sender_name": "送信者名",
    "server_image": "サーバーのアイコンURL"
    "server_name": "サーバー名",
    "channel_name": "チャンネル名",
    "content": "メッセージ内容",
    "message_link": "元メッセージへのリンク",
    // "sentiment" : "絵文字？",  // フロントで取得してマージする
    // "priority": "low" | "medium" | "high" | "urgent" | "critical",  // フロントで取得してマージする
    "send_at": "送信時間"  // unix timeで
  },
  // 複数のメッセージオブジェクト
]
```

このレスポンススキーマの前提として、slack, discordはそれぞれイベントをトリガーにメッセージを取得してDBに保存してあるというのが含まれてる? - naruse
`sentiment`は[Unicode](https://ja.wikipedia.org/wiki/Unicode%E3%81%AEEmoji%E3%81%AE%E4%B8%80%E8%A6%A7#:~:text=%F0%9F%98%80-,U%2B1F600,-GRINNING%20FACE)で表せるもの使えばstringとしてレスポンスしてもいいと思ってる。
