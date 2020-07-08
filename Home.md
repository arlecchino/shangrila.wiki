# Windows10による環境構築手順

## WSL2のインストール
1. 管理者権限でPowerShellを立ち上げて、以下を実行する。
    ```
    # WSLを有効にする
    sudo dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
    # VMを有効にする
    sudo dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
    
    # wslのデフォルトバージョンを2に設定する
    sudo wsl --set-default-version 2
    ```

1. MicrosoftストアからWSL用Ubuntuをインストールする。

## Gitインストール
1. aptからgitをインストールする
    ```
    sudo apt update
    sudo apt upgrade
    sudo apt install git
    ```
1. ssh鍵の生成
    ```
    ssh-keygen -t rsa -b 4096 -C "メールアドレス"
    sudo chmod 600 ~/.ssh/id_rsa
    ```

## シェルをfishに設定する
1. fishのインストール
    ```
    sudo apt-add-repository ppa:fish-shell/release-2
    sudo apt-get update
    sudo apt-get install fish
    ```
1. fisherのインストール
    ```
    curl https://git.io/fisher --create-dirs -sLo ~/.config/fish/functions/fisher.fish
    ```
1. agnosterのインストール
    ```
    fisher add oh-my-fish/theme-agnoster
    ```
1. Powerline fontのインストール
    ```
    git clone https://github.com/powerline/fonts.git
    mv fonts /mnt/c/
    ```
    Cドライブ直下にfontsフォルダが移動したと思うので、C:¥fonts¥SourceCodePro¥Source Code Pro for Powerline.otf をダブルクリックし、フォントをインストール。

## WindowsTerminalの設定
1. MicrosoftストアからWindowsTerminalをインストール
1. WindowsTerminalのsetting.jsonのUbuntuのプロファイルに以下を追加する
    ````
    "commandline": "wsl.exe -d Ubuntu-20.04 -u WSLユーザー名"
    "colorScheme": "One Half Dark"
    "cursorShape": "underscore"
    "fontFace" : "Source Code Pro for Powerline"
    "fontSize": 9
    ````
    また「defaultProfile」をUbuntuのguidに書き換える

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
