# Dockerコマンド

# 便利Tips
### 起動中のDockerコンテナをすべて停止させる
`docker stop $(docker ps -q)`

### 停止中のDockerコンテナをすべて削除する
`docker rm $(docker ps -aq)`

### Dockerイメージをすべて削除する
`docker image rm $(docker images -q)`
※Dockerコンテナが存在している場合はイメージの削除はできない

# Dockerfile
### RUNとCMDの違い
##### RUN
> ビルド時にコンテナ内で実行される
##### CMD
> 完成したイメージからコンテナを作成するときに実行される
