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

    # Linuxbew の動作に必要な curl, git, ruby をインストール
    ## openjdk は android 開発を行う時など必要になるタイミングが多いため一応インストールしている
    ## zlib1g-dev, libssl-dev, libbz2-dev, libsqlite3-dev, libffi-dev は Python ビルドに必要
    ## add-apt-repository コマンドを使うために software-properties-common もインストールしておく
    ## https通信を可能にするために apt-transport-https, ca-certificates もインストールしておく
    sudo apt install -y vim curl git ruby openjdk-14-jdk \
        zlib1g-dev libssl-dev libbz2-dev libsqlite3-dev libffi-dev \
        software-properties-common apt-transport-https ca-certificates

    # Linuxbrew (Linux版の Homebrew パッケージマネージャ) 導入
    ## Linuxbrew を使うことで最新の開発ツール等を導入しやすくなる
    sh -c "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install.sh)"
    ## PATHを通す
    echo 'export PATH="/home/linuxbrew/.linuxbrew/bin:$PATH"' >> ~/.bashrc
    source ~/.bashrc

    ## Linuxbrew をアンインストールする場合
    # $ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/uninstall)"
    ## 残ってしまった場合は直接ディレクトリ削除
    # $ sudo rm -rf /home/linuxbrew/

    # Linuxbrew で各種開発ツールを導入
    ## curl や git などは、最新版を使う方が良いため、改めて Linuxbrew で導入しなおす
    brew install curl git wget gcc zlib libzip bzip2 readline openssl pkg-config autoconf
    ```
1. ssh鍵の生成
    ```
    ssh-keygen -t rsa -b 4096 -C "メールアドレス"
    sudo chmod 600 ~/.ssh/id_rsa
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
