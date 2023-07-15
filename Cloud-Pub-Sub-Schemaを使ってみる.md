# Cloud pub/sub schemaを使ってみる
## 概要
Cloud Pub/Subのスキーマを利用してみる。
スキーマを作成し、スキーマを設定したトピック作成、トピックへのパブリッシュまでを実施する。
## スキーマを作成する
### 定義ファイルの作成
```json
{
	"type": "record",
	"name": "Avro",
	"fields": [
		{
			"name": "StringField",
			"type": "string"
		},
		{
			"name": "FloatField",
			"type": "float"
		},
		{
			"name": "BooleanField",
			"type": "boolean"
		}
	]
}
```
### スキーマ作成コマンドの実行
```sh
gcloud pubsub schemas commit test-schema \
  --type=avro \
  --definition-file=test_schema_difinition_file.json
```

### 参考リンク
1. [スキーマの作成と管理](https://cloud.google.com/pubsub/docs/schemas?hl=ja#gcloud)
1. [スキーマ定義](https://zenn.dev/nananaoto/articles/f8e44f7f8f3ce849813c#%E3%82%B9%E3%82%AD%E3%83%BC%E3%83%9E%E5%AE%9A%E7%BE%A9)
1. [PubSubのメッセージスキーマを試してみる](https://future-architect.github.io/articles/20210309/)

## トピックにスキーマを関連付ける
### トピック作成&スキーマを関連付け
```sh
gcloud pubsub topics create test-schema-topic \
  --message-encoding=json \
  --schema=test-schema
```

### 参考リンク
1. [トピックの作成と管理](https://cloud.google.com/pubsub/docs/create-topic?hl=ja)

## テスト実行
- パブリッシュ
  ```sh
  gcloud pubsub topics publish test-schema-topic \
    --message="{\"StringField\":\"test\",\"FloatField\":123,\"BooleanField\":false}"
  ```
- 実行結果
  ```sh
  test_m20220410@cloudshell:~/work/cloud-pubsub/test-schema/test-repo/cloud-pubsub (cloud-build-test230304)$ gcloud pubsub topics publish test-schema-topic \
    --message="{\"StringField\":\"test\",\"FloatField\":123,\"BooleanField\":false}"
  messageIds:
  - '7944018681227749'
  ```

