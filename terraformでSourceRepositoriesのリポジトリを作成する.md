# terraformでSourceRepositoriesのリポジトリを作成する
## 概要
terraformを利用してシンプルなリポジトリの作成を行う

## リポジトリ作成
nameは必須。projectは必須ではなく、指定しない場合は
GoogleCloudCli上で設定されているプロジェクトで作成される。

### コード
```tf
resource "google_sourcerepo_repository" "test-repo" {
  name = "my-repositories"
  project = "test-dev-230704"
}
```

## 参考リンク
- [google_sourcerepo_repository](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/sourcerepo_repository)
