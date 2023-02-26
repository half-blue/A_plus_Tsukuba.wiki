# 1. Dockerが使える環境を構築します
あまりちゃんと確かめてませんが，
 - Windowsの場合はやや難しく，[この記事](https://zenn.dev/ttani/articles/wsl2-docker-setup)が参考になると思います．
   - WSL2でDockerを使うのは不安定なので，MacがあるならMacの方が良いかもしれません．
 - Macの場合は簡単で，[公式サイト](https://docs.docker.com/desktop/install/mac-install/)から"Docker Desktop for Mac"をダウンロードしてインストールするだけです．
   - IntelとApple Siliconを間違えないよう注意．

以下のコマンドが通れば成功です．
```
> docker -v
Docker version 20.10.22, build 3a2c30b
> docker-compose -v
Docker Compose version v2.15.1
> docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES

>
```
`docker ps`のみ失敗する場合，Docker Desktopを(再)起動してみてください．
自動起動が無効になっている場合は起動し忘れの可能性があります．

ちなみに，Windowsでは`docker`コマンドを`cmd`や`powershell`からも実行できます．

# 2. VSCodeに拡張機能を追加する（Optional）
VSCodeに以下を追加しておくと便利です．
 - [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker)
 - [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

# 3. VSCodeでA+つくばのディレクトリを開く
0. Git Graphから`local-docker`ブランチをチェックアウトします (まだマージされていないので)
1. `docker-compose.yml`と`Dockerfile`がルートに配置されていることを確認します．
2. ターミナルを開きます

# 4. コンテナの作成・実行
```
> docker-compose up -d
```
`docker-compose`コマンドは，複数のコンテナから構成されるサービスを簡単に管理できるコマンドで，
`docker-compose.yml`に記述された`my_sql`コンテナと`web`コンテナを管理します．

`up`はコンテナの作成と実行を同時に行うコマンドです．`-d`はコンテナ実行ログを出力せず，
シェルをそのまま使えるようにするものです（外してみると意味が分かると思います）．

初回実行時はそこそこ時間がかかります．これについては後述します．

実際に起動されていることを，`docker ps`で確認してみます．
```
> docker ps
CONTAINER ID   IMAGE                COMMAND                  CREATED          STATUS                    PORTS                    NAMES
8fcafeb5711c   a_plus_tsukuba-web   "python /a_plus_tsuk…"   57 seconds ago   Up 25 seconds             0.0.0.0:8000->8000/tcp   a_plus_tsukuba-web-1
a4e978cd3bc3   mariadb:10.0.33      "docker-entrypoint.s…"   57 seconds ago   Up 56 seconds (healthy)   0.0.0.0:3307->3306/tcp   a_plus_tsukuba-my_sql-1
```
ここで，`web`コンテナの`PORTS`が`0.0.0.0:8000->8000/tcp`となっています．
`0:0:0:0`とはコンテナから見た仮想的なホストマシンのIPアドレスを表しており，これは，
「ホストマシンの8000番Portとコンテナの8000/tcpを接続するという意味になります．

`docker-compose.yml`ではwebコンテナの`COMMAND`に`python /a_plus_tsukuba/manage.py runserver 0.0.0.0:8000`を指定しています．
コンテナは起動時にこのコマンドを実行します．コマンドが終了するとコンテナは自動で終了します．`runserver`は通常，
永遠に動き続けるコマンドですが，エラー発生時などには終了します．覚えておくとよいでしょう．

[`http://localhost:8000/`](http://localhost:8000/)にアクセスし，以下のエラーが表示されたら成功です．
```
ProgrammingError at /search/
(1146, "Table 'vhoi5_aplus_tsukuba.board_post' doesn't exist")
```
また，djangoのログは以下のように確認します．
```
> docker logs a_plus_tsukuba-web-1
```
`a_plus_tsukuba-web-1`というのは`docker ps`における`NAMES`の値です．

また，Docker Desktopでもログやコンテナの起動状態をGUIで分かりやすく確認・操作できます．

# 5. データベースにテーブルを作成し，レコードを挿入する
Dcokerコンテナ上で生成されたファイルは一時ファイルと呼ばれ，コンテナが削除・再生成されると失われます．
ただし，Volumeという機能を使うことで，データを永続化できます．`my_sql`コンテナはVolumeを利用し，データを永続化しています．
そのため，この操作は1度のみで済みます．

はじめに，`web`コンテナの中に入りましょう．いくつか方法があります．

 - `docker exec -it a_plus_tsukuba-web-1 bash` コマンド　(`exit`で抜ける)
 - VSCodeの左下「リモートウィンドウを開く」から「Attach to Running Container...」を利用し，VSCodeで入る (Dev Containers拡張機能)
 - Docker DesktopからCLIを開く（あんまおすすめしません）

まずは，コンテナ内がどうなっているか見てみましょう．
```
> pwd
/a_plus_tsukuba
> ls /
a_plus_tsukuba  bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  poetry.lock  proc  pyproject.toml  root  run  sbin  srv  sys  tmp  usr  var
```
主要なファイルは`a_plus_tsukuba`にコピーされています．
```
> ls -A
.env  A_plus_Tsukuba  board  init  manage.py  pytest.ini
```
まずはテーブルを作成しましょう．
```
> python manage.py makemigrations board
> python manage.py migrate
```
この際，djangoは`.env`に書かれたDBへとアクセスしています，
```
> cat .env
SECRET_KEY=django-insecure-DOCKER-LOCAL-KEY
DEBUG=True
ALLOWED_HOSTS=*
DATABASE_URL=mysql://root:rootpass@my_sql:3306/vhoi5_aplus_tsukuba
```
このファイルの中身は，gitにおける`.env_local`ファイルとなっています．このコピーの仕組みについては後述します．

ここで注目すべきは，`@my_sql:3306`の部分です．他のコンテナやホストPCからコンテナにアクセスする場合のホスト名は，
コンテナ名を用いることができます．知っていると便利なので覚えておいてください．

では，次にレコードを挿入しましょう．
```
>cat init/kdb2db_mysql.py | head -n20
```
ハードコーディングされているDBの接続情報が正しいか確認します．問題なければ，
```
python init/kdb2db_mysql.py
```
が成功するはずです．

改めて，[`http://localhost:8000/`](http://localhost:8000/)にアクセスし，サイトが表示されれば成功です．
なお，システムメッセージ生成の際の時刻計算に時差バグがあり，数日間は新しい投稿をしても新しい投稿にならない問題があります．

# 6. 修正の反映
次に，アプリに変更を加えた場合の手順を確認します．

試しに，`Search.html`に何か変更を加えてみましょう．
![image](https://user-images.githubusercontent.com/40143183/221391006-d8190075-a95f-43d8-8873-6cc5ec0cbd7a.png)
ロゴの下のメッセージを変更してみます．

ローカル実行時と違い，変更は即時反映されません．変更を反映するためにはコンテナイメージの再生成が必要になります．
明示的にイメージを作成する`build`を利用します．
```
>docker-compose build
```
最初にコンテナを作成した時よりもだいぶ早いはずです．よく見るとログに`CACHED [ 7/13] RUN poetry install --no-root`などと書かれている
ことがわかると思います．これについては後述します．

`build`はコンテナの「母型」であるImageを生成するコマンドで，
`up`はImageからContainerを作成し，実行します．ただし，Imageが存在しない場合，`up`は自動で`build`もしてくれます．
今回のように，すでにImageが存在する場合は，明示的に`build`する必要があります．
```
>docker-compose up -d
```
[`http://localhost:8000/`](http://localhost:8000/)にアクセスし，
![image](https://user-images.githubusercontent.com/40143183/221391256-584707a8-415f-41f1-bbbd-d0717c072c0f.png)
となっていれば成功です．

間違えてコミットしないように変更を取り消しておいてね．

# 7. テストの実行
```
>docker exec a_plus_tsukuba-web-1 pytest
```
`exec`はコンテナに対してコマンドを発行します．


