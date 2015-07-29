## １．まずはGit を使えるようにしよう

### Git をパソコンにインストールする。

【Windowsの場合】
Git Bashを下記からインストール。
https://msysgit.github.io/

【Gitの場合】
まずxcodeが既にインストール済みの人はGit がインストールされています。
<pre>
$ git --version
</pre>
コマンドを実行してバージョン情報が取得できればインストール済みです。
インストールがまだの人は以下のコマンドを実行してください
<pre>
$ brew update
</pre>
<pre>
$ brew install git
</pre>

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
<br> 
<br> 
<br> 
## ２．GitHub のリポジトリを使ってみよう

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
<br> 
<br> 
<br> 
## ３．README.md を書いてみよう

以上がリポジトリ作成からpushまでの基本的な流れです。
次にREADME.mdを作成してみましょう。README.mdはGithubでリポジトリを検索した際に表示される「初めにお読みください」的なテキスト文です。

例：）https://github.com/suzukiyuichi/GitLabUtil

README.mdファイルはマークダウン記法という文法を用いて作成します。詳しくは以下を見ながら作成してみて下さい。
ちょっとカッコよく書けます。
* [GitHub Flavored Markdown (英文)](https://help.github.com/articles/github-flavored-markdown/)
* [脱GitHub初心者を目指す人のREADMEマークダウン使いこなし術](http://tokkono.cute.coocan.jp/blog/slow/index.php/programming/markdown-skills-for-github-beginners/)

### GitHubの自分のリポジトリのURLを開く

ブラウザ上でhttps://github.com/[githubアカウント]/[github上のリポジトリ名] にアクセスして、「Add a README」ボタンをクリックする。

### README.md を作成する

画面のPreviewタブを見ながらREADME.mdを作成していきます。

### README.md ファイルをコミットする

最後にREADME.md ファイルをコミットします。
実際にはその他のファイルと同様にREADME.mdもGitのリポジトリ内での管理となるので、画面の下に「Commit new file」の欄にコメントを記載して「Commit New File」をクリックして下さい。

遷移後の画面の最下部にREADME.mdが表示されていれば終了です。

<br> 
<br> 
<br> 
## ４．ブランチを作成してみよう
gitにはブランチという超便利な機能があります。
簡単にいうと、安全に複数の開発の枝分かれ(=branch)を管理できる機能です。

参考  
ブランチとは  
http://www.backlog.jp/git-guide/stepup/stepup1_1.html  

今からブランチを実際に作成してみましょう。

### まずリモートリポジトリからpullする
ブランチ開発を行う前に、まずリモートリポジトリから最新の状態を自分のPCの中に作成します
<pre>
$ git pull origin master
</pre>
pull は一度リモートととローカルリポジトリを同期するためのコマンドです。
origin は元リポジトリの別名です
master は今いるブランチです。ちょっと若いづらいのですが、masterブランチは一番初めに作成されるブランチで、ここからソースが枝分かれしていくことになります。

### 作業用のブランチを作成する
まず、以下のコマンドをで、自分の手元にあるブランチを確認します。
<pre>
$ git branch
* master
</pre>
* は今選択されているブランチという意味なので、今はmasterブランチ一つが存在していて、masterブランチの内容が手元にソースとしてあるという状態を示しています。

ここで今いるディレクトリの中身を確認しておきます。
<pre>
$ ls
README.md  hello.txt
</pre>
なので、masterブランチの中にはREADME.md と hello.txt の2ファイルが入っていることになります。

さて、いよいよブランチを作成していきます。
今回は「work」という名前でブランチを作成します。
<pre>
$ git branch work
</pre>
ブランチが作成されているかを確認するためにもう一度 git branch コマンドを実行します。
<pre>
$ git branch
* master
  work
</pre> 
新規にwork ブランチ が作成されたことが確認できます。

### 今のディレクトリの内容を作業用ブランチに切り替える
次に、今いるブランチがmasterなので、作業用ブランチに移動します。ブランチの切り替えにはgit checkout コマンドを使います。
<pre>
$ git checkout work
Switched to branch 'work'
</pre>

workへの切り替えはgit branchコマンドの「*」印の位置で確認できます。
<pre>
$ git branch
  master
* work
</pre> 

### 作業用ブランチに変更を加える。
試しにwork ブランチに以下のファイルを作成してcommitまでしてみましょう。
<pre>
$ touch hoge.txt
$ git add hoge.txt
$ git commit -m "work ブランチ テスト" 
[work 266374c] work ブランチ テスト
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 hoge.txt
</pre> 

ここで、今の状態を一度整理します。
① masterの最新の状態からworkブランチを作成した。
② workブランチにhoge.txtをコミットした。
なのでhoge.txtは今いるworkブランチには存在するがmasterブランチには存在しないはずです。
それを確認してみましょう。

まずworkブランチでディレクトリ内のファイルを表示します
<pre>
$ ls
README.md  hello.txt  hoge.txt
</pre>

git checkout コマンド で、もう一度masterブランチに戻ってみます
<pre>
$ git checkout master
Switched to branch 'master'
</pre>
以下で確認 
<pre>
$ git branch
* master
  work
</pre> 

もう一度ディレクトリ内のファイルを表示します
<pre>
$ ls
README.md  hello.txt
</pre>

hoge.txtが存在していないことが確認できます。

### 作業用ブランチに変更をmasterブランチに加える。
最後に、workブランチの変更内容をmasterブランチに加えてpushを行います。
複数のbranchの内容を統合するにはgit mergeコマンドを使います。

まず、統合したい先のbranch に移動します。
今回はworkをmasterに統合したいので、masterに移動します。
<pre>
$ git checkout master
Switched to branch 'master'
</pre>
以下で確認 
<pre>
$ git branch
* master
  work
</pre> 

次に、workブランチを以下のコマンドで統合します。
<pre>
$ git merge work
Updating 949d72d..266374c
Fast-forward
 hoge.txt | 0
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 hoge.txt
</pre> 
このコマンドの実行によりwork ブランチが master ブランチに統合されたため、hoge.txtが新規に作成されています
<pre>
$ ls
README.md  hello.txt  hoge.txt
</pre>

### 変更後のmasterブランチをリモートリポジトリにpushする。
あとは、リモートリポジトリにpushして終了です。
<pre>
$ git push -u origin master
</pre>

### ローカルの作業用ブランチを削除する
最後に一時的にローカルリポジトリ内に作成したwork ブランチを削除して一連の作業が終了となります
<pre>
$ git branch -d work
Deleted branch work (was 266374c).
</pre>
以下で確認
<pre>
$ git branch
* master
</pre>

このブランチの機能を使って開発を効率化できます。
例えばmasterブランチは今リリースしているアプリのバージョンを管理して、
別のブランチAで機能Aを開発する。ブランチBで機能をBを開発するなど、ブランチを切り替えて開発を行うことが出来ます。
これはsubversion等にも同じ機能がありますが、切替にかなりの時間がかかり、Gitのブランチ機能は画期的なものです。
一般的には[http://www.atmarkit.co.jp/ait/articles/1311/18/news017.html](http://www.atmarkit.co.jp/ait/articles/1311/18/news017.html)のようなブランチモデルが業務においては利用されます。


<br> 
<br> 
<br> 
## ５．ソーシャルコーディングをしてみよう(時間が余れば)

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