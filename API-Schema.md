## メッセージ一覧 取得API
### Request
認証: [アクセストークンによる認証](https://www.restack.io/docs/supabase-knowledge-supabase-verify-access-token) が必要
discord_message_id, slack_message_id, github_message_id

### Response
```
[
  {
    "id": "メッセージのID",
    "app": "discord" | "slack" | "github",
    "sender_image": "画像URL",
    "sender_name": "送信者名",
    "content": "メッセージ内容",
    "message_link": "元メッセージへのリンク",
    "sentiment" : "絵文字？",
    "priority": "low" | "medium" | "high" | "urgent" | "critical",
    "send_at": "送信時間"
  },
  // 複数のメッセージオブジェクト
]
```