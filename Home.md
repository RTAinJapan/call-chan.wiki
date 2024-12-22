# 画面のイメージ
## 起動時
![image](https://github.com/user-attachments/assets/97a2329c-f413-4266-af3e-279b6823ee00)

## 呼び出し時

![image](https://github.com/user-attachments/assets/8ab1dceb-44e0-4f24-afbf-1963f5a99f78)


# 環境変数について

| 環境変数 | M/O | 説明 |
| --- | --- | --- |
| DISCORD_USERNAME | O | Webhook投稿時のユーザ名。指定しなくてもよいです。 |
| DISCORD_WEBHOOK  | M | Discord WebhookのURL |
| DISCORD_MENTION  | O | メンション時の頭に付与するメッセージ。<br>ロールを指定したい時は<@&123455678>のような形式。 |

- 手っ取り早く起動したい場合はdocker-compose.ymlに以下を追記していい感じに書き換えてください。

```yml
    environment:
      - DISCORD_USERNAME=受付PC
      - DISCORD_WEBHOOK=https://discord.com/api/webhooks/xxxxxx/xxxxxxxxxxxxxxx
      - DISCORD_MENTION=<@&ロールID>
```

- DISCORD_USERNAMEを指定した場合
  - ![image](https://github.com/user-attachments/assets/6a59fca2-5efb-439d-b36a-8f135238d935)

- DISCORD_USERNAMEを指定しない場合
  - Webhook作成時の「お名前」準拠になります。
  - ![image](https://github.com/user-attachments/assets/c3a4ad77-7a5e-4f2b-bef2-ae673ed5e111)
