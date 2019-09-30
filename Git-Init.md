# Gitの概要
## バージョン管理システム
* 集中バージョン管理システム　←　VSS  
* 分散バージョン管理システム　←　Git  
## Gitの良いところ（VSSと比べて）
* イメージ図
* データ損失リスクが低い！（自然にバックアップ）
* 誰かがチェックアウトすると他の人は編集不可・・・が無い！
* Branchにより、複数のプロジェクトを平行開発できる！
* マージが面倒？自動でやってくれます！（ある程度）
# Local
## Gitのインストール
* <<https://git-scm.com/download>>
* Git Bash（コマンドラインツール）
## 初期設定
* $ git config --global user.name "hareyama"
* $ git config --global user.email hareyama@example.com
## Gitリポジトリの取得
### 1. 既存のプロジェクトから新たに作成　★
* $ git init
* .git ディレクトリ
### 2. 既存のGitリポジトリをクローン
## ３つの状態
* 修正済み　　　：ファイルに変更を加えた状態
* ステージ済み　：コミットの準備ができた状態
* コミット済み　：ファイルの変更を確定した状態

# Server