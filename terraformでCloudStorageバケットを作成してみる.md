# terraformでCloudStorageバケットを作成してみる
## 概要
terraformでCloudStorageのバケットを作成する

## バケット作成
- nameは必須  
nameはプロジェクト単位ではなく、全ユーザ単位で重複しない名前にする必要があるとのこと。よくある名前だと以下のエラーが出る  
`The requested bucket name is not available. The bucket namespace is shared by all users of the system. Please select a different name and try again., conflict`
- locationも必須

## コード
```tf
resource "google_storage_bucket" "test-bucket" {
  name = "test-bucket-230704"
  project = "test-dev-230704"
  location = "asia"

  force_destroy = false
}
```

## メモ
- 公開アクセスの防止では、名前の通り設定するとすべてのユーザからのアクセスを防止できるとのこと  

## 参考リンク
- [google_storage_bucket](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/storage_bucket)
- [公開アクセスを防止する](https://cloud.google.com/storage/docs/public-access-prevention?hl=ja)

