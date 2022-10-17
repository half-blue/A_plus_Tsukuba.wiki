必要なのは以下の記述のみです。
```
WSGIScriptAlias / /home/django/A_plus_Tsukuba/A_plus_Tsukuba/wsgi.py
WSGIPythonPath /home/django/A_plus_Tsukuba

Alias /static /home/django/A_plus_Tsukuba/static
<Directory /home/django/A_plus_Tsukuba/>
        Require all granted
</Directory>
```
この場合の静的ファイルの読み出しに必要な設定は、
```python
STATIC_ROOT = os.path.join(BASE_DIR, 'static/')
STATIC_URL = '/static/'
```
のみです。`python manage.py collectstatic`してください。

## 広告画像の置き場をgit管理外にする。
```
Alias /ads /home/django/ads
<Directory /home/django/ads/>
        Require all granted
</Directory>
```
Look issue #56

## 管理画面を学外からアクセスできなくする
```
<Location /admin>
        Require all denied
        Require ip 130.158.0.0/16
        Require ip 133.51.0.0/16
</Location>
```
とすると、`/admin`に学内からしかアクセスできなくなります。学内か、全学計算機リモートアクセス、条件が整ったVPNのみで利用できるようになります。

## 補足
デフォルト(?)の記述はコメントアウトする必要があります。
```
#Alias /static/ /usr/local/lib/python3.8/dist-packages/django/contrib//admin/static/

# WSGIScriptAlias / /home/django/sample/sample/wsgi.py
# WSGIPythonPath /home/django/sample

#<Directory //usr/local/lib/python3.8/dist-packages/django/contrib//admin/static>
#  Require all granted
#</Directory>

#<Directory /home/django/sample/sample>
#  <Files wsgi.py>
#    Require all granted
#  </Files>
#</Directory>

#Alias /static/ /home/django/sample/static/
#<Directory /home/django/sample/static/>
#    Require all granted
#</Directory>

```