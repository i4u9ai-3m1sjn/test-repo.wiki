# 【tips】docker-compose
## Dockerコンテナ側のデータをマウント先に持ってくる
- コンテナ側の初期データをマウント先に保持したい場合に利用
    ```yaml
    volumes:
      projects:
        driver_opts:
          type: none
          device: ./src
          o: bind
    ```

**参考URL**
- [ホスト上のディレクトリをボリュームとしてマウントし，そのボリュームでコンテナへマウントする](https://zenn.dev/ningensei848/scraps/22b312d5195979)

## Dockerのボリュームドライバーについて（途中）
- [ボリュームの利用 | Docker ドキュメント](https://matsuand.github.io/docs.docker.jp.onthefly/storage/volumes/)
- [Docker Composeのトップレベルvolumesでホストのディレクトリをマウントする - ニューなんとなく書くブログ](https://blog.moo-channel.net/2017/04/24/docker-composenototupureberuvolumesdehosutonodeirekutoriwomauntosuru-2/)
- [Bind mounts | Docker Docs](https://docs.docker.com/storage/bind-mounts/#configure-bind-propagation)
- [Data Volume と Data Volume Container #Docker - Qiita](https://qiita.com/sokutou-metsu/items/b83b275198fc9594f5a4)
- [docker volume create — Docker-docs-ja 24.0 ドキュメント](https://docs.docker.jp/engine/reference/commandline/volume_create.html)
- [docker-compose　volumes定義とは？ #Docker - Qiita](https://qiita.com/keitean/items/23c75f834cc839ca9634)
- [Compose ファイル・リファレンス — Docker-docs-ja 1.11.0 ドキュメント](https://docs.docker.jp/v1.11/compose/compose-file.html)
