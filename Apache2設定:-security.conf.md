セキュリティ対策として、以下の設定を変更しています。

25行目
```
-ServerTokens OS
+ServerTokens Prod
```
Apacheのバージョン情報やOSの種類を開示しないようにします。

35行目
```
ServerSignature Off
#ServerSignature On
```
コメントアウトを反転させます。エラーページからバナー情報が消え、サーバー情報が漏洩しなくなります。