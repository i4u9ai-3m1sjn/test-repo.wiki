# terraformでCloudBuildトリガーを作成してみる
## 概要
terraformでSourceRepositoriesのpushイベントにて起動するCloudBuildトリガーを作成する

## ビルドトリガー作成
- nameは必須だが指定しなくてもエラーにはならない。以下コードのnameを削除して実行した際は「test」という名前になった
- descriptionは設定しない場合何も設定されない
- projectは未設定の場合はデフォルト値としてGoogleCloudCliで設定されている内容が反映される
- locationは未設定の場合は`global`として作成された
- trigger_templateはSourceRepositoriesを利用する場合に設定する  
他にもGitHubなども利用可能で、その場合はgithubやsource_to_buildを指定する必要があるとのこと
- substitutionはビルドトリガーで設定する代入変数を設定する
- filenameを指定すると、接続するリポジトリ内のビルド構成ファイルを参照することになる  
terraform上でbuildを指定するとインラインyaml形式となる。  

## コード
```tf
resource "google_cloudbuild_trigger" "test-trigger" {
  name = "test-trigger"
  description = "test用トリガー"
  project = "test-dev-230704"

  trigger_template {
    branch_name = ".*"
    repo_name   = "my-repositories2"
  }

  substitutions = {
    _FOO = "bar"
    _BAZ = "qux"
  }

  filename = "cloudbuild.yaml"
}
```

## 参考リンク
- [google_cloudbuild_trigger](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/cloudbuild_trigger.html)
