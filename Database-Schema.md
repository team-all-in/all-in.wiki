## users(Supabaseで自動で作られる)
* id (他のテーブルのuser_id)
## messages
* id
* user_id
* discord_message_id
* slack_message_id
* sentiment
* priority
## discord_settings
* id
* user_id
* TOKEN（bot作成時に発行）
## slack_settings
-- ほかに追加あるかも
* id
* slack_message_id
* user_id
* access_token (botインストール時(OAuth)に発行)
## github_settings
* id
* user_id
* encrypt_pat_token