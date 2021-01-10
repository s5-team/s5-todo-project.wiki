git 使い方メモ<br><br>
<br>
起動したら、cd ~(ホームディレクトリ)に移動<br>
cd s5-todo-project<br>
<br>
ブランチの移動（触りたい場所へ） <br>
git checkout "branch_name"<br>
<br>
まずはリモートレポジトリ内のファイルをローカルにpull！！<br>
$ git pull<br>
※defaultのレポジトリ以外の場合は $ git pull origin "repository name(ex. test/develop)"<br>
<br>
ファイルのアップロード<br>
$ git status ※編集したファイルの確認　<br>
$ git add "file name"<br>
$ git commit -m "message"<br>
$ git push [origin (repository name)]<br>
※master以外を扱いたい場合は、初回push時に"git push -u [origin repo_name]"と書くことで次回から"git push"だけで指定したブランチにpushできるようになる<br>
<br>
ブランチの移動<br>
$ git checkout "repository name"<br>
<br>
ファイルの削除<br>
$ git rm "file name"<br>
$ git commit -m "message"<br>
$ git push [origin (repository name)]<br>
<br>
HEADのコミットにあるファイルとローカルにあるファイルの差分を表示<br>
$ git diff head<br>
<br>
commitしたあと、pushする前に変更を取り消したい場合<br>
$ git reset --hard "ハッシュ値"<br>
<br>
コミットしたことを打ち消すコミット<br>
$ git revert<br>
※詳細は後ほど<br>
<br>
わからないこと<br>
・upstreamとは？<br>
参考：https://gotohayato.com/content/455/<br>
<br>
・ローカルファイルが作成されている場所は？<br>
→Gitをインストールしたpath？<br>
　⇛C:\Users\mikiya\s5-todo-project<br>
<br>
・Git Bashのデフォルトエディタの変更方法<br>
　→VSCodeに変更したい　最悪vimでも我慢<br>
　　→ "code file_name"で開ける<br>
