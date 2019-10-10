# Gitの概要
## 参考
* [サルでもわかるGit入門](https://backlog.com/ja/git-tutorial/)
* [Pro Git Book](https://git-scm.com/book/ja/v2)
## バージョン管理システム
* 集中バージョン管理システム　←　VSS  
* 分散バージョン管理システム　←　Git  
* イメージ図
## Gitの良いところ（VSSと比べて）
* データ損失リスクが低い！（自然にバックアップ）
* 誰かがチェックアウトすると他の人は編集不可・・・が無い！
* ネットワークが繋がっていなくても開発作業を続けられる！
* 履歴管理がプロジェクト単位（VSSはファイル単位）
* Branchにより、複数のプロジェクトを平行開発できる！
* マージが面倒？自動でやってくれます！（ある程度）
# Localでの作業
## Gitのインストール
* <<https://git-scm.com/download>>
* as-is,as-is?
* Git Bash（コマンドラインツール）
## 初期設定
* $ git config --global user.name "hareyama"
* $ git config --global user.email hareyama@example.com
* $ git config --list
## Gitリポジトリの取得（２つの方法）
### 1. 既存のプロジェクトから新たに作成　★
* $ git init
* .git ディレクトリ
* $ git add .
* $ git commit -m 'first commit'
### 2. 既存のGitリポジトリをクローン
* $ git clone ssh://usr@gitserver/c/repos/sample.git
## ３つの状態
* 修正済み　　　：ファイルに変更を加えた状態
* ステージ済み　：コミットの準備ができた状態
* コミット済み　：ファイルの変更を確定した状態
## 状態の確認
* Git Status
## ファイルの無視
* $ touch .gitignore
## ファイルの比較
### 作業ディレクトリとステージングエリアの比較
* $ git diff
### ステージングエリアと直近のコミットの比較
* $ git diff --staged
### 他のツールで比較（要設定。WinMergeなど）
* $ git difftool
## ファイルの削除
* $ git rm log/\\*.log
* '\\'は、Gitによるファイル名の展開
## ファイルの移動（ファイル名の変更）
* $ git mv file_from file_to
## コミット履歴の閲覧
* $ git log
* $ git log --pretty=format:"%h %s" --graph
## コミットのやり直し
追加し忘れたファイルを追加して、  
直前のコミットを上書き（コメントも修正できる）
* $ git commit -m 'initial commit'
* $ git add forgotten_file
* $ git commit --amend
## ファイルへの変更の取り消し
* $ git checkout -- filename
## Branchについて
### Branchの一覧
* $ git branch
### Branchの作成
* $ git branch [ブランチ名]
### Branchの状態確認
* $ git log --oneline --decorate --graph --all
### Branchの切り替え
* $ git checkout [ブランチ名]
### Branchの削除
* $ git branch -d [ブランチ名]
### Branchのマージ
* git checkout [ブランチ名（マージ先）]
* git merge [ブランチ名（マージ元）]
### 練習問題１（コンフリクトなし）
masterブランチ：現行製品版  
featureブランチ：次版の機能追加（ファイルの追加）  
hotfixブランチ：バグ修正（行の追加・編集）  
マージ（hotfix -> master）  
マージ（feature -> master）
### 練習問題２（コンフリクトあり）
masterブランチ：メッセージの表示  
featureブランチ：メッセージ内容の変更  
hotfixブランチ：特定の条件時のみメッセージ表示  
マージ（hotfix -> master）  
マージ（feature -> master）  
# [[Server構築へ|Git Server]]
# [コマンド集](https://github.com/androidh2/car_calc/wiki/Git)