## まずはGit を使えるようにしよう

### Git をパソコンにインストールする。

Git Bashを下記からインストール。
https://msysgit.github.io/


インストール後にGitBashを起動して以下のコマンドが表示されていれば問題なし。
※xのところには数字が入ります。
<pre>
$ git --version
git version x.x.x
</pre>


### Git の初期設定を行う。

ユーザー名とメールアドレスを登録します。

既に設定済みかどうかを確認するには、以下のコマンドで確認できます。
<pre>
$ git config --global --list"
</pre>

登録は以下のようにして実施します。
<pre>
$ git config --global user.name "名前"
$ git config --global user.email "メールアドレス"
</pre>


### リポジトリを作成してみる。

まずソース管理をを行うためのフォルダを作成します。
<pre>
$ mkdir git_practice
</pre>

次に、作成したフォルダに移動します。
<pre>
$ cd git_practice
</pre>

この時点ではフォルダは空です
<pre>
$ ls -a
.  ..  
</pre>


ここで、このフォルダをgitのリポジトリにします。
<pre>
$ git init
Initialized empty Git repository in c:/tmp/git_practice/.git/
</pre>

同じようにフォルダを確認してみると
<pre>
$ ls -a
.  ..  .git
</pre>
このように.gitという隠しフォルダが作成されています。
この状態がGitのリポジトリが作成されていると状態です。

### ファイルを保存してみる。

新規でファイルを作成してみて下さい。viエディタの使い方が分からない人はメンターに聞いてください。
<pre>
$ vi hello.txt
</pre>

この状態は、ファイルは作成されたがリポジトリにはこのファイルは反映されていない状態となります。
なのでまずこの編集（今回はhello.txt）をリポジトリに含めて管理するためのコマンドを実行します。
<pre>
$ git add hello.txt
</pre>
add の後ろはリポジトリに含めたいファイル名。すべて含む場合は.(ピリオド)にします。

最後に、この編集に対してコミットを行います
<pre>
$ git commit -m "初期コミット"
[master (root-commit) 531569e] 初期コミット
 1 file changed, 1 insertion(+)
 create mode 100644 hello.txt
</pre>
commit -m の後ろはコミットメッセージです。あとで何の為に編集を行ったかが分かるようなメッセージを残すように心がけて下さい。

git log コマンドを実行して、コミットの履歴が表示されれば正常です。
<pre>
$ git log -1
commit 531569e609f71d151336df49053e793b9b1b2bca
Author: yuichisuzuki <yuichisuzuki@crooz.co.jp>
Date:   Tue Jul 28 18:53:39 2015 +0900

    初期コミット
</pre>

## GitHub のリポジトリを使ってみよう

以上は自分のPCの中での操作です。
ただこの状態だと、別のPCで作業を行うときであるとかPCがクラッシュしてしまった時など、ソースの管理が煩雑になるのであまり宜しくありません。
そこでサーバー上のリポジトリに自分のPCで作成したデータを保存します。
自分のPCのリポジトリのことをローカルリポジトリ、サーバー上のリポジトリのことをリモートリポジトリといいます。

### Git Hub にリポジトリを作成

https://github.com/new から新規でリポジトリを作成します。
Initialize this repository with a READMEのチェックは今回外してください。

最後に「Create Repository」ボタンを押して完了です。

### Git HubのリポジトリにローカルPCのソースをPUSH

以下、自分のローカルPCのソースをGitHubのサーバー上に保存します。
この保存を行う作業のことをPUSHといい、今からその作業を行っていきます。

注意！：原則GitHub にPUSHした段階で、インターネット上ですべての人がそのコードを見れることになります。
　　　　なので個人情報、IPアドレス、電話番号などはソース中に書かないこと。大変なことになるかも！

まず、保存するGitHub 上のリポジトリ情報を登録します。以下のコマンドをローカルPC内のリポジトリで実施します。

<pre>
$ git remote add origin https://github.com/[githubアカウント]/[github上のリポジトリ名].git
</pre>
これは origin という名前で、 https://github.com/[githubアカウント]/[github上のリポジトリ名].git
の別名を登録して、あとあと使いやすくするために行います。
またoriginというのは新規にcloneしたときにもデフォルトで作成される別名です。


次に、以下のコマンドを実施して、実際にPUSH します。
<pre>
$ git push -u origin master
Username for 'https://github.com':[自分のGithubアカウント]
Password for 'https://[自分のGithubアカウント]@github.com':[自分のGithubパスワード]
Counting objects: 3, done.
Writing objects: 100% (3/3), 236 bytes | 0 bytes/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To https://github.com/suzukiyuichi/git_practice.git
 * [new branch]      master -> master
Branch master set up to track remote branch master from origin.
</pre>

さきほど、https://github.com/[githubアカウント]/[github上のリポジトリ名].git に origin という別名を付けたので
push 時に origin を指定しています。
origin はあくまでも別名なので、直接に
<pre>
$ git push -u https://github.com/[githubアカウント]/[github上のリポジトリ名].git master
</pre>
と書いてもpush出来ます

## README.md を書いてみよう

以上がリポジトリ作成からpushまでの基本的な流れです。
次にREADME.mdを作成してみましょう。README.mdはGithubでリポジトリを検索した際に表示される「初めにお読みください」的なテキスト文です。

例：）https://github.com/suzukiyuichi/GitLabUtil

### GitHubの自分のリポジトリのURLを開く

ブラウザ上でhttps://github.com/[githubアカウント]/[github上のリポジトリ名] にアクセスして、「Add a README」ボタンをクリックする。

### README.md を作成する

画面のPreviewタブを見ながらREADME.mdを作成していきます。

### README.md ファイルをコミットする

最後にREADME.md ファイルをコミットします。
実際にはその他のファイルと同様にREADME.mdもGitのリポジトリ内での管理となるので、画面の下に「Commit new file」の欄にコメントを記載して「Commit New File」をクリックして下さい。

遷移後の画面の最下部にREADME.mdが表示されていれば終了です。

## ソーシャルコーディングをしてみよう(時間が余れば)

ここからが本番です。
GitHubはソースを共有するサービスです。
要するに他人が作成しているソースに対して、こうしたほうがもっとよくなる！。これはバグだから俺が直すんだ！的なことが行えるようになります。
以下が基本的な流れです。

① 要望を出したいリポジトリを個人作業用に複製する。（fork）
② 複製した個人リポジトリのローカルリポジトリを個人のPCに作成する(clone)
③ 要望をissueとして作成する(github上でのissueの作成)
④ 修正を個人PCのリポジトリに保存する(commit　※コミットメッセージに#issue番号を含める)
⑤ 個人のリモートリポジトリに保存する(push)
⑥ 要望を出したいリポジトリに「俺の要望をソースでかいたから、あなたのリポジトリ内のソースに入れさせて！」のメッセージを送る(github上でのpull requestの作成)
⑦ 承認する ※要望を出したいリポジトリのオーナーの作業