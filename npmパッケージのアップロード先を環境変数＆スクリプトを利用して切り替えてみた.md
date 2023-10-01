# npmパッケージのアップロード先を環境変数＆スクリプトを利用して切り替える
## 概要
まず、参考リンクのクイックスタートに従ってをnpmパッケージのアップロードを行う。  
無事アップロードが完了したら、.npmrcを環境変数を利用して作り変えることでアップロード先を切り替えてみる。  


## 事前準備
以下main.tfを作成＆実行し、Artifact Registryのリポジトリを作成
```
resource "google_artifact_registry_repository" "quickstart-nodejs-repo" {
  location = "asia-northeast2"
  repository_id = "quickstart-nodejs-repo"
  description = "quickstart-nodejs-repo"
  format = "NPM"
}

resource "google_artifact_registry_repository" "quickstart-nodejs-repo-another" {
  location = "asia-northeast2"
  repository_id = "quickstart-nodejs-repo-another"
  description = "quickstart-nodejs-repo-another"
  format = "NPM"
}
```

## npmパッケージのアップロード
参考リンクに従って進めるだけ。
以下を実行することで、作成したレジストリに対して、パッケージがアップロードされる  
  
1. gcloudコマンドでデフォルトリポジトリ、リージョンを設定
    ```
    gcloud config set artifacts/repository quickstart-nodejs-repo /
      && gcloud config set artifacts/location asia-northeast2
    ```
2. サンプルのパッケージ(emoji-regex)をダウンロードして、展開する  
    ※ アーカイブ名はバージョンが変わるので注意
    ```
    npm pack emoji-regex
    mkdir emoji-regex && tar xvf emoji-regex-10.2.1.tgz -C emoji-regex --strip-components 1
    ```
3. サンプルのパッケージを利用するお試しパッケージ(npm-package2)の作成と初期化
    ```
    mkdir npm-package2 && cd npm-package2
    npm init -y
    ```
4. .npmrcファイルをemoji-regex、npm-package2の両方に作成
    ```
    # (カレントディレクトリがnpm-package2になっている前提)
    vi .npmrc
    vi ../emoji-regex/.npmrc
    ```
    - .npmrcに記載する内容は以下コマンドで取得する  
    ここのコマンドからアップ先情報を取得するために最初にデフォルトリポジトリとリージョンを設定しているはず。  
    なので、ここの実行が不要であればデフォルトリポジトリとリージョンは設定しなくてもよいのではと思っている。
        ```
        gcloud artifacts print-settings npm --scope=@quickstart
        ---
        @quickstart:registry=https://asia-northeast2-npm.pkg.dev/test-XXX-YYMMDD/quickstart-nodejs-repo/
        //asia-northeast2-npm.pkg.dev/test-XXX-YYMMDD/quickstart-nodejs-repo/:always-auth=true
        ```
5. emoji-regex、npm-package2配下のpackage.jsonにあるnameを変更する  
    ```
    # (カレントディレクトリがnpm-package2になっている前提)
    sed -e 's#"name": "npm-package2"#"name": "@quickstart/npm-package2"#' ./package.json
    sed -e 's#"name": "emoji-regex"#"name": "@quickstart/emoji-regex"#' ../emoji-regex/package.json
    ```
6. emoji-regex、npm-package2配下のpackage.jsonにあるscriptsに以下を追記する  
    今回の例では、もともとscriptsがすでに存在するので、そこに追記する
    ```
    "artifactregistry-login": "npx google-artifactregistry-auth"
    ```
    ```diff
    "scripts": {
    - "test": "echo \"Error: no test specified\" && exit 1"
    + "test": "echo \"Error: no test specified\" && exit 1",
    + "artifactregistry-login": "npx google-artifactregistry-auth"
    }
    ```
7. リポジトリ接続用のアクセストークンを更新し、publishを実行する
    ```
    npm run artifactregistry-login && npm publish
    ```

## .npmrcを環境変数に応じて作成し直してみる
1. .npmrcのテンプレートファイル(.npmrc.template)を作成  
    ```
    @quickstart:registry=https://${TEST_REGION}-npm.pkg.dev/${TEST_PROJECT}/${TEST_REPO_NAME}/
    //${TEST_REGION}-npm.pkg.dev/${TEST_PROJECT}/${TEST_REPO_NAME}/:always-auth=true
    ```
2. .npmrc生成用スクリプト(generate-npmrc.sh)の作成  
    ```
    #!/usr/bin/env bash
    eval "cat <<< \"$(cat .npmrc.template)\"" > .npmrc
    ```
3. scriptsにスクリプトを追加  
publish前に実行してほしいのでprepublishとしてみる
    ```
    "prepublish": "bash generate-npmrc.sh && npx google-artifactregistry-auth"
    ```
4. `npm publish`を実行する  
※ スクリプトのプレフィックスはデフォルトコマンドに対して働くものではなかった
    ```
    # npm publishのみを実行してみたが失敗、以下とすることでアップロードされることは確認
    npm run prepublish
    npm publish
    ```


## 参考リンク
- [Artifact Registry に Node.js パッケージを保存する](https://cloud.google.com/artifact-registry/docs/nodejs/store-nodejs?hl=ja)
- [.npmrcの使い方（GitHub Private Packages読み込み編）](https://qiita.com/marumaru0113/items/21b600c21caf5d9b9775)
- [ファイルにかかれた変数をBashで展開し、Templateのように扱う](https://www.greptips.com/posts/1277/)
- [npm-scripts の pre, post プレフィックス](https://zenn.dev/ikuraikura/articles/bd76fba0539f7fe04703)