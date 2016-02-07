# ローカル開発環境作成

## 必要になるもの
* Docker
* yaraneba APIソース

<br><br>

## 手順
1.Dockerイメージ取得

Scala用コンテナとMySQLコンテナが必要
以下を実行

```
docker pull takashioshikawa/scala-2.11.7
docker pull mysql
```

<br>

2.GitHubからyaranebaソース取得

Macのディレクトリは`~/various`

```
git clone https://github.com/TakashiOshikawa/shake-your-hips.git
```

<br>

3.Dockerコンテナ立ち上げ

docker-machineでVMは立ち上げておく

```
docker-machine start VM名
docker-machine env VM名
eval "$(docker-machine env VM名)"
```

コンテナ立ち上げ

```
# MySQLコンテナ
docker run --name yaraneba-mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root -d mysql

# Scalaコンテナ
docker run -it -v ~/various/scala_spray/shake-your-hips:/usr/src/shake-your-hips -p 80:8080 --link yaraneba-mysql:yaraneba-mysql --name yaraneba-scala takashioshikawa/scala-2.11.7
```

<br>

4.MySQLコンテナ初期化

ここを手作業でやるのはいずれ無くしたい…

Scalaコンテナ内で

```
yum install -y mysql

mysql -u root -h yaraneba-mysql -p < src/haskell/exe_yaraneba_scheme.sql
```

<br>

5.yaranebaの起動

Scalaコンテナの`/usr/src/shake-your-hips/`で

```
sbt
```

初回は実行に時間が掛かる

```
>re-start
```

これで起動する