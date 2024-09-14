## users(Supabaseで自動で作られる)
* id (他のテーブルのuser_id)
## messages
* id(PK)
* user_id
* app( discord | slack )
* message_id( appのmessage_id )
* sentiment
* priority
## discord_settings
* id
* user_id
* TOKEN（bot作成時に発行）
## slack_settings
-- ほかに追加あるかも
* id
* user_id
* access_token (botインストール時(OAuth)に発行)
## github_settings
* id
* user_id
* encrypt_pat_token