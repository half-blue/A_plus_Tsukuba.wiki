# 本番デプロイの手法
結構ハマったのでメモ。

```python:A_plus_Tsukuba\settings.py
# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = False
```
とした場合、ちゃんと設定をしないとデプロイできない。
いじるファイルは特に言及がなければ`A_plus_Tsukuba\settings.py`です。

# SECRET_KEYを環境変数にする
## Azureでの設定
![image](https://user-images.githubusercontent.com/40143183/187040729-3be3e40f-8785-4ec4-937d-9d24b8becf3a.png)

1. WebAppの画面 > 設定 > 構成 を開く。
2. アプリケーション設定に`SECRET_KEY`を追加する。
（よくわかっていないが、この時、`デプロイスロットの設定`をオンにしたほうがいい気がする。）
3. 上の方にある「保存」をちゃんと押す。忘れがちなので注意。

## コードでの設定
```python:A_plus_Tsukuba\settings.py
# SECURITY WARNING: keep the secret key used in production secret!
SECRET_KEY = os.environ.get("SECRET_KEY")
```

# 依存関係を追加する
`requirements.text`に以下を追加する。
```
django-cors-headers==3.13.0
whitenoise==5.3.0
```

# ALLOWED_HOSTSの設定
```python:A_plus_Tsukuba\settings.py
ALLOWED_HOSTS = [
    '.azurewebsites.net'
]
```
カスタムドメインの場合はカスタムドメインを指定するんだと思う（未検証）
## 追記
未検証だが、MSのヘルプによれば、

>運用環境の Django では、settings.py の ALLOWED_HOSTS 配列にアプリの URL が含まれている必要があります。 この URL は、os.environ['WEBSITE_HOSTNAME'] というコードを使用して実行時に取得できます。 App Service によって、WEBSITE_HOSTNAME 環境変数がアプリの URL に自動的に設定されます。

ということらしい。

# Application definition -> MIDDLEWARE
以下に書き換える。`whitenoise`を利用することで本番環境で静的ファイルを扱えるようになるらしい。
```python:A_plus_Tsukuba\settings.py
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'whitenoise.middleware.WhiteNoiseMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'corsheaders.middleware.CorsMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]
```
リストだが、要素の順番に意味があるので注意する。
# STATICFILES_STORAGE
`MIDDLEWARE`の下に追加する。
```python:A_plus_Tsukuba\settings.py
STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'
```

# DATABASES
本番環境用に変える　（現時点では必要なし

# 絶対指定のパスを変更する
OGP系は絶対指定しないとうまく動かないため、デプロイ先を変更する場合は再指定する必要がある。
`html_head.html`を編集。
```html:board\templates\html_head.html
  <!-- OGP 絶対パスしていなので要変更-->
  <meta property="og:site_name" content="A+つくば" />
  <meta property="og:description" content="A+つくばは課題に苦しむ筑波大生のための匿名掲示板サービスです。" />
  <meta content="summary" name="twitter:card">
  <meta content="https://a-plus-tsukuba-u22procon.azurewebsites.net/static/board/twitter_ogp.png" property="og:image">
  <meta content="https://a-plus-tsukuba-u22procon.azurewebsites.net/  " property="og:url">
```

# Vue.jsを本番用にする
現時点では保留 (issue #17)。
`load_javascript.html`を編集。
```html:board\templates\load_javascript.html
- <!-- Vue.js DEV VERSION-->
- <script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.js"></script>
+ <!-- Vue.js MIN VERSION-->
+ <script src="https://cdn.jsdelivr.net/npm/vue@2/dist/vue.min.js"></script>
```
とする。

# デプロイする
今のところこんな感じ。SQLiteを利用する場合は今まで通りデプロイ後に`init.sh`を実行すること。

# 参考資料
- https://docs.microsoft.com/ja-jp/azure/app-service/configure-language-python
- https://github.com/microsoft/Oryx/wiki/Django-Tips
  - 役に立ったが`whitenoise`のバージョンが古い