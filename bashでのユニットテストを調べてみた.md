# bashでのユニットテスト
## テストフレームワークの種類
[bats](https://github.com/sstephenson/bats)、[shunit2](https://github.com/kward/shunit2)、[shellspec](https://github.com/shellspec/shellspec)が検索すると見つかる。  
batsが有名とのことで、aptやyumでもインストールができるとのこと。  
いずれも個人で作成されているような感じで公式のサポートなどは見当たらない。

## shellspecお試し
dockerを利用して環境を構築してお試し実行する  
イメージは`gcr.io/cloud-builders/gsutil`を利用する  

### 導入
マウントするtest-shellspecディレクトリの内容は後述する  
- Dockerfile  
イメージはgitが入っていればなんでもOK。  
    ```sh
    FROM gcr.io/cloud-builders/gsutil

    WORKDIR /root/.local/lib
    RUN git clone https://github.com/shellspec/shellspec.git \
            && ln -s /root/.local/lib/shellspec/shellspec /usr/local/   bin/
    WORKDIR /
    ```
- docker-compose.yml  
entrypointの指定はgsutilイメージを使用するため追加しただけ
    ```yml
    services:
      shellspec-sample:
        build:
          context: .
          dockerfile: Dockerfile
        tty: true
        volumes:
          - ./work:/tmp/work
        entrypoint: /bin/bash
    ```

### テストファイル
#### ディレクトリ構成
- ※がついている`.shellspec`、`spec`、`spec/spec_helper.sh`は`shellspec --init`コマンドを実行すると生成される。  
- `lib/hello.sh`、`spec/hello_spec.sh`は作成したもの。  
```sh
hello-world
├── .shellspec ※
├── lib
│   └── hello.sh
└── spec ※
    ├── hello_spec.sh
    └── spec_helper.sh ※
```

#### 作成ファイル

- hello.sh
    ```sh
    #!/usr/bin/env bash
    hello() {
      echo "Hello ${1}?"
    }
    ```
- hello_spec.sh
    ```
    HOGE=hoge

    Describe 'hello.sh'
      Include lib/hello.sh

      echo "HOGE=${HOGE}"

      It 'says hello'
        When call hello ShellSpec
        The output should equal 'Hello ShellSpec?'
      End
    End
    ```

## batsお試し
未実施

## 参考リンク
- ソース
    - [bats](https://github.com/sstephenson/bats)
    - [shunit2](https://github.com/kward/shunit2)
    - [shellspec](https://github.com/shellspec/shellspec)
- shellspec使い方など
    - [ShellSpec - シェルスクリプト用のBDDテスティングフレームワークを作り  ました](https://qiita.com/ko1nksm/items/77388d75b8c1f18c0058)
    - [ShellSpec使い方メモ](https://qiita.com/opengl-8080/items/71a4b0c0e6fa9aed771d)
- bats使い方など
    - [Batsを使ったシェルスクリプトのテスト](https://rcmdnk.com/blog/2019/10/11/computer-github-bash/)
    - [Batsを使って手軽にCLIプログラムのテストをする](https://qiita.com/5t111111/items/c4a382c7dd896c353d03)
- shunit2使い方など
    - [シェルスクリプトの自動テストライブラリ shUnit2 を調べてみた](https://oknknic.hatenadiary.org/entry/20110823/1314113501)
- describe-test構文などなど
    - [describe - test 構文の書き方](https://zenn.dev/kento_mm_ninw/articles/81549c4ed0ee12)
    - [Rspec　モデル単体テストコードの実装手順](https://qiita.com/yumi1003/items/ffac9d52f766770b8b64)
    - [RSpec:モデルの単体テストの記述例](https://qiita.com/yamaday0u/items/7ad2c714224a651b6189)
