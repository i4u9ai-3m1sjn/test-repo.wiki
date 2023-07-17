# CloudBuildでコンテナを起動し、コンテナ上でAnsibleを実行する。変更を加えたコンテナをイメージ化する

## 概要
CloudBuildでDockerイメージを作成し、ArtifactRegistryにアップロードする。  
作成するイメージは、CloudBuild上でコンテナを起動し、起動したコンテナにAnsibleを実行したものをイメージ化する。

## 準備物
- Dockerfile
- docker-compose.yml
- Ansibleプレイブック
- GoogleCloud環境
    - ビルド構成ファイル

## Dockerfile
- コンテナのOSはrockylinux9を利用
- Asnible実行用のansibleをインストール
- localhostで実行するのでsshは不要
``` {.line-numbers}
FROM rockylinux:9

RUN dnf update -y \
  # ansible実行に必要なものをインストール
  && dnf install -y epel-release \
  && dnf install -y ansible
```

## docker-compose.yml
- 起動させたままにするため`tty: true`を設定
```yml {.line-numbers}
services:
  test-ansible-on-rockylinux:
    build:
      context: .
      dockerfile: dockerfile
    tty: true
    volumes:
      - ./:/tmp/ansible
```

## Ansibleプレイブック
- ディレクトリ構成  
  ```
  ansible/
  ├── hosts
  └── playbook.yml
  ```
- hostsはlocalhostを指定するだけ  
  ```
  [target]
  localhost
  ```
- テスト実行のためデバッグメッセージ出力のみ  
  ```yml {.line-numbers}
  ---
  - hosts: target
    tasks:
      - name: debug
        debug:
          msg: 'test'
  ```

## GoogleCloud実行環境
### ビルド構成ファイル
```yml {.line-numbers}
steps:
  - name: gcr.io/cloud-builders/docker
    args:
      - '-c'
      - |
        docker compose up -d --build
        docker ps -a | grep test-ansible-on-rockylinux | awk '{print $1}' | xargs -I{} docker exec -i {} ansible-playbook -i /tmp/ansible/ansibel/hosts /tmp/ansible/ansibel/playbook.yml --connection=local
        docker ps -a | grep test-ansible-on-rockylinux | awk '{print $1}' | xargs -I{} bash -c 'docker stop {}&&docker commit {} asia-docker.pkg.dev/cloud-build-test230304/test-docker-repo/test-commit-image:v0.0.1'
    entrypoint: bash
images: ['asia-docker.pkg.dev/cloud-build-test230304/test-docker-repo/test-commit-image:v0.0.1']
```