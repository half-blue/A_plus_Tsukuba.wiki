サーバーにOSSのWAFであるModSecurityを導入しています。

https://qiita.com/ekzemplaro/items/dffc891ec13862df4a67

検知ルールには上記のOWASP CRSを入れています。

現状は検知のみ(DetectOnly)で設定されています。
防御ありにすると、予期しない動作をする可能性があるためです。

WAFは誤検知を防ぐためのチューニングがめんどくさいです
さほど重要なシステムではないので検知ログのみでもいいかもね

ログは
```
/var/log/apache2/modsec_audit.log
```
でみれます。