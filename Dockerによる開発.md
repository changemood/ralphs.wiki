
## ざっくり概要
- 以下のコンテナをオーケストレーション
  - DockerHubのrubyイメージをベースに、ralphs向けにカスタマイズしたイメージ
  - DockerHubそのままのpostgresqlイメージ
  - DockerHubそのままのredisイメージ

## 手順
1. ローカルのアプリルートに移動\
`$cd path/to/ralphs`
1. docker-compose.ymlをビルドして、アプリコンテナとDBコンテナをオーケストレーション\
`$docker-compose build`
1. ビルドしたコンテナ群を起動
`$docker-compose up -d`

## 開発時に使うコマンド


## 便利コマンド
- コンテナを全て削除したいとき\
`$docker rm -f $(docker ps -aq)`

- イメージを全て削除したいとき\
`$docker images -aq | xargs docker rmi`

- ほげ\
`$rm -rf tmp/pids/`