### `/` ... ホームページ
- Google認証ボタン
- LP（時間あれば）

### `/inbox` ... メッセージ一覧
各チャットアプリのメッセージを一覧表示する
- メッセージを一覧表示
   - タイムラインは[backlogの一覧](https://cdn.discordapp.com/attachments/1283763959224074302/1283958785303380040/2024-09-13_10.11.54.png?ex=66e4e34d&is=66e391cd&hm=eaeabe7dfc4301091a96a3efda58997d89ebe5e7f6835d97550ebeb2882146ab&) を真似る
      - 最初に20件取ってきて、スクロールが下までいったら自動で追加データを取る
      - 一覧のアイテム
        - チャットアプリのアイコン
        - 送信者情報（アイコン、名前）
        - 内容（マークダウンか何かのフォーマとの調査必要）（文字数制限つける）
        - 元メッセージへのリンク
        - 返信ボタン
          - [LLMの返信メッセージ生成](https://sdk.vercel.ai/docs/introduction)
            - 構文を選択できる
            - 定型文もあると便利そう
          - 返信方法
            - [SNSシェア](https://zenn.dev/mr_ozin/articles/89329c5209d8da)
            - コピー
        - 感情分析の結果（[絵文字](https://dribbble.com/shots/23681691-Freud-UI-Kit-AI-Mental-Health-App-Health-Assessment-UIUX) ？）
        - 優先度付けの結果（ "low" | "medium" | "high" | "urgent" | "critical" ）
   - フィルター
      - Discordの左側みたいなアイコン一覧を表示して、押したら、そのアプリのメッセージだけが表示される。一番上にに`ALL IN`文字ですべて表示する。
      - スマホ → https://discord.com/channels/1242480639165464657/1283763959224074302/1283994111669571615
   - 検索 
     - 時間があれば考える
     - ヘッダーにいれる
   - ソート
     - 時間があれば考える
     - ヘッダーにいれる
     - 優先順位順、時間順
   - 設定ページへのリンク
     - ヘッダー最右に配置
   - Slackのキャッチアップみたいな機能あると便利そう
     - 時間があれば考える
### `/settings` ... 設定
   - 各アプリとの連携設定
     - アプリの一覧（名前とアイコン）
       - アプリのアイコン押したら各アプリの詳細設定ページに飛ぶ
       - 例）`/settings/apps/discord`
       - 必要な設定項目はバックと要相談
   - ユーザー設定
     - サインアウトボタン
### `/onboarding` ... 最初の設定
初めてログインした際に、 各アプリとの連携設定の流れ（[イメージ](https://www.wowmakers.com/blog/apps-with-the-best-user-onboarding-flow/) ）