# POST_BUILD_COMMAND

>Oryx と呼ばれる App Service のビルド システムでは、アプリの設定 SCM_DO_BUILD_DURING_DEPLOYMENT が 1 に設定されていると、アプリをデプロイする際に次のステップが実行されます。

>POST_BUILD_COMMAND 設定を指定した場合は、カスタムのビルド後スクリプトを実行します。 (前述のように、このスクリプトは、他の Python スクリプトや Node.js スクリプト、pip コマンド、npm コマンド、さらに、Node ベースのツールを実行できます。)

![image](https://user-images.githubusercontent.com/40143183/188566626-bf738951-f23d-4319-83a5-769b4366bedb.png)
1. WebAppの画面 > 設定 > 構成 を開く。
2. アプリケーション設定に`POST_BUILD_COMMAND`を追加する。`manage.py`のあるフォルダからの相対パスで指定する。
3. 上の方にある「保存」をちゃんと押す。忘れがちなので注意。

# 参考資料
https://docs.microsoft.com/ja-jp/azure/app-service/configure-language-python#customize-build-automation