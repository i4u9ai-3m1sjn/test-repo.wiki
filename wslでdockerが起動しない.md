# wslでdockerが起動しない
## エラー内容
systemctlでstartするとエラーが発生する
```sh
$ systemctl start docker
System has not been booted with systemd as init system (PID 1).
Can’t operate.Failed to connect to bus: host is down.
```

## 原因
wsl.confがなかった。  
参考リンクより`/etc/wsl.conf`に`systemd=true`が必要とのこと。  

## 対応方法
自環境で確認したところファイル自体が存在しなかった。追加＆追記することで解消することを確認。

## 参考リンク
- [System has not been booted with systemd as init system (PID 1). Can’t operate.Failed to connect to bus:ホストが落ちています](https://kyrieee.com/wsl-error/2109/)