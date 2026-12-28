# uenohajime.github.io

![Python application](https://github.com/uenohajime/uenohajime.github.io/workflows/Python%20application/badge.svg?branch=master)

このリポジトリは GitHub Actions を使って、MkDocs の静的サイトを自動生成しています。
`master` へのプルリクエストではビルドのみを行い、`master` へのプッシュ時に `gh-pages` ブランチへ公開します。

生成した静的サイトの URL は、[こちら](https://uenohajime.github.io/)です。

## ローカルでのビルド

Python 3.12 の仮想環境で次のコマンドを実行します。

```sh
python -m pip install -r requirements.txt
python -m mkdocs build
```

## 参考サイト

* [MkDocs](https://www.mkdocs.org/)
