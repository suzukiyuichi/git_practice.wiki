## １．　必要なソフトウェアのインストール
### Git をパソコンにインストールする。

【Windowsの場合】
Git Bashを下記からインストール。
https://msysgit.github.io/

【Macの場合】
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


### VirtualBoxをパソコンにインストールする。
下記から自分が使っているPCのOSのインストーラをDLし、実行する。<br/>
https://www.virtualbox.org/wiki/Downloads

### Vagrantをパソコンにインストールする。
下記から自分が使っているPCのOSのインストーラをDLし、実行する。<br/>
※インストールは必ず再起動してください。<br/>
http://www.vagrantup.com/downloads.html

<br/><br/>
## ２．　ローカル環境内にDockerのベースになるCoreOSのインストール
### 作業用のディレクトリを作成する。
例）Windowsの場合(Git Bash上で捜査してください)
<pre>
C:\Users\xxxxxx>cd C:\

C:\>mkdir vagrant
</pre>
例）Macの場合
<pre>
$ cd /

$mkdir vagrant
</pre>
### CoreOSのセットアップを行う
<pre>
$ git clone https://github.com/coreos/coreos-vagrant/
$ cd coreos-vagrant
$ vagrant up
</pre>

### CoreOSへの接続で必要となる秘密鍵を作成する。
【Windows】の場合。<br/>
puttygen.exeを実行し、 既存の秘密鍵の読み込み で %HOMEPATH%\.vagrant.d\insecure_private_key を読み込み、 秘密鍵の保存 で .ppk 形式で保存。

### ターミナルからSSHで接続する。
【Windows】の場合。<br/>
Tera Term VTでの設定例<br/>
* ホスト　=>　core@127.0.0.1
* TCPポート　=>　2222
* SSHバージョン　=>　SSH2
* ユーザ名　=>　core
* パスフレーズ　(無し)
* RSA/DSA鍵を使う　=>　作成した秘密鍵
<br/>

【Mac】の場合。<br/>
<pre>
vagrant ssh
</pre>

### Docker がインストールされているか確認する。
<pre>
core@core-01 ~ $ docker -v
Docker version 1.7.1, build 786b29d-dirty
</pre>
バージョン情報が表示されていれば問題無し。
<br/>
<br/>
## ３.　IDCFクラウド上にDocker環境を構築する。
* IDCFクラウドにアカウント登録 (https://console.idcfcloud.com/signup/)
* IDCFクラウドにログイン(https://account.idcfcloud.com/auth/login)
* CoreOSをテンプレートにマシンを作成。
* SSHキーの作成
* ネットワークの設定(グローバルでSSHとHTTPポートを空ける)<br/>
　SSH(22):Any　⇒　仮想マシン:SSH(22)<br/>
　HTTP(80):Any ⇒　ロードバランサ:HTTP(80)　⇒　仮想マシン:HTTP(80)<br/>　　
<br/>
<br/>

## ４.　Docker上にRailsの環境を作ってみる。

まず用語の説明から。
* image　=>　コンテナの元となるミドルウェアのかたまり。テンプレート的なもの。
* container　=>　image をベースにを生成されたミドルウェア一式。
* Dockerfile　=>　imageの設計図的なもの。
<br/>

### まずは、仮想マシンの中にあるDockerのimageの一覧を確認する
<pre>
$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
$
</pre>
一番初めは何も持ってきていないので当然手元にはないです。
<br/>
### Docker Hub Registry から Railsのimageをローカルに持ってくる。
Docker Hub RegistryというDockerレジストリから、imageを取得する。
<pre>
$ docker pull rails:latest
</pre>
「rails」の部分はRegistry名<br/>
「latest」の部分はTag名です。<br/>
Githubで公開されているリポジトリ名とタグ名の関係と同じです。<br/>
<br/>
もう一度docker imagesコマンドを実行するとrails のイメージが実行されているのが分かります。
<pre>
core@core-01 ~ $ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
rails               latest              722c7f393bc4        3 weeks ago         810.8 MB
</pre>
<br/>
<br/>
### imageからコンテナを作成して実行する
Dockerimageからcontainerを作成、実行してみましょう。docker runコマンドで、containerの新規作成と実行の両方を行う。
<pre>
core@core-01 ~ $ docker run -it --name rails1 rails /bin/bash
root@0ea5caec91c6:/#
</pre>
これはimage名「rails」を使って「rails1」というcontainerを作って実行してくださいという意味です。


### まず、vimエディタをインストールする。
<pre>
root@fa946fa7d15e:/# apt-get update
root@fa946fa7d15e:/# apt-get install vim
</pre>
<br/>

### コンテナのライフサイクルを理解する。
ここで、別のターミナルを立ち上げて、以下のコマンドを実行してみます。
<pre>
core@core-01 ~ $ docker ps -a
CONTAINER ID      IMAGE       COMMAND        CREATED         STATUS          PORTS           NAMES
0ea5caec91c6      rails       "/bin/bash"    2 minutes ago   Up 2 minutes                    rails1
</pre>
image名「rails」を使って作成されたcontainer「rails1」が実行されていることが分かります。<br/>
以下に基本的なコンテナの操作方法を記載します。<br/>

docker run コマンドを発行した後に、docker ps -a コマンドを実行しながら動作を確認するとより理解を深められます。
#### ① 作成したcontainer を新規作成&実行する。
CoreOS上から下記コマンドを実行
<pre>
core@core-01 ~ $ docker run -it --name [container名] [image名] /bin/bash
</pre>
<br/>
#### ② containerを停止する。
接続したコンテナ上で下記コマンドを実行
<pre>
core@core-01 ~ $ exit
</pre>
<br/>
もしくはCoreOS上から下記コマンドを実行
<pre>
core@core-01 ~ $ docker stop [container名]
</pre>
<br/>
#### ③ 作成済みcontainerを実行する。
CoreOS上から下記コマンドを実行
<pre>
core@core-01 ~ $ docker start [container名]
</pre>
<br/>
#### ④ 作成済みcontainerに接続する。
CoreOS上から下記コマンドを実行
<pre>
core@core-01 ~ $ docker attach [container名]
</pre>
<br/>
#### ⑤ containerを削除する。
CoreOS上から下記コマンドを実行
<pre>
core@core-01 ~ $ docker rm [container名]
</pre>
<br/>
<br/>
### コンテナ からイメージを作成する
containerから新しいimageを作成するために、docker commitを実行します。
<pre>
$ docker commit [container名] [ユーザー名(任意)/][イメージ名]
</pre>
<br/>
実際にimageを作成してみます。
<pre>
$ docker commit rails1 suzukiyuichi/rails
</pre>
<br/>
以下のコマンドで確認します。
<br/>
実際にimageを作成してみます。
<pre>
core@core-01 ~ $ docker images
REPOSITORY           TAG                 IMAGE ID            CREATED              VIRTUAL SIZE
suzukiyuichi/rails   latest              1622527162fe        43 seconds ago       810.8 MB
rails                latest              722c7f393bc4        3 weeks ago          810.8 MB
</pre>
<br/>

### Railsの初期構築を行う
以下の手順でRailsの初期環境を構築します。

#### ① 練習用のディレクトリの作成
<pre>
root@fa946fa7d15e:/# mkdir sample
root@fa946fa7d15e:/# cd sample/
root@fa946fa7d15e:/sample#
</pre>

#### ② アプリケーションの作成
<pre>
root@fa946fa7d15e:/sample# rails new myapp
</pre>

#### ③ アプリケーションの作成
<pre>
root@fa946fa7d15e:/sample# rails new myapp
root@fa946fa7d15e:/sample# cd myapp
root@fa946fa7d15e:/sample/myapp# bundle install
</pre>


### Railsを動かしてみる。
コンテナを起動する。
<pre>
core@core-01 ~ $ docker run -it -p 80:3000 -v /sample/myapp:/opt --name rails1 suzukiyuichi/rails /bin/bash
</pre>

### Railsアプリを起動する。
<pre>
root@368e7144f980:/sample/myapp# rails s -b 0.0.0.0
=> Booting WEBrick
=> Rails 4.2.3 application starting in development on http://0.0.0.0:3000
=> Run `rails server -h` for more startup options
=> Ctrl-C to shutdown server
[2015-08-07 13:22:46] INFO  WEBrick 1.3.1
[2015-08-07 13:22:46] INFO  ruby 2.2.2 (2015-04-13) [x86_64-linux]
[2015-08-07 13:22:46] INFO  WEBrick::HTTPServer#start: pid=10 port=3000
</pre>

### 動作の確認。
ブラウザから http://172.17.8.101/ にアクセスして、表示を確認する。

<br/>
<br/>
## ５．　Docker Hubにコンテナを公開
### Docker Hubのアカウントを登録する
Docker Webサイト「Sign Up」もしくは「Sign Up with Github」をクリックし登録画面を表示します。<br/>
https://hub.docker.com/account/signup/
<br/>
「Sign Up with Github」ではなくアカウント登録を行った人はメールがそうしんされているので、メールから認証を完了させてください。
### CoreOSからDocker Hubへのログインする
CoreOS上で以下のコマンドを実行して、Docker Hub
にログインする。
<pre>
core@core-01 ~ $ docker login
Username: suzukiyuichi
Password:
Email: suzukiyuichi99@gmail.com
WARNING: login credentials saved in /home/core/.docker/config.json
Login Succeeded
</pre>
<br/>
<br/>
### CoreOSからDocker Hubへのイメージをpushする。
CoreOS上で以下のコマンドを実行して、Docker Hub に push する。
<pre>
core@core-01 ~ $ docker push suzukiyuichi/rails
</pre>
<br/>
<br/>
## ６．　IDCFクラウドからimageを取得する。
### Docker Hubにログインする。
CoreOS上で以下のコマンドを実行して、Docker Hub
にログインする。
<pre>
core@idcf-coreos ~ $ docker login
Username: suzukiyuichi
Password:
Email: suzukiyuichi99@gmail.com
WARNING: login credentials saved in /home/core/.dockercfg
Login Succeeded
</pre>
<br/>
<br/>
### Docker Hubから作成したイメージを取得する。
<pre>
core@idcf-coreos ~ $ docker pull suzukiyuichi/rails
latest: Pulling from suzukiyuichi/rails
83e4dde6b9cf: Pull complete
b670fb0c7ecd: Pull complete
29460ac93442: Pull complete
d2a0ecffe6fa: Pull complete
dec3985d0363: Already exists
Digest: sha256:862afaf21c138263e192bab7cadd9a3c4c00191c489f96ce121ce0a01a1e1608
Status: Downloaded newer image for suzukiyuichi/rails:latest
</pre>
<br/>
<br/>
### Railsを動かしてみる。
コンテナを起動する。
<pre>
core@idcf-coreos ~ $ docker run -it -p 80:3000 -v /sample/myapp:/opt --name rails1 suzukiyuichi/rails /bin/bash
</pre>

### Railsアプリを起動する。
<pre>
root@368e7144f980:/sample/myapp# rails s -b 0.0.0.0
=> Booting WEBrick
=> Rails 4.2.3 application starting in development on http://0.0.0.0:3000
=> Run `rails server -h` for more startup options
=> Ctrl-C to shutdown server
[2015-08-07 13:22:46] INFO  WEBrick 1.3.1
[2015-08-07 13:22:46] INFO  ruby 2.2.2 (2015-04-13) [x86_64-linux]
[2015-08-07 13:22:46] INFO  WEBrick::HTTPServer#start: pid=10 port=3000
</pre>
<br/>


## 時間が余った人は
docker ほど高速に起動できなくていいけどサクッとサーバー立ち上げたいって人向けに、vagrant-cloudstack でIDCFのインスタンスをサクッと起動する方法があります。
<br/>
以下もやってみて下さい。
http://www.idcf.jp/blog/cloud/vagrant-cloudstack/