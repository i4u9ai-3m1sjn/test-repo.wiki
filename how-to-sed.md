# sedコマンドの使い方
## 使い方
```sh
sed OPTIONS... [SCRIPT] [INPUTFILE...] 
```

### 例
- 行頭が`#PermitRootLogin`から始まる箇所(最初にマッチしたものだけ)を`PermitRootLogin yes`に置き換える
    ```
    sed -i -e "s/^*#PermitRootLogin./PermitRootLogin yes" /etc/ssh/sshd_config
    ```

## コマンド
|コマンド|詳細|
|:---|:---|
|［s/置換前文字列/置換後文字列/］|（置換前文字列）で指定した文字列にマッチした部分を置換後文字列へ置き換える。また複数マッチした場合は先頭のみ置換を行い、対象全て置換を行う場合は［s/置換前/置換後/g］のように［-g］オプションを併用する|

## オプション
|オプション|詳細|
|:---|:---|
|e|スクリプトをコマンドに追加する。複数指定も可能。省略した場合、第一引数がコマンドとして処理される|
|i|直接ファイルを編集する|

## 参考URL
- [sed コマンド【使い方 まとめ】](https://tech-blog.rakus.co.jp/entry/20211022/sed)
- [sedの-eオプションは省略もできるが、引数の設定順に注意](https://it-ojisan.tokyo/sed-e-option/)