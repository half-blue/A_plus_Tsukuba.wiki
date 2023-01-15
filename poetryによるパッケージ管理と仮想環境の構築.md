`poetry`を使用すると、パッケージの管理や仮想環境の管理が簡単になります。誰でも簡単にローカル環境を構築できるようになります。

# `pyenv`のインストール（Optionalだが推奨）
複数のPythonバージョンを共存させるために利用します。やり方はググってね。

Windowsの場合は既存のPythonを全部消してから`pyenv-win`を入れ、環境を全部リセットしてしまうのが楽だしキレイです。

# `poetry`のインストール
https://python-poetry.org/docs/

環境によっては`poetry`コマンドを通すために、`PATH`を編集する必要があります。ググってみてね。

# 仮想環境をプロジェクト内に作成するように設定する。
```
$ poetry config virtualenvs.in-project true
```

# 仮想環境を作成する・更新する
リポジトリのフォルダに移動し、以下を実行するだけです。
```
poetry install
```

# 仮想環境に入る
```
poetry shell
```

# パッケージを追加する
```
poerty add <パッケージ名>
```
実行すると、`pyproject.toml`と`poetry.lock`が更新されます。パッケージ追加後はその変更を全員に反映させるために、その2ファイルを含んだPRを作成してください。

## 開発用パッケージの追加
テストツールやlinterなどは、`dev`グループで追加します
```
poerty add --group dev <パッケージ名>
```

