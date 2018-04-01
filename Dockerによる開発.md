

## 便利コマンド
コンテナを全て削除したいとき
`docker rm $(docker ps -aq)`

イメージを全て削除したいとき
`docker images -aq | xargs docker rmi`