# Windows10 HoneへのWSL2環境構築手順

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

## 開発ツールインストール
1. aptからインストールする
    ```
    # Linuxシステムアップデート
    sudo apt update && sudo apt upgrade -y

    # curl, git, zipをインストール
    ## add-apt-repository コマンドを使うために software-properties-common もインストールしておく
    ## https通信を可能にするために apt-transport-https, ca-certificates もインストールしておく
    sudo apt install -y vim curl git gcc make zip openssl libssl-dev libbz2-dev zlib1g-dev libreadline-dev libsqlite3-dev software-properties-common apt-transport-https ca-certificates g++ build-essential

1. github登録用にssh鍵を生成
    ```
    ssh-keygen -t rsa -b 4096 -C "メールアドレス"
    mkdir ~/.ssh/github
    mv ~/.ssh/id_rsa* ~/.ssh/github/
    sudo chmod 600 ~/.ssh/github/id_rsa
    ```

## シェルをfishに設定する
1. fishのインストール
    ```
    sudo apt-get install software-properties-common
    sudo apt-add-repository ppa:fish-shell/release-3
    sudo apt-get update
    sudo apt-get install fish
    chsh -s /usr/bin/fish
    ```
1. fisherのインストール
    ```
    curl -Lo ~/.config/fish/functions/fisher.fish --create-dirs https://git.io/fisher
    ```
1. Fishテーマのインストール
    ```
    fisher add oh-my-fish/theme-bobthefish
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
