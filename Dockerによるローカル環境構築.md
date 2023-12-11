# 1. Dockerが使える環境を構築します
あまりちゃんと確かめてませんが，
 - Windowsの場合はやや難しく，[この記事](https://zenn.dev/ttani/articles/wsl2-docker-setup)が参考になると思います．
   - WSL2でDockerを使うのは不安定なので，MacがあるならMacの方が良いかもしれません．
   - Windowsの場合は，Docker Desktopを使わず，WSL2に直接docker-cliをインストールするのが良いです．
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
1. `docker-compose.yml`と`Dockerfile`がルートに配置されていることを確認します．
2. ターミナルを開きます

注：M1 Macユーザはここで，`docker-compose.override.yml.forM1MacUsers`ファイルをコピーし，`docker-compose.override.yml`として保存してください．

# 4. コンテナの作成・実行
## 4.1 ネットワークの作成
`docker compose`を行う前に，一度だけ，ネットワーク作成のコマンドを実行する必要があります．
```
> docker network create aplus-network
```
## 4.2 コンテナの作成と実行
```
> docker compose up -d
```
`docker compose`コマンドは，複数のコンテナから構成されるサービスを簡単に管理できるコマンドで，
`docker-compose.yml`に記述された`my_sql`コンテナと`web`コンテナを管理します．

`up`はコンテナの作成と実行を同時に行うコマンドです．`-d`はコンテナ実行ログを出力せず，
シェルをそのまま使えるようにするものです（外してみると意味が分かると思います）．

初回実行時はそこそこ時間がかかります．これについては後述します．

実際に起動されていることを，`docker ps`で確認してみます．
```
> docker ps
CONTAINER ID   IMAGE                COMMAND                  CREATED          STATUS                    PORTS                    NAMES
341724ff0027   a_plus_tsukuba-web   "python manage.py ru…"   36 seconds ago   Up 5 seconds              0.0.0.0:8000->8000/tcp   a_plus_tsukuba-web
97d703c47ad6   mariadb:10.0.33      "docker-entrypoint.s…"   37 seconds ago   Up 36 seconds (healthy)   0.0.0.0:3307->3306/tcp   a_plus_tsukuba-db
```
ここで，`web`コンテナの`PORTS`が`0.0.0.0:8000->8000/tcp`となっています．
`0:0:0:0`とはコンテナから見た仮想的なホストマシンのIPアドレスを表しており，これは，
「ホストマシンの8000番Portとコンテナの8000/tcpを接続するという意味になります．

`docker-compose.yml`ではwebコンテナの`COMMAND`に`python manage.py runserver 0.0.0.0:8000`を指定しています．
コンテナは起動時にこのコマンドを実行します．コマンドが終了するとコンテナは自動で終了します．`runserver`は通常，
永遠に動き続けるコマンドですが，エラー発生時などには終了します．覚えておくとよいでしょう．

[`http://localhost:8000/`](http://localhost:8000/)にアクセスし，以下のエラーが表示されたら成功です．
```
ProgrammingError at /search/
(1146, "Table 'vhoi5_aplus_tsukuba.board_post' doesn't exist")
```
また，djangoのログは以下のように確認します．
```
> docker logs a_plus_tsukuba-web
```
`a_plus_tsukuba-web`というのは`docker ps`における`NAMES`の値です．この値は`docker-compose.yml`で固定されています．

また，Docker Desktopでもログやコンテナの起動状態をGUIで分かりやすく確認・操作できます．

# 5. データベースにテーブルを作成し，レコードを挿入する
Dcokerコンテナ上で生成されたファイルは一時ファイルと呼ばれ，コンテナが削除・再生成されると失われます．
ただし，Volumeという機能を使うことで，データを永続化できます．`my_sql`コンテナはVolumeを利用し，データを永続化しています．
そのため，この操作は1度のみで済みます．

※すでにボリュームが存在する際にデータを初期化した場合は，①まずA+つくばのコンテナを削除し，②Docker Desktopの「Volumes
」から，`a_plus_tsukuba_data-volume`を削除してください．

## コンテナの中に入る
はじめに，`web`コンテナの中に入りましょう．いくつか方法があります．

 - `docker exec -it a_plus_tsukuba-web bash` コマンド　(`exit`で抜ける)
 - VSCodeの左下「リモートウィンドウを開く」から「Attach to Running Container...」を利用し，VSCodeで入る (Dev Containers拡張機能)
 - Docker DesktopからCLIを開く（あんまおすすめしません）

まずは，コンテナ内がどうなっているか見てみましょう．
```
> pwd
/a_plus_tsukuba
> ls /
a_plus_tsukuba  bin  boot  dev  etc  home  lib  lib64  media  mnt  opt  poetry.lock  proc  pyproject.toml  root  run  sbin  srv  sys  tmp  usr  var
```
主要なファイルは`a_plus_tsukuba`にコピーされています．これらは，基本的にローカルのファイルと同期しています．コンテナ内でファイルを削除すると，ローカルからも削除されます．
```
> ls -A
.env  A_plus_Tsukuba  board  init  manage.py  pytest.ini
```

`exit`で抜けることができます．

## DBへのデータの挿入
空っぽのデータベースにデータを挿入します．[本番環境のダンプデータ](https://github.com/half-blue/aplus-maintenance-2023/blob/main/dump_utf8mb4_20230408_2023syllabus.sql)をダウンロードしておきます．

**ローカル環境から**コンテナのMariaDBに接続します．ローカル環境で，`mysql`コマンドが通らない場合は，MySQLかMariaDBをローカル環境にインストールしてください。
```
> mysql -u root -h 127.0.0.1 --port 3307 -p --default-character-set=utf8mb4
Enter password: rootpass
```
次に，データベースを選択します．データベースはDjangoが勝手に作ってくれるみたいです．
```
MariaDB [(none)]> show databases;
+---------------------+
| Database            |
+---------------------+
| information_schema  |
| mysql               |
| performance_schema  |
| vhoi5_aplus_tsukuba |
+---------------------+
4 rows in set (0.00 sec)

MariaDB [(none)]> use vhoi5_aplus_tsukuba;
Database changed
```
ここでデータベースの文字コードを変更します．おまじないだと思ってください．
```
MariaDB [vhoi5_aplus_tsukuba]> ALTER DATABASE vhoi5_aplus_tsukuba CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
Query OK, 1 row affected (0.00 sec)
```

テーブルを作成し，データを挿入するためにダンプデータを利用します．
ダンプデータの相対パスを指定してください．
```
MariaDB [vhoi5_aplus_tsukuba]> source dump_utf8mb4_20230408_2023syllabus.sql;
```
Errorが出なければ大丈夫です．`exit`で抜けます．

改めて，[`http://localhost:8000/`](http://localhost:8000/)にアクセスし，サイトが表示されれば成功です．
また，念のため「🍣」などの絵文字が投稿できるか確認してください．

## webコンテナ内からのDBへのアクセス．
コンテナ内からデータベースに接続することもできます．
### `dbshell`を用いた方法
```
> python manage.py dbshell
```

ここで，正常に設定できている場合，文字コードの設定は以下のようになります．
```
MariaDB [vhoi5_aplus_tsukuba]> SHOW VARIABLES like 'char%';
+--------------------------+----------------------------+
| Variable_name            | Value                      |
+--------------------------+----------------------------+
| character_set_client     | utf8mb4                    |
| character_set_connection | utf8mb4                    |
| character_set_database   | utf8mb4                    |
| character_set_filesystem | binary                     |
| character_set_results    | utf8mb4                    |
| character_set_server     | utf8                       |
| character_set_system     | utf8                       |
| character_sets_dir       | /usr/share/mysql/charsets/ |
+--------------------------+----------------------------+
8 rows in set (0.001 sec)
```

`dbshell`を利用する際，djangoは`.env`に書かれたDBへとアクセスしています，
```
> cat .env
SECRET_KEY=django-insecure-DOCKER-LOCAL-KEY
DEBUG=True
ALLOWED_HOSTS=*
DATABASE_URL=mysql://root:rootpass@my_sql:3306/vhoi5_aplus_tsukuba?charset=utf8mb4&sql_mode=STRICT_TRANS_TABLES,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION
```
このファイルの中身は，gitにおける`.env_local`ファイルとなっています．このコピーの仕組みについては後述します．

ここで注目すべきは，`@my_sql:3306`の部分です．他のコンテナからコンテナにアクセスする場合のホスト名は，
コンテナ名を用いることができます．知っていると便利なので覚えておいてください．

### `mysql`を使う方法
```
> mysql -u root -p -h my_sql --default-character-set=utf8mb4
```
早速`my_sql`が使えます．

# 6. 修正の反映
次に，アプリに変更を加えた場合の手順を確認します．

試しに，`Search.html`に何か変更を加えてみましょう．

![image](https://user-images.githubusercontent.com/40143183/221391006-d8190075-a95f-43d8-8873-6cc5ec0cbd7a.png)

ロゴの下のメッセージを変更してみます．

ローカル環境と同じように，変更は即時反映されます．

![image](https://user-images.githubusercontent.com/40143183/221391256-584707a8-415f-41f1-bbbd-d0717c072c0f.png)

これはVolumeという機能によって，**ローカル環境の`./board/`と`./A_plus_Tsukuba`が同期しているためです．**
そのため，コンテナ内でデータを削除すると，ローカルのデータも失われます．ご注意ください．

**一方で，`./board/`と`./A_plus_Tsukuba`以外では，変更は即時反映されません（ローカルと同期しません．）．**
変更を反映するためにはコンテナイメージの再生成が必要になります．

再生成には，明示的にイメージを作成する`build`を利用します．
```
> docker compose build
```
最初にコンテナを作成した時よりもだいぶ早くなります．よく見るとログに`CACHED [ 7/13] RUN poetry install --no-root`などと書かれていることがわかると思います．これについては後述します．

`build`はコンテナの「母型」であるImageを生成するコマンドで，
`up`はImageからContainerを作成し，実行します．ただし，Imageが存在しない場合，`up`は自動で`build`もしてくれます．
今回のように，すでにImageが存在する場合は，明示的に`build`する必要があります．
```
> docker compose up -d
```

なお，`build`と`up`は，
```
> docker compose up -d --build
```
でまとめて実行することもできます．

※間違えてコミットしないように`Search.html`の変更を取り消しておいてね．

# 7. テストの実行
```
> docker exec a_plus_tsukuba-web pytest
```
`exec`はコンテナに対してコマンドを発行します．

# 8. DBのみ利用する
Djangoはローカルで稼働させ，DBのみDockerを利用することも可能です．

1. `docker compose up -d` でコンテナを起動
2. `docker stop a_plus_tsukuba-web`で`web`のみ停止させる
3. `.env_local`を`.env`としてコピー
4. `.env`のDBポート番号を**3307**に変更．
5. `.env`のホスト名`my_sql`を`127.0.0.1`に変更
6. つまり，`DATABASE_URL=mysql://root:rootpass@127.0.0.1:3307/vhoi5_aplus_tsukuba`ならOK
7. `poetry shell`
8. `python manage.py runserver`

```
> docker ps
CONTAINER ID   IMAGE             COMMAND                  CREATED             STATUS                       PORTS                    NAMES
9a97c5d82ea8   mariadb:10.0.33   "docker-entrypoint.s…"   About an hour ago   Up About an hour (healthy)   0.0.0.0:3307->3306/tcp   a_plus_tsukuba-my_sql
```
- 4について：MySQLがインストールされているPCで3306を利用するとポートが競合し，コンテナが起動できないことがあるため，`0.0.0.0:3307->3306/tcp`にしています．
- 5について：`0.0.0.0:3307->3306/tcp`とあるように，TCPしか使えないため，`localhost`と書いてしまうと通信できない問題があるそうです．`localhost`だとソケット通信になってしまうらしい．

`mysql -u root -h 127.0.0.1 -P 3307 -p`も利用できます．

# 9. VSCodeタスクの利用
VSCodeのTask機能を使うことで，今までのコマンド操作をコマンドパレットやショートカットキーで操作できるようにします．

## 5. コンテナイメージのビルド
**Ctrl/Cmd + Shift + B**

## 6. コンテナ内でのpytest実行
buildは行われません．

**Ctrl/Cmd + Shfit + P**⇒**Tasks: Run Test Task**

この方法でテストを実行すると，テストに失敗した場合，

![image](https://user-images.githubusercontent.com/40143183/222948709-de74ac28-e210-4529-931c-ed66da0a337f.png)

このようにエディタで教えてくれるように設定しています．

**Tasks: Run Test Task**に対して，**Ctrl/Cmd + Shift + T**などの[ショートカットを設定すれば](https://maku.blog/p/zn2er4g/#%E3%83%86%E3%82%B9%E3%83%88%E3%82%BF%E3%82%B9%E3%82%AF%E5%AE%9F%E8%A1%8C%E7%94%A8%E3%81%AE%E3%82%B7%E3%83%A7%E3%83%BC%E3%83%88%E3%82%AB%E3%83%83%E3%83%88%E3%82%AD%E3%83%BC%E3%82%92%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B)，この操作を簡単に実行できます．

## 8. DBのみ利用する
**Ctrl/Cmd + Shfit + P**⇒**Tasks: Run Task**⇒**Run the DB container only...**



# A1. `docker-compose.yml`解説
ここからは，使い方ではなく仕組みを理解するための説明になります．

このファイルは`my_sql`と`web`の各コンテナ（サービス），そしてVolumeの構成を記述しています．

`image`はDocker HubからTagを利用して，イメージをそのままコンテナに利用することを意味します．
`my_sql`はMariaDBのイメージをそのまま利用します．一方，`build`は`Dockerfile`からイメージを作成することを意味します．
`web`では`build: .`となっているので，ローカルの`Dockerfile`からイメージを作成します．

`command`は実行するコマンドで，これが終了するとコンテナも終了します．どちらのサービスもエラー発生時以外は起動しっぱなしのコマンドを指定しています．

`ports`は`ホストPCのPort:コンテナのPort`で，両者を接続させることを意味します．

`depens_on`はDBが起動してから`web`を起動するための設定で，DBのヘルスチェックがOKであれば，`web`を起動します．
健康かどうかの定義は`my_sql`の`healthcheck`に書かれています．

`volume`の設定は．
 - `my_sql`では．データを永続化するために利用しています．このデータを削除する場合は，Docker Desktopから，`a_plus_tsukuba_data-volume`を削除します．
 - `web`では，ローカルの`./board`と`./A_plus_Tsukuba`がコンテナと同期されます．

`network`の設定は他の`docker-compose.yml`で定義されるコンテナ群から`my_sql`にアクセスできるようにするための設定です．

# A2. `Dockerfile`解説
`Dockerfile`は`web`コンテナイメージの設計図です．

`Dockerfile`の特徴として，`build`の際に，「変更の必要がない操作はキャッシュを利用する」という仕様があります．
`build`を実行すると，初回実行時はかなり時間がかかりますが，2回目以降は短時間で終わります．
これは上から順に`Dockerfile`を実行し，変更の必要がない部分はキャッシュを利用しスキップしているからです．

一方で，変更が必要な個所が1つ見つかれば，それ以降はすべてキャッシュを利用せず実行されます．
そこで，変更が少ないもの．重いものを上の方に書く必要があります．これは重要ですので，覚えておいてください．

はじめにベースとなるDocker Hubのイメージを指定します．Python 3.8.10のDebian 10イメージを利用します．
その後，`python manage.py dbshell`のためのMySQLコネクタや，Poetryをインストールします．

`mkdir`でディレクトリを作成し，`WORKDIR`でカレントディレクトリを設定します．
`WORKDIR`は`COPY`や`RUN`のカレントディレクトリとなるだけでなく，`docker exec`のカレントにもなります．

その後，`COPY`コマンドでpoetry関連のファイルをローカルからイメージ（コンテナ）にコピーします．
そして，`poetry install`します．

その後，`.env_local`を`.env`としてコピーします．この際に名前を変更することで，DBに接続できるようになります．

後はプログラムなどをCOPYするだけです．`./board`と`./A_plus_Tsukuba`は`docker-compose.yml`でローカルと同期するため，`Dockerfile`では触れません．
