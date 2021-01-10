git 使い方メモ

起動したら、cd ~(ホームディレクトリ)に移動  
cd s5-todo-project

ブランチの移動（触りたい場所へ） <br>
git checkout "branch_name"

まずはリモートレポジトリ内のファイルをローカルにpull！！
$ git pull
※defaultのレポジトリ以外の場合は $ git pull origin "repository name(ex. test/develop)"

ファイルのアップロード
$ git status ※編集したファイルの確認　
$ git add "file name"
$ git commit -m "message"
$ git push [origin (repository name)]
※master以外を扱いたい場合は、初回push時に"git push -u [origin repo_name]"と書くことで
　次回から"git push"だけで指定したブランチにpushできるようになる

ブランチの移動
$ git checkout "repository name"

ファイルの削除
$ git rm "file name"
$ git commit -m "message"
$ git push [origin (repository name)]

HEADのコミットにあるファイルとローカルにあるファイルの差分を表示
$ git diff head

commitしたあと、pushする前に変更を取り消したい場合
$ git reset --hard "ハッシュ値"

コミットしたことを打ち消すコミット
$ git revert
※詳細は後ほど

わからないこと
・upstreamとは？
参考：https://gotohayato.com/content/455/

・ローカルファイルが作成されている場所は？
→Gitをインストールしたpath？
　⇛C:\Users\mikiya\s5-todo-project

・Git Bashのデフォルトエディタの変更方法
　→VSCodeに変更したい　最悪vimでも我慢
　　→ "code file_name"で開ける
