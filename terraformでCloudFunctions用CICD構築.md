# terraformでCloudFunctions用CICD構築
## 概要
SourceRepositoriesにソースをコミットしたら、そのままCloudFunctionsのデプロイまでしてくれる環境をterraformで構築する。  

## 事前準備
- 対象プロジェクトにおけるCloud Source Repositories APIの有効化
    - APIとサービスより有効化する

## やること
- terraformでSourceRepositoiesのリポジトリを作成する
- terraformでCloudBuildトリガーを作成する
- terraformでCloudStorageバケットを作成する
- CloudBuildで以下を実施する
    - SourceRepositoriesにソースをzip化してアップロードする
    - CloudFunctionsのデプロイ処理を実行する

## コード
```
steps:
  - name: gcr.io/cloud-builders/gsutil
    args:
      - '-c'
      - |
        echo "hello, world"
        pwd
        ls
        zip -r archive ./*
        gsutil cp archive.zip gs://XXX_XXXX_XXXX/test-dir/
        gcloud functions deploy test-functions-23072201 \
          --gen2 \
          --region=asia-northeast2 \
          --runtime='python311' \
          --source=gs://XXX_XXXX_XXXX/test-dir/archive.zip \
          --entry-point=hello_http \
          --trigger-http 
    entrypoint: bash
timeout: 600s
```

## メモ
- 変数ファイルを利用して汎用化する
- tfstateファイルはCloudStorageなどで管理するのがよい

## 参考リンク
- [Google Cloud での Terraform](https://cloud.google.com/docs/terraform?hl=ja)
- [terraform でCloudRun のPR駆動CloudBuildトリガーを作成する](https://qiita.com/kotap15/items/bd5427544ec7bd9d63b9)
- [TerraformとCloud BuildでGCP向けのIaC環境を作成してみた](https://zenn.dev/koduki/articles/78a36c07020638)
- [gcloud stroge cp](https://cloud.google.com/sdk/gcloud/reference/storage/cp)
