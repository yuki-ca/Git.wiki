# リモート関連のコマンド
## リモートの表示
* $ git remote -v
## リモートリポジトリの追加
* $ git remote add origin ssh://usr@gitsever/c/repos/sample.git
## リモートからのフェッチ
* $ git fetch [remote-name]  
リモートリポジトリをローカルリポジトリに反映する。  
作業ディレクトリは影響を受けない。  
## リモートからのプル
* $ git pull  
フェッチを行い、自動でリモートブランチを現在のブランチにマージする。
## リモートへのプッシュ
* $ git push [remote-name] [branch-name]
## リモートの調査
* $ git remote show origin
