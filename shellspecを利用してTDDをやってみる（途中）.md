# shellspecを利用したTDD
## Cloud Build
shellspecを実行する
- cloudbuild.yaml
  ```yaml
  steps:
    - name: gcr.io/cloud-builders/gsutil
      args:
        - '-c'
        - |
          git clone https://github.com/shellspec/shellspec.git
          ls -la ./ ./shellspec
          ln -s /workspace/shellspec/shellspec /usr/local/bin/
      entrypoint: bash
  ```

## お試しソース
### シェルスクリプト
- clone_and_upload_storage.sh
  ```sh
  #!/usr/bin/env bash
  set -e -x
  
  function clone() {
    # クローンする
    # git clone http://{user}:{token}@{repository-url} ./tmp
  }
  
  function upload_cloud_storage() {
    # Cloud Storageにアップする
    # gcloud storage cp ./tmp gs://clone-test-storage/
  }
  
  ########
  # main
  ########
  # 引数チェック
  # if [[  ]]; then
  #   exit 1
  ```

### テストスクリプト
- clone_and_upload_storage.sh
  ```sh
  
  ```

## 参考リンク
- [シェルスクリプトで関数を利用する](https://qiita.com/kaw/items/034bc4221c4526fe8866)
- [shellspec:README](https://github.com/shellspec/shellspec#readme)
- [テスト駆動開発(TDD)ハンズオンのすすめ](https://tech-blog.rakus.co.jp/entry/20230823/tdd-handson)
- [TDDという名の幻想...](https://qiita.com/asip2k25/items/a580417c8aeedd248094)