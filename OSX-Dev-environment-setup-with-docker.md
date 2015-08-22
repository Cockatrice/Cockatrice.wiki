Very rough draft

```
Clone repo
Install Clion
Install Qt5
Set Clion CMAKE_PREFIX_PATH in settings
brew install protobuf cmake Caskroom/cask/dockertoolbox
docker-machine create --driver virtualbox --virtualbox-memory 8192 main-docker
eval $(docker-machine env main-docker)
mkdir mysql-db
docker create -v "$PWD/mysql-db" --name servatrice-db mysql  /bin/true
docker run --name servatrice-mysql -e MYSQL_ROOT_PASSWORD=password -p 3306:3306 --volumes-from servatrice-db -d mysql
docker run -it --link servatrice-mysql:mysql --rm -v $(pwd)/servatrice/servatrice.sql:/tmp/import_database.sql mysql sh -c 'exec mysql -h"$MYSQL_PORT_3306_TCP_ADDR" -P"$MYSQL_PORT_3306_TCP_PORT" -uroot -p"$MYSQL_ENV_MYSQL_ROOT_PASSWORD"'
> set @@global.sql_mode = '';
> create database servatrice;
> use servatrice;
> source /tmp/import_database.sql
> insert
docker build -t servatrice .
cp servatrice/servatrice.ini.example servatrice/servatrice.ini
vim servatrice/servatrice.ini # configure mysql - hostname = servatrice-mysql
docker run -it -d --link servatrice-mysql -v $(pwd)/servatrice/servatrice.ini:/tmp/servatrice.ini -p 4747:4747 servatrice --config /tmp/servatrice.ini --log-to-console
Connect Cockatrice to $(docker-machine ip main-docker) port 4747.

```