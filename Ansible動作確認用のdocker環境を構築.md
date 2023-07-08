# Ansible動作確認用のdocker環境を構築
## 概要
- ansibleの動作確認を行うため、ローカル実行できるdocker環境を構築する
- OSはrockylinux9を利用する

## docker側の構成
### ディレクトリ構成
```
.
├── ansibel
├── docker-compose.yml
└── dockerfile
```

### Dockerfile
``` {.line-numbers}
FROM rockylinux:9

RUN dnf update -y \
  # ansible実行に必要なものをインストール
  && dnf install -y epel-release \
       openssh-server \
       openssh-clients \
  && dnf install -y ansible \
  # rootでの接続を許可する
  && echo "root:root" | chpasswd \
  && sed -i -e "s/^#PermitRootLogin.*/PermitRootLogin yes/" /etc/ssh/sshd_config

EXPOSE 22
```

### 参考URL
1. [How to Install Ansible on Rocky Linux 8 or Almalinux](https://linux.how2shout.com/how-to-install-ansible-on-rocky-linux-8-or-almalinux/)
1. [ssh接続でrootによるログインを許可するには](https://atmarkit.itmedia.co.jp/flinux/rensai/linuxtips/422sshokroot.html)

## Ansible側の構成
### ディレクトリ構成
```
```

### 参考URL
1. [コマンドラインツールの使用](https://docs.ansible.com/ansible/2.9_ja/user_guide/command_line_tools.html)
1. [ansible --playbook-dir <BASEDIR>](https://docs.ansible.com/ansible/2.9_ja/cli/ansible.html#cmdoption-ansible-playbook-dir)