# bashでのユニットテスト(編集中)
## テストフレームワークの種類
[bats](https://github.com/sstephenson/bats)、[shunit2](https://github.com/kward/shunit2)、[shellspec](https://github.com/shellspec/shellspec)が検索すると見つかる。  
batsが有名とのことで、aptやyumでもインストールができるとのこと。  
いずれも個人で作成されているような感じで公式のサポートなどは見当たらない。

## batsお試し
dockerを利用して環境を構築してお試し実行する
イメージは`gcr.io/cloud-builders/gsutil`を利用する  

### 導入

## shellspecお試し
dockerを利用して環境を構築してお試し実行する  
イメージは`gcr.io/cloud-builders/gsutil`を利用する  

### 導入
マウントするtest-shellspecディレクトリの内容は後述する  
```sh
$ docker run -it --entrypoint='' -v ./tmp:/tmp/test-shellspec gcr.io/cloud-builders/gsutil /bin/bash
```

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
