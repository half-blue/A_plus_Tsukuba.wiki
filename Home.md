`Working software over comprehensive documentation`とはいえども、ドキュメントを侮るなかれ。

 - 忘れてしまいがちな珍しい操作などは手順書化しましょう
 - イレギュラーな対応があれば記録しておきましょう
 - APIなどの定義書もここに記述しましょう

誰でも編集できます。（既存項目の編集は慎重に。）

# Index
 - [A+つくば for Developers (外部の開発者向けページ)](https://github.com/half-blue/A_plus_Tsukuba/wiki/A-%E3%81%A4%E3%81%8F%E3%81%B0-for-Developers)
 - API定義
   - [`GET /api/get_subthreads`](https://github.com/half-blue/A_plus_Tsukuba/wiki/GET--api%EF%BC%8Fget_subthreads-%E8%A6%AA%E3%83%AC%E3%82%B9%E4%B8%80%E8%A6%A7%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8BAPI)
   - [`GET /api/get_replies`](https://github.com/half-blue/A_plus_Tsukuba/wiki/GET--api--get_repilies-%E6%8C%87%E5%AE%9A%E3%81%95%E3%82%8C%E3%81%9F%E8%A6%AA%E3%83%AC%E3%82%B9%E3%81%AE%E5%AD%90%E3%83%AC%E3%82%B9%E4%B8%80%E8%A6%A7%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B)
   - [`GET /api/search_subjects`](https://github.com/half-blue/A_plus_Tsukuba/wiki/GET-api%EF%BC%8Fsearch_subjects-%E7%A7%91%E7%9B%AE%E5%90%8D%E3%81%A7%E6%A4%9C%E7%B4%A2%E3%82%92%E8%A1%8C%E3%81%86)
   - [`POST /api/post_subthreads`](https://github.com/half-blue/A_plus_Tsukuba/wiki/POST-api%EF%BC%8Fpost_subthreads-%E3%82%B5%E3%83%96%E3%82%B9%E3%83%AC%E3%83%83%E3%83%89%E3%81%AE%E4%BD%9C%E6%88%90)
   - [`POST /api/post_replies`](https://github.com/half-blue/A_plus_Tsukuba/wiki/POST-api%EF%BC%8Fpost_replies%E3%80%80%E8%BF%94%E4%BF%A1%E3%81%AE%E8%BF%BD%E5%8A%A0)
   - [`GET /api/subject/{SUBCODE}/scores`](https://github.com/half-blue/A_plus_Tsukuba/wiki/Review-API-(%E5%A4%96%E9%83%A8%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC%E6%83%85%E5%A0%B1%E5%8F%96%E5%BE%97API)) 
 - ドキュメント
   - [A+つくばリファクタリングプロジェクト](https://github.com/half-blue/A_plus_Tsukuba/wiki/A-%E3%81%A4%E3%81%8F%E3%81%B0%E3%83%AA%E3%83%95%E3%82%A1%E3%82%AF%E3%82%BF%E3%83%AA%E3%83%B3%E3%82%B0%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88)
   - [利用規約（案）](https://github.com/half-blue/A_plus_Tsukuba/wiki/%E5%88%A9%E7%94%A8%E8%A6%8F%E7%B4%84%E3%81%AE%E8%8D%89%E6%A1%88)
   - [プライバシーポリシー（案）](https://github.com/half-blue/A_plus_Tsukuba/wiki/%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E3%83%9D%E3%83%AA%E3%82%B7%E3%83%BC%E8%8D%89%E6%A1%88)
   - [開発メンバー紹介](https://github.com/half-blue/A_plus_Tsukuba/wiki/%E9%96%8B%E7%99%BA%E3%83%A1%E3%83%B3%E3%83%90%E3%83%BC%E7%B4%B9%E4%BB%8B)
 - 開発メモ、開発ドキュメント
   - [Cookieの内容の例](https://github.com/half-blue/A_plus_Tsukuba/wiki/Cookie%E8%A8%AD%E5%AE%9A)
 - 開発環境
   - [poetryによるパッケージ管理と仮想環境の構築](https://github.com/half-blue/A_plus_Tsukuba/wiki/poetry%E3%81%AB%E3%82%88%E3%82%8B%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E7%AE%A1%E7%90%86%E3%81%A8%E4%BB%AE%E6%83%B3%E7%92%B0%E5%A2%83%E3%81%AE%E6%A7%8B%E7%AF%89)
   - [Dockerによるローカル環境構築の方法](https://github.com/half-blue/A_plus_Tsukuba/wiki/Docker%E3%81%AB%E3%82%88%E3%82%8B%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89)
 - デプロイ関係
   - [ドメイン関係メモ](https://github.com/half-blue/A_plus_Tsukuba/wiki/%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E9%96%A2%E4%BF%82%E3%83%A1%E3%83%A2)
   - [Apache2設定: django.conf](https://github.com/half-blue/A_plus_Tsukuba/wiki/Apache2%E8%A8%AD%E5%AE%9A:-django.conf)
   - [Apache2設定: security.conf](https://github.com/half-blue/A_plus_Tsukuba/wiki/Apache2%E8%A8%AD%E5%AE%9A:-security.conf)
   - [WAF: ModSecurityについて](https://github.com/half-blue/A_plus_Tsukuba/wiki/WAF:-ModSecurity%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
 - スポンサー関係
   - [スポンサーについて](https://github.com/half-blue/A_plus_Tsukuba/wiki/%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B5%E3%83%BC%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
   - [広告画像をgit管理外にして配信する方法](https://github.com/half-blue/A_plus_Tsukuba/wiki/%E5%BA%83%E5%91%8A%E7%94%BB%E5%83%8F%E3%82%92git%E7%AE%A1%E7%90%86%E5%A4%96%E3%81%AB%E3%81%97%E3%81%A6%E9%85%8D%E4%BF%A1%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)
 - レガシ
   - [djangoのデバッグモードをfalseにしてAzure Web Appにデプロイする方法](https://github.com/half-blue/A_plus_Tsukuba/wiki/django%E3%81%AE%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%E3%83%A2%E3%83%BC%E3%83%89%E3%82%92false%E3%81%AB%E3%81%97%E3%81%A6Azure-Web-App%E3%81%AB%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)
   - [Azure Web Appでビルド後にスクリプトを自動実行する](https://github.com/half-blue/A_plus_Tsukuba/wiki/Azure-Web-App%E3%81%A7%E3%83%93%E3%83%AB%E3%83%89%E5%BE%8C%E3%81%AB%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%97%E3%83%88%E3%82%92%E8%87%AA%E5%8B%95%E5%AE%9F%E8%A1%8C%E3%81%99%E3%82%8B)
