# WSL2内へのDocker環境構築手順

## Docker Desktopのインストール
1. [docker-desktop](https://www.docker.com/products/docker-desktop)からインストーラをダウンロードし、インストーラを実行。
1. "Configuration"で、"Enable WSL 2 Windows Features"にチェックが入った状態でOkを押下。
1. ユーザーをDockerグループに所属させる
    ```
    # dockerグループがなければ作る
    sudo groupadd docker

    # 現行ユーザをdockerグループに所属させる
    sudo gpasswd -a $USER docker

    # dockerデーモンを再起動する (CentOS7の場合)
    sudo systemctl restart docker
    ```

## docker-composeのインストール
1. 以下を実行する
    ```
    sudo curl -L "https://github.com/docker/compose/releases/download/1.25.0/docker-compose-(uname -s)-(uname -m)" -o /usr/local/bin/docker-compose
    sudo chmod +x /usr/local/bin/docker-compose
    ```
