By default, servatrice requires no database connection to allow game play.  How ever, adding a database and connecting servatrice to it increases the servers functionality.  Additional functionality when using a database includes server room / game type management, various server tab description / announcement functionality, user account management allowing for name reservations, customized user information, user banning, server side deck storage, game replay functionality, and chat logging. The various scripts and sample files included in the repository have been tested and used against the mysql/mariadb database server how ever as long as the DB understands the basic database calls made by servatrice and a driver for the db exists you should be able to use any other type of database server.  The steps described below assume the use of the mysql database server.  If your using a different database server you will need to translate the various commands into your database server's command syntax.

### Initial Database Configuration
The first few things you will need to setup in order to connect servatrice to a database is the actual database itself.  It is recommended that you do not use the default administrator/root account when connecting the server to a database for security reasons. Begin by issuing the following commands with in the mysql client using an account that has the rights to create new users and databases inside mysql.

```
create database servatrice;
create user 'servatrice'@'localhost' identified by 'password';
grant all privileges on servatrice.* to 'servatrice'@'localhost';
flush privileges;
```
The above commands first create a new database named servatrice and then creates a local user account inside mysql named servatrice with the password of password and grants that account full permissions on the newly created database.  Next we will need to create the database structure.  From the command line run the following command to build the database table structure.

```
mysql -u servatrice -ppassword servatrice < servatrice.sql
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

### User Registration and Management

### Additional References