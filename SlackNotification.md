# Slack通知の設定

## Webhook URLの取得

Webhook URLを取得する。Webhook作成時に通知先のチャンネルも指定する。
* https://slack.com/services/new/incoming-webhook

## Webhook URLの設定

Encrypted Credentialsで管理されているので、`credentials:edit`を使い編集する。
```
$ rails credentials:edit [--environment development]
```

先程取得したWebhook URLを設定する。
```yaml
slack:
  webhook_url: https://hooks.slack.com/services/........
```

## Slack通知の有効化
Rails consoleを開いて設定を変更する。他の手段でも可。
```
$ rails console
```

`IwaoConfig`の`slack_notification_enable`を`true`にセットする。
```Ruby
[1] pry(main)> IwaoConfig.find_or_initialize_by(name: :slack_notification_enable).update(content: true)
```