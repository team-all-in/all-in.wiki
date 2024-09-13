GitHubの通知はイベントハンドラーがないので、DBに保存せず毎回APIで最新の情報を取得する。

## 最初の表示
1. 今日から20件分のDiscord、SlackメッセージIdをSupabaseから取得する。
2. Discord、SlackメッセージId含めたリクエストをバックエンドに送る。
3. Discord、Slackメッセージの内容をバックエンドから受け取る。
4. Discord、Slackメッセージの最遅日の日付を取得する。
5. 最遅日の日付と今日から+5日の日付を比較して、大きい方の日付から今日までのGitHubの通知を取得する。
6. GitHubの通知とDiscord、Slackメッセージの統合する。

## 追加取得
1. offsetで+20分のDiscord、SlackメッセージIdをSupabaseから取得する。
2. Discord、SlackメッセージId含めたリクエストをバックエンドに送る。
3. Discord、Slackメッセージの内容をバックエンドから受け取る。
4. Discord、Slackメッセージの最遅日の日付を取得する。
5. 最遅日の日付と今日から+5日の日付を比較して、大きい方の日付から今日までのGitHubの通知を取得する。
6. GitHubの通知とDiscord、Slackメッセージの統合する。