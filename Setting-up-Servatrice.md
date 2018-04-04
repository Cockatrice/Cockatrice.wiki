By default, servatrice requires no database connection to allow game play.  How ever, adding a database and connecting servatrice to it increases the servers functionality.  Additional functionality when using a database includes server room / game type management, various server tab description / announcement functionality, user account management allowing for name reservations, customized user information, user banning, server side deck storage, game replay functionality, and chat logging. The various scripts and sample files included in the repository have been tested and used against the mysql/mariadb database server how ever as long as the DB understands the basic database calls made by servatrice and a driver for the db exists you should be able to use any other type of database server.  The steps described below assume the use of the mysql database server.  If your using a different database server you will need to translate the various commands into your database server's command syntax.

- [Initial Database Configuration](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-servatrice#initial-database-configuration)
- [Updating Servatrice Configuration to use the Database](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-servatrice#updating-servatrice-configuration-to-use-the-database)
- [User Authentication, Registration and Management](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-servatrice#user-authentication-registration-and-management)
- [Using Docker](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-Servatrice#using-docker)
- [Additional References](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-servatrice#additional-references)
- [Additional Servatrice Configuration Options](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-servatrice#additional-servatrice-configuration-options)

```
future sections (not existing yet)
- [Server Requirements and Scaling](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-servatrice#server-requirements-and-scaling)

```

If you're about to run (or are already running) your own Servatrice server for Cockatrice make sure to check these topics as well:
- [[Servatrice Server Maintenance]]
- [[Servatrice FAQ / Troubleshooting]]


### Initial Database Configuration
The first couple of things you will need to setup in order to connect servatrice to a database is the actual database itself as well as a user account able to manage that database.  It is recommended that you do not use the default administrator/root account when connecting the server to a database for security reasons. Begin by issuing the following commands with in the mysql client using an account that has the rights to create new users and databases inside mysql.

```
create database servatrice;
create user 'servatrice'@'localhost' identified by 'foobar';
grant all privileges on servatrice.* to 'servatrice'@'localhost';
flush privileges;
```
The above commands first create a new database named servatrice and then creates a local user account inside mysql named servatrice with the password of foobar and grants that account full permissions on the newly created database.  Next we will need to create the database structure.  From the command line run the following command to build the database table structure.

```
mysql -u servatrice -pfoobar servatrice < servatrice.sql
```
* _**Note**_: the servatrice.sql file can be located under the servatrice folder from the cockatrice github repo.

Once the command completes you can log into the database server and verify that the database tables were created successfully.  Do so by issuing the following commands from with in the mysql client.
```
use servatrice;
show tables;
```

You should get a result similar to below.  If not the database table creation failed and there will need to be some investigation as to why.
```
+-----------------------------+
| Tables_in_servatrice        |
+-----------------------------+
| cockatrice_bans             |
| cockatrice_buddylist        |
| cockatrice_decklist_files   |
| cockatrice_decklist_folders |
| cockatrice_games            |
| cockatrice_games_players    |
| cockatrice_ignorelist       |
| cockatrice_log              |
| cockatrice_news             |
| cockatrice_replays          |
| cockatrice_replays_access   |
| cockatrice_rooms            |
| cockatrice_rooms_gametypes  |
| cockatrice_servermessages   |
| cockatrice_servers          |
| cockatrice_sessions         |
| cockatrice_uptime           |
| cockatrice_users            |
+-----------------------------+
18 rows in set (0.00 sec)
```

### Updating Servatrice Configuration to use the Database
Once you have completed the database setup procedures under the "Initial Database Configuration" section above you will need to update your servatrice configuration file to connect to the database.  There is a number of sections in the servatrice.ini file that either need to be updated or can be updated to allow various functionality options.  This section only describes the portions of the configuration file that are required in order to connect the servatrice application to a database server.  Additional configuration options with in the servatrice.ini file will be described in other sections of this wiki as time allows the additions of the information.

Locate the section of the servatrice.ini labeled "[database]".
Notice there are a number of options and a description of each.  Change the following values to the settings shown below.
```
type=mysql
prefix=cockatrice
hostname=localhost
database=servatrice
user=servatrice
password=foobar
```
* _**Note**_: If your servatrice server and database server are not on the same machine, update the hostname= line to specify the name of the database server you would like servatrice to connect to.  Make sure if this is the case that connectivity is properly configured allowing such things like ports on firewalls to be open.

* _**Note**_: If you have changed the password that the mysql servatrice user account uses, update the password= line to reflect the correct password.

Once you have updated the configuration information listed above you should be able to start/restart your servatrice application and it will now be connected to the database defined.  Something to mention at this point.  Once the database information has been placed into the servatrice configuration file as described above you will want to make sure you have the correct file permissions defined on the servatrice.ini file for who can access it.  Since the mysql user account information is stored in clear text anyone with access to the file will be able to see the account information and potentially gain access to the database information.

### User Authentication, Registration and Management
By default, even if you have connected the servatrice application to a database by following the various sections of this wiki page users are not authenticated against any user information stored in the database. This may sound odd but you can configure the servatrice application to connect to a database and use only the functionality of something like room / game type management and disregard user authentication against the database.  How ever, most people configuring a database connection are looking to actually authenticate and manage users using a database as a central storage for account information.  It's fairly simple to configure servatrice to authenticate users against the database.  Make sure you have completed the "Initial Database Configuration" section listed above as well as the "Updating Servatrice Configuration to use the Database" to connect servatrice to a database.  Once those two sections are completed successfully edit the servatrice.ini configuration file and locate the section labeled "[authentication]". Notice the various options and descriptions and then change the following configuration option to the settings shown below.

```
method=sql
```
Once you have updated the configuration information listed above you should be able to start/restart your servatrice application and it will now be connected to the database and begin authenticating users against the database.

* _**Note**_: There is no built in client user management functionality when it comes to registering users or managing user account information.  The only thing available for this type of functionality is a web management interface (Servatrice Web Admin UI) listed under the "Additional References" section below.

Now that the servatrice applications is connected to the database and user authentication has been configured to authenticate users against the database the following command can be run from with in the mysql client to add the first admin user into the database with the username of "servatrice" and the password of "password".
```
insert into servatrice.cockatrice_users (admin,name,password_sha512,active) values (1,'servatrice','jbB4kSWDmjaVzMNdU13n73SpdBCJTCJ/JYm5ZBZvfxlzbISbXir+e/aSvMz86KzOoaBfidxO0s6GVd8t00qC0TNPl+udHfECaF7MsA==',1);
```

* _**Note**_: Passwords in the servatrice database are stored using an SHA / salted hash. You can **NOT** simply add the users password in clear text into the database as it will not properly be hashed and result in user authentication failures.  The following PHP based function can be used to convert user passwords to hashed values that can then be used to insert into the database user account information.
```
function crypt_password($password, $salt = ''){
                if ($salt == '') {
                        $saltChars = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890';
                        for ($i = 0; $i < 16; ++$i)
                        $salt .= $saltChars[rand(0, strlen($saltChars) - 1)];
                }
                $key = $salt . $password;
                for ($i = 0; $i < 1000; ++$i)
                $key = hash('sha512', $key, true);
                return $salt . base64_encode($key);
        }
```
____

### Using Docker

docker-machine steps can be ignored completely if running on linux.
```
# OSX specific steps
brew install protobuf cmake Caskroom/cask/dockertoolbox
docker-machine create --driver virtualbox --virtualbox-memory 8192 main-docker
eval $(docker-machine env main-docker)

# for ubuntu, `alias docker='sudo docker'`
mkdir mysql-db
docker create -v "$PWD/mysql-db" --name servatrice-db mysql  /bin/true
docker run --name servatrice-mysql -e MYSQL_ROOT_PASSWORD=password -p 3306:3306 --volumes-from servatrice-db -d mysql
docker run -it --link servatrice-mysql:mysql --rm -v $(pwd)/servatrice/servatrice.sql:/tmp/import_database.sql mysql sh -c 'exec mysql -h"$MYSQL_PORT_3306_TCP_ADDR" -P"$MYSQL_PORT_3306_TCP_PORT" -uroot -p"$MYSQL_ENV_MYSQL_ROOT_PASSWORD"'
> set @@global.sql_mode = '';
> create database servatrice;
> use servatrice;
> source /tmp/import_database.sql
> insert into servatrice.cockatrice_users (admin,name,password_sha512,active) values (1,'servatrice','jbB4kSWDmjaVzMNdU13n73SpdBCJTCJ/JYm5ZBZvfxlzbISbXir+e/aSvMz86KzOoaBfidxO0s6GVd8t00qC0TNPl+udHfECaF7MsA==',1);
docker build -t servatrice .
cp servatrice/servatrice.ini.example servatrice/servatrice.ini
vim servatrice/servatrice.ini # configure mysql - hostname = servatrice-mysql, password = password
docker run -it -d --link servatrice-mysql -v $(pwd)/servatrice/servatrice.ini:/tmp/servatrice.ini -p 4747:4747 servatrice --config /tmp/servatrice.ini --log-to-console
Connect Cockatrice to $(docker-machine ip main-docker) port 4747.
docker logs -f (container-name) #output from docker run
```

### Additional Servatrice Configuration Options
Configuration file can be passed to the servatrice excutable with the '--config' parameter

`servatrice --config /path/to/servatrice.ini`

<!--### Ongoing Servatrice Server Maintenance
TBD

### Server Requirements and Scaling
TBD

### FAQ / Troubleshooting
TBD-->

### Additional References
- Servatrice Web Admin UI: https://github.com/woogerboy21/servatriceadminwebui
- Netdata Chart Plugin: https://github.com/skwerlman/netdata-cockatrice-plugin