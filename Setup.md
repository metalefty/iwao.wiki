# 初期設定

Encrypted Credentials で各種キー等を設定する。

```
$ rails credentials:edit [--profile development]
```


```yaml
aws: # メール送信をAmazon SESで行う場合はAWSのアクセスキーをセット
  access_key_id: 
  secret_access_key: 

recaptcha:
  site_key: # reCAPTCHAのサイトキー
  secret_key: # reCAPTCHAのシークレットキー

radius: # RADIUSサーバのデータベースへの接続設定
  adapter: mysql2
  host: localhost
  username: root
  password:
  database: radius

slack:
  webhook_url: # SlackのWebhook URL
```

## IwaoConfig

その他の設定項目は`IwaoConfig`でRDBに登録する。

`db/seeds.rb` を編集し、`rake db:seed` でデータを投入する。

|項目名(name)   | 内容例(content)| 解説 |
| ------------- | ------------- |----|
| :radius_username_prefix | iw_ | 自動生成するRADIUSユーザ名のprefix |
| :radius_username_suffix | @guest.example.com | 自動生成するRADIUSユーザ名のsuffix |
| :wifi_ssid | foobar-guest | メール内に記載されるゲストWi-FiのSSID |
| :email_sender | iwao-system@example.com | 通知メールの送信元アドレス (From) |
| :email_subject_request_for_approval | 新規登録がありました | (管理者向け) 登録通知メールの件名 |
| :email_subject_registration_receipt | ゲストWi-Fi利用登録を受け付けました | (利用者向け) 登録受付メールの件名|
| :email_subject_registration_approved | ゲストWi-Fi利用登録が承認されました | (利用者向け) パスワード通知メールの件名 |
| :administrator_email | administrator@example.com | 管理者のメールアドレス(登録通知メール送信先) |
| :new_guest_reg_note | | Markdown形式 登録ボタン上部に表示される注意書き |
| :term_of_service | | Markdown形式 利用規約(フォームとパスワード通知メールに記載) |
| :slack_notification_enable | true/false | Slack通知を有効にするか(別途設定が必要) |