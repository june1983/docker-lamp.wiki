こちらのドキュメントはMacユーザーを対象にしています。

## Docker Desktop をインストールする
以下の公式サイトからダウンロードが可能です。
https://www.docker.com/products/docker-desktop/

※ intel Chip と Apple Chip チップではシステム要件が異なるため、[公式ドキュメント](https://matsuand.github.io/docs.docker.jp.onthefly/desktop/mac/install/)を確認してください。

※ Apple チップの場合、十分な機能性を確保するためには、Rosetta 2 のインストールをお勧めします。

## Docker Content Trust（DCT）を有効にする
`~/.bashrc` や `~/.zshrc` に追記する。

```
export DOCKER_CONTENT_TRUST=1
```

DCTは、Dockerイメージを「なりすまし」と「改ざん」から保護するセキュリティ機能です。

* Docker イメージへ発行者のデジタル署名を付ける
* イメージの利用時(pull など)に「発行者」と「イメージが改ざんされていないこと」を検証する

push, build, create, pull, run のコマンド実行時に自動で機能します。

[Client Enforcement with Docker Content Trust](https://docs.docker.com/engine/security/trust/#client-enforcement-with-docker-content-trust)