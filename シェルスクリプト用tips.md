# 【tips】シェルスクリプト
## 基本的な考え方
- [使いやすいシェルスクリプトの書き方](https://deeeet.com/writing/2014/05/18/shell-template/)
- [中～大規模シェルスクリプトのためのメンテナンス性の高いディレクトリ構造](https://qiita.com/ko1nksm/items/f9483b655736cd3826af)
- [シェルスクリプトの互換性と生産性の問題を解決する高度なプログラミング技術 〜1万行のコードをメンテしつづけるのに必要なもの〜](https://qiita.com/ko1nksm/items/262c98cce879ba11dac4)


## setコマンドについて
- setコマンドの使い方
    - [シェルスクリプト set コマンド 3つの使用法](https://qiita.com/blueskyarea/items/b07568191fbebc9bd32d)
- setコマンドのオプション
    - [【Linux】setコマンドについて](https://qiita.com/P-man_Brown/items/b2df8570d9cb31e42b2f)


## usageの書き方
<details>
  <summary>長くなるので折り畳み</summary>

  ***
  以下がすごくわかりやすい  
  ```
  Usage: program [-aDde] [-f | -g] [-n number] [-b b_arg | -c c_arg] req1 req2 [opt1 [opt2]]
  
  [-aDde] が引数を取らないオプションで [-n] は取るオプション、 [-f] と [-g] は排他、
  [-b]と [-c] は引数を取ってかつ排他、括弧が付いていない [req1] と [req2] は必須オプションで、
  [opt2] は [opt1] と一緒に使う必要がある、ということ
  ```
  
  サンプルとしては以下になる。  
  ```
   sample module
   
   USAGE:
       sample [OPTIONS] [SUBCOMMAND]
   
   OPTIONS:
       -V, --version           Print version info and exit
           --hoge              fuga
   
   Some common sample commands are:
       sub       subcommands description ...
  ```
</details>

**参考URL**
- [Usage の書き方について標準仕様を探る](https://chroju.dev/blog/how_to_write_usage)
- [コマンドの usage の書き方](https://scrapbox.io/amutake/%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE_usage_%E3%81%AE%E6%9B%B8%E3%81%8D%E6%96%B9)
- [わがままな要望を叶えたシェルスクリプトのusage関数の書き方](https://qiita.com/ko1nksm/items/4c30ed7d1841a8aecfb5)


## オプション解析

**参考URL**
- [高機能で短いシェルスクリプト用のオプション解析コード（POSIXシェル準拠・独自実装）](https://qiita.com/ko1nksm/items/7d37852b9fc581b1266e)
- [シェルスクリプト オプション解析 徹底解説 (getopt / getopts)](https://qiita.com/ko1nksm/items/cea7e7cfdc9e25432bab)
- [シェルスクリプト(bash等)の引数解析が究極的に簡単になりました #Bash - Qiita](https://qiita.com/ko1nksm/items/9ee16927b7f8899c4a9e)


## 実行ファイルのディレクトリ取得

**参考URL**
- [どこからでも実行できるシェルスクリプトの正しい書き方 ～ 冒頭でディレクトリを移動するな！](https://qiita.com/ko1nksm/items/37a55543073b8239a21c)
- [シェルスクリプトで相対パスと絶対パスを相互に変換する関数 #Bash - Qiita](https://qiita.com/ko1nksm/items/88d5b7ac3b1db8778452)
- [シェルスクリプトで相対パスを絶対パスに変換する正しい方法 #Bash - Qiita](https://qiita.com/ko1nksm/items/f7e9becee2e651004e14)


## その他
<details>
  <summary>リンク</summary>

  - [POSIX準拠シェルスクリプトだけで1秒未満sleepを実現する](https://qiita.com/ko1nksm/items/725a1ac53fab7991b0ee)
  - [シェルスクリプトのechoで”問題なく”色をつける(bash他対応)](https://qiita.com/ko1nksm/items/095bdb8f0eca6d327233)
  - [シェルスクリプト (bash等) で if - then - else の中身をコメントアウトした時のエラーの回避方法](https://qiita.com/ko1nksm/items/684ba8377cd268edca0d)
  - [sedで拡張正規表現 (ERE) を使う時は -r ではなく -E オプション（POSIX Issue 8 準拠）を使いましょう](https://qiita.com/ko1nksm/items/6c0d8e6226a29ea41f07)
  - [POSIX 準拠のシェルスクリプトでは find | xargs よりも find -exec {} + を使うべき！](https://qiita.com/ko1nksm/items/9ff1f212255e8520070c)
  - [シェルスクリプトの配列・連想配列の書き方まとめ（全POSIXシェル対応、実装の違いと考察）](https://qiita.com/ko1nksm/items/bfe95cc72eb8ec31c11f)
  - [シェルスクリプトのコマンド置換 $(...) の出力は変数に入れないとエラー処理ができないという話](https://qiita.com/ko1nksm/items/7fd65e5a8e0c15abbd03)
  - [シェルスクリプトの if は3分で簡単にマスターできる #Bash - Qiita](https://qiita.com/ko1nksm/items/42ce398c17b1b55d216b)
  - [【脱sed】いい加減シェルスクリプトで文字列をsedで置換するなんてやめよう #Linux - Qiita](https://qiita.com/ko1nksm/items/b4b342f77f6d3ee1a0a9)
  - [シェルスクリプト用のファイル名・拡張子取得･パス正規化ライブラリ #Bash - Qiita](https://qiita.com/ko1nksm/items/d6b475b5167b7da1317c)
  - [シェルスクリプトで文字列の分割 (split) と結合 (join) をする時のベストプラクティス #Bash - Qiita](https://qiita.com/ko1nksm/items/d39572473ab9b38437b1)
  - [シェルスクリプトでシェル関数・外部コマンドのタイムアウトを行う関数の実装 #Bash - Qiita](https://qiita.com/ko1nksm/items/ccbe39bc12a5ae4ba7b6)
  - [シェルスクリプトで標準出力と標準エラー出力に別々の色をフィルタでつける #Bash - Qiita](https://qiita.com/ko1nksm/items/5fefac367b751932fc1c)
  - [kill コマンドの使い方まとめ #Bash - Qiita](https://qiita.com/ko1nksm/items/842205234c2b86119fac)
  - [たった一行で正しく .env をシェルスクリプトに読み込む方法（と .env の仕様について） #ShellScript - Qiita](https://qiita.com/ko1nksm/items/1c3ae628081e4e9c8ad2)
</details>

## 雑学、他
<details>
  <summary>リンク</summary>

  - [シェルスクリプトの関数の書き方 functionや()の本当の違いとは？ 〜 あなたの知らないシェル関数の真実](https://qiita.com/ko1nksm/items/ff98d324b7899e17a24e)
  - [どこでも動くシェルスクリプトを書くための ～ POSIXモードの基礎知識（前編）](https://qiita.com/ko1nksm/items/14151d2dc534f558b027)
  - [どこでも動くシェルスクリプトを書くための ～ POSIXモードの基礎知識（後編）](https://qiita.com/ko1nksm/items/3f38862325c05f9b0a7e)
  - [シェルスクリプトは変数代入で = の前後にスペースを置けない！･･･の本当の理由を知ると優れた文法が見えてくる](https://qiita.com/ko1nksm/items/9650ed1fc21d668f2732)
  - [POSIXコマンド出力のインデント・カラム間の「空白の数が環境によって異なるのはPOSIXに準拠した動作」であるという話](https://qiita.com/ko1nksm/items/0d50ca13025120d78188)
  - [POSIXで標準化されているパスが /, /dev, /dev/console, /dev/null, /dev/tty, /tmp の6つしかない理由](https://qiita.com/ko1nksm/items/2ec6a112ff20f23f0d95)
  - [シェルスクリプトの長所と短所のまとめ](https://qiita.com/ko1nksm/items/71696aaafe6b6ae9584b)
  - [シェルスクリプトの \[ は /bin/\[ と言ったり \[ "x$var" = "xval" \] と書く人はオジサン](https://qiita.com/ko1nksm/items/f772b782a760bbfa1b28)
  - [GNU grep は /dev/null に出力すると、処理速度が異常に速くなる件について](https://qiita.com/ko1nksm/items/4a1932963c69448a138f)
  - [POSIX準拠のシェルスクリプトを書くための2つの凄いライブラリ](https://qiita.com/ko1nksm/items/efb9693a79412f445a83)
  - [シェルスクリプトの正しい実行方法は一つだけ！ ～ sh や source で実行するのが良くない理由とシバンの話 #Linux - Qiita](https://qiita.com/ko1nksm/items/358486a94fa0e739ee03)
  - [シェルスクリプトでlsをパイプでつなぐのはなぜ悪いのか ～ ShellCheck: SC2010, SC2011, SC2012 とファイル名改行問題 #ShellScript - Qiita](https://qiita.com/ko1nksm/items/fb42b741f5d176996ec1)
  - [envsubstの本来の使い方はシェルスクリプト用のテンプレートエンジンではない #ShellScript - Qiita](https://qiita.com/ko1nksm/items/2769edf52db7cd7b4b3d)
  - [シェルスクリプトで日付処理ならdateコマンドは投げ捨ててDateutilsを使おう！ #Linux - Qiita](https://qiita.com/ko1nksm/items/46f74707693213a0da3d)
  - [【衝撃の罠】bashスクリプトのパフォーマンス測定は、対話シェルでやっても無意味だ！ #Linux - Qiita](https://qiita.com/ko1nksm/items/f6c033c194935b642a39)
  - [高い移植性と生産性を両立するソフトウェアを書くのに必要な知識と考え方 〜30年前のPOSIXシェルにも対応するシェルスクリプトはどうやって実現させたのか〜 #Bash - Qiita](https://qiita.com/ko1nksm/items/ba66bf0c3f574647ad25)
  - [シェルスクリプトはパイプで並列処理すれば速い･･･は神話！ #Bash - Qiita](https://qiita.com/ko1nksm/items/936f15702eb962a83a95)
  - [たった一行で正しく .env をシェルスクリプトに読み込む方法（と .env の仕様について） #ShellScript - Qiita](https://qiita.com/ko1nksm/items/1c3ae628081e4e9c8ad2)
  - [angel_p_57 - Qiita](https://qiita.com/angel_p_57?page=2)
</details>
