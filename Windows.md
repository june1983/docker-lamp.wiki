こちらのドキュメントはWindowsユーザーを対象にしています。

## WSLを有効にする
Windowsで「Windowsの機能の有効化または無効化」を開きます。
Windowsの画面下部検索欄で「Windowsの機能」といった形で検索すると出てきますので、

* Linux用Windowsサブシステム
* 仮想マシンプラットフォーム

にチェックを入れます。

![image](https://github.com/june1983/docker-lamp/wiki/images/screenshot_01.jpg)

![image](https://github.com/june1983/docker-lamp/wiki/images/screenshot_02.jpg)

## WSL2を既定のバージョンとして設定する
WindowsのPowerShellを起動し、次のコマンドを実行します。

``` 
wsl --set-default-version 2
```
※表示されない場合、--set-default-versionコマンドが存在しないと言われてしまう場合、「Windowsの機能の有効化または無効化」から「Hyper-V」を有効にしてみてください。

## Microsoft Storeから最新のUbuntuをインストールする
Microsoft Storeで「Ubuntu」で検索し「Ubuntu 20.04 LTS」を選択しインストールします。
Windowsの画面下部検索欄で「Store」といった形で検索すると出てきます。

## Ubuntuを起動しユーザーとパスワードを作成する
画面指示に従って任意のユーザ名とパスワードを設定し、ログインします。

## Docker Desktop をインストールする
以下のサイトからダウンロードが可能です。
https://www.docker.com/products/docker-desktop/

1. 「Download for Windows」をクリックするとダウンロード開始します。
2. インストールを開始し、「Install required Windows components for WSL 2」のチェックを入れたまま「OK」で進めます。
3. Windowsからいったんログアウトするように言われるので、いったんログアウトして再度サインインすると完了です。

## Dockerの有効化

Dockerデスクトップを起動し、「Start」→「Skip tuotrial」→「Settings（歯車アイコン）」と進め「Use the WSL 2 based engine」にチェックが入っていることを確認します。

![image](https://github.com/june1983/docker-lamp/wiki/images/screenshot_03.png)

さらに設定の「Resoures」→「WSL integration」→ 「Enable integration with additional distros:」の「Ubuntu」をONにして「Apply & restart」する

![image](https://github.com/june1983/docker-lamp/wiki/images/screenshot_04.png)

この状態にすることで、PowerShellからもWSL2からもDockerが呼び出せるようになります。

 **注意点：Dockerの有効化が完了したら必ずUbuntuからログアウトして、ログインし直してください。** 

## Gitの設定（重要）
**WSL2のUbuntuは環境によって、改行コードの設定が異なる場合があります。
なので、下記コマンドを実行して、改行コードをLFに統一しておいてください。**

```
git config --global core.autocrlf false
```

**WSLからBacklogのリポジトリにHTTPSで`git pull / git push`をするたびに、ユーザー名とパスワードを毎回聞かれるのが面倒なので、下記のコマンドを実行して、あらかじめ認証情報を保存しておくと便利です。**

```
git config --global credential.helper store
```

※こちらのコマンドを実行すると、初回認証時に`~/.git-credentials`というファイルが作成され、ここに認証情報が保存されます。

## コマンドプロンプトまたはPowerShellを起動し、Ubuntuにログインする

1. コマンドプロンプトまたはPowerShellを起動した状態で、次のコマンドを実行します。
    
```
wsl  ~ -d Ubuntuのバージョン名
例） wsl ~ -d Ubuntu-22.04
```

※以下のコマンドで、Ubuntuのバージョン名が確認できます。

```
wsl -l
```

【注意】ここで`wsl`コマンドだけを実行すると、WSLからWindowsファイルシステム（/mnt/c）へ常時マウントしている状態となり、DockerをWSLで立ち上げる時に、パフォーマンスが悪くなります。

2. Ubunttuのホームディレクトリに移動するので、ここにプロジェクトフォルダを作成します。

```
mkdir myproject
```

※ `mkdir`はフォルダを作成するコマンドです。

※ちなみにですが、コマンドではなくWindowsエクスプローラーからもファイルを作成できます。
[エクスプローラー] を開いて、画面左サイドバーの最下部にペンギンのアイコンがあるので、クリックしてください。
[Ubutu-20.04] => [home] => [ユーザ名] ホームディレクトリに移動して、右クリックで新規フォルダを作成してください。

## makeコマンドのインストール
WSLのUbuntuにログインしている状態で、次のコマンドを実行してください。

```
sudo apt install make
```

途中で何か聞かれたら YES(Y) と答えてください。

インストールが完了したら
`make -v` でバージョン確認してインストールの有無を確かめます。

> GNU Make 4.1
> Built for x86_64-pc-linux-gnu
> Copyright (C) 1988-2014 Free Software Foundation, Inc.
> License GPLv3+: GNU GPL version 3 or later http://gnu.org/licenses/gpl.html
> This is free software: you are free to change and redistribute it.
> There is NO WARRANTY, to the extent permitted by law.

このように表示されるとOKです




**▼参考記事**

[ゼロからわかるLinuxサーバー超入門 Ubuntu対応版](https://gihyo.jp/book/2023/978-4-297-13427-3/content/wsl2install)

[WSL2+Docker環境構築手順](https://zenn.dev/ttani/articles/wsl2-docker-setup)
