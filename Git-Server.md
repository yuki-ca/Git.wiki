# Gitのインストール
* Checkout as-is, commit as-is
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
