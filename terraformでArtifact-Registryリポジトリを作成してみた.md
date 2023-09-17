# terraformでArtifact Registryリポジトリを作成してみる
## 概要
terraformでArtifact Registryのリポジトリを作成する

## リポジトリ作成
- repository_id、formatは必須   
repostirory_idはリポジトリ名、formatは次から選択する[DOCKER,MAVEN,NPM,PYTHON,APT,YUM,GO]  
「Kubeflow パイプライン」の指定方法は現状不明  

## コード
```tf
resource "google_artifact_registry_repository" "quickstart-nodejs-repo" {
  location = "asia-northeast2"
  repository_id = "quickstart-nodejs-repo"
  description = "quickstart-nodejs-repo"
  format = "NPM"
}
```

## 参考リンク
- [google_artifact_registry_repository](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/artifact_registry_repository)

