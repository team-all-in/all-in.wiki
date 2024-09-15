## users(Supabaseで自動で作られる)
* id (他のテーブルのuser_id)
## messages
* id(PK)
* user_id
* app( discord | slack )
* server_id( appのserver_id )
* message_id( appのmessage_id )
* channel_id( appのchannel_id )
* sentiment
* priority
## discord_settings
* id
* user_id
* TOKEN（bot作成時に発行）
## slack_settings
* id
* user_id
* TOKEN (SlackのBotを操作するためのtoken)
* refresh_token
## github_settings
* id
* user_id
* encrypt_pat_token
## all-in-relation
* id
* user_id
* slack_member_id
