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

