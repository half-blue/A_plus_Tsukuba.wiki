必要なのは以下の記述のみです。
```
WSGIScriptAlias / /home/django/A_plus_Tsukuba/A_plus_Tsukuba/wsgi.py
WSGIPythonPath /home/django/A_plus_Tsukuba

Alias /static /home/django/A_plus_Tsukuba/static
<Directory /home/django/A_plus_Tsukuba/>
        Require all granted
</Directory>
```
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