# Gitのインストール
* Checkout as-is, commit as-is
***
# クライアント側の設定
## Gitのグローバル設定
### ユーザ設定
> git config --global user.email "your_email@example.com"  
> git config --global user.name "your_name"
### 日本語名を表示
> git config --global core.quotepath false
## SSHキーの用意
> ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
* `id_rsa`と`id_rsa.pub`というファイルが生成される。
***
# サーバ側の設定
## Gitのグローバル設定
* クライアント側の設定と同様
## リポジトリの作成
> mkdir /c/repos  
> mkdir /c/repos/sample.git  
> cd $_  
> git init --bare --shared  
## SSH接続の設定
> cd /c/'Program Files'/Git/etc/ssh  
> ssh-keygen -t rsa -f ssh_host_rsa_key
## SSHサーバの起動
> /usr/bin/sshd.exe
***
# クライアント側の公開鍵を、サーバ側に登録
## クライアント側の作業
### 公開鍵をサーバに転送
> cd /c/Users/ユーザ名/.ssh  
> scp id_rsa.pub user@gitserver:/c/Users/ユーザ名/.ssh
## サーバ側の作業
### 公開鍵の登録
> cd /c/Users/ユーザ名/.ssh  
> cat id_rsa.pub >> authorized_keys
***
# リポジトリの複製
## クライアント側 ⇒ サーバ側
* とりあえず、使う可能性のあるコマンドを羅列
> git remote -v  
> git remote add origin ssh://user@gitserver/c/repos/sample.git  
> git remote set-url origin ssh://user@gitserver/c/repos/sample.git  
> git push
## サーバ側 ⇒ クライアント側
> git clone ssh://user@gitserver/c/repos/sample.git
