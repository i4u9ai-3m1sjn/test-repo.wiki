# 【tips】Docker
## volumes指定時にマウントできないエラーが発生する
- エラーログ
    ```
    Error response from daemon: failed to mount local volume: mount ./src:/var/lib/docker/volumes/    add-project_projects/_data, flags: 0x1000: no such file or directory
    ```

**対処方法**
- すでに存在するvolumeを削除する
