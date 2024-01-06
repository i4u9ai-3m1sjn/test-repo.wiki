# 【tips】Git
## 今までcloneできていたのに急にRPCエラーが発生した
結果的に以下を実行することで解決した。  
原因がよくわかっていない。。。  
```sh
git config --global http.postBuffer 524288000
```

**参考URL**
- [GitLabをオンプレで利用していてgit clone中にearly EOFエラーでクローンできない場合の対処法](https://kdnakt.hatenablog.com/entry/2019/07/13/080000)](https://kdnakt.hatenablog.com/entry/2019/07/13/080000)
- [GitでCloneしようとするとearly EOFエラーが発生した](https://qiita.com/cacahuatl/items/4d763e98f3934e3569ca)
- [git clone エラー: RPC が失敗しました。カール 92 HTTP/2 ストリーム 0 が正常に閉じられませんでした: INTERNAL_ERROR (err 2)](https://gitlab.com/gitlab-org/gitlab/-/issues/9371)
