# 環境変数について

## 説明

| 環境変数 | M/O | 説明 |
| --- | --- | --- |
| DISCORD_USERNAME | O | Webhook投稿時のユーザ名。指定しなくてもよいです。 |
| DISCORD_WEBHOOK  | M | Discord WebhookのURL |
| DISCORD_MENTION  | O | メンション時の頭に付与するメッセージ。 |

- 手っ取り早く起動したい場合はdocker-compose.ymlに以下を追記していい感じに書き換えてください。

```yml
    environment:
      - DISCORD_USERNAME=受付PC
      - DISCORD_WEBHOOK=https://discord.com/api/webhooks/xxxxxx/xxxxxxxxxxxxxxx
      - DISCORD_MENTION=<@&ロールID>
```

![image](https://github.com/user-attachments/assets/6a59fca2-5efb-439d-b36a-8f135238d935)


