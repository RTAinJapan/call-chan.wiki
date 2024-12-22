# 環境変数について

## 説明

| 環境変数 | M/O | 説明 |
| --- | --- | --- |
| DISCORD_USERNAME | O | Webhook投稿時のユーザ名。指定しなくてもよいです。 |
| DISCORD_WEBHOOK  | M | Discord WebhookのURL |
| DISCORD_MENTION  | O | メンション時の頭に付与するメッセージ。 |

```yml
    environment:
      - DISCORD_USERNAME=受付PC
      - DISCORD_WEBHOOK=https://discord.com/api/webhooks/xxxxxx/xxxxxxxxxxxxxxx
      - DISCORD_MENTION=hogehoge
```
