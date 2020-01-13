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

`db/seeds.rb` を

|項目名(name)   | 内容(content)| 解説 |
| ------------- | ------------- |----|
| :radius_username_prefix | iw_ | 自動生成するRADIUSユーザ名のprefix |
| :radius_username_suffix | @guest.example.com | 自動生成するRADIUSユーザ名のsuffix |
| :wifi_ssid | foobar-guest | メール内に記載されるゲストWi-FiのSSID |