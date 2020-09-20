[逆引きgitコマンド](https://backlog.com/ja/git-tutorial/reference/)

**ローカルリポジトリの作成**

git bash から対象のフォルダに移動し下記のコードを実行

`git init`

**すべてのファイルをステージングエリアに追加する**

`git add -A`

**編集したファイルをまとめてステージングエリアに追加する**

`git add .`

**コミットする**

`git commit`

**編集したファイルをコミット**

`git commit .`

**vimの使い方**

* i 編集モード
* esc 編集モードを抜ける
* :wq 保存して終了
* :q! 保存しないで終了

**コミットメッセージを同時に実行する**

`git commit -m "commit message"`

**直前にコミットしたメッセージを変更する**

`git commit --amend`

**差分を表示する**

`git diff`

**リモートリポジトリの情報を追加**

`git remote add origin https://github.com//awesome.git`

**ローカルリポジトリをプッシュしてリモートリポジトリへ反映させる（git push）**

`git push origin master`