By default, servatrice requires no database connection to allow game play.  How ever, adding a database and connecting servatrice to it increases the servers functionality.  Additional functionality when using a database includes server room / game type management, various server tab description / announcement functionality, user account management allowing for name reservations, customized user information, user banning, server side deck storage, game replay functionality, and chat logging. The various scripts and sample files included in the repository have been tested and used against the mysql/mariadb database server.  However, as long as the DB understands the basic database calls made by servatrice and a driver for the db exists you should be able to use any other type of database server.  The steps described below assume the use of the mysql database server.  If you're using a different database server you will need to translate the various commands into your database server's command syntax.

- [Initial Database Configuration](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-Servatrice#initial-database-configuration)
- [Updating Servatrice Configuration to use the Database](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-Servatrice#updating-servatrice-configuration-to-use-the-database)
- [User Authentication, Registration and Management](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-Servatrice#user-authentication-registration-and-management)
- [Using Docker](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-Servatrice#using-docker)
- [Using Docker Compose](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-Servatrice#using-docker-compose)
- [Hosting servatrice on PaaS platforms like Heroku](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-Servatrice#hosting-Servatrice-on-paas-platforms-like-heroku)
- [Additional References](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-Servatrice#additional-references)
- [Additional Servatrice Configuration Options](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-Servatrice#additional-servatrice-configuration-options)

```
future sections (not existing yet)
- [Server Requirements and Scaling](https://github.com/Cockatrice/Cockatrice/wiki/Setting-up-Servatrice#server-requirements-and-scaling)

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
```php
function crypt_password($password, $salt = '') {
    if ($salt == '') {
        /* A salt is a 16-char random string that needs to be generated only the first time the
         * password is hashed. If no salt has been externally provided, we generate one here.
         */
        $saltChars = 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890';
        for ($i = 0; $i < 16; ++$i) {
            $salt .= $saltChars[rand(0, strlen($saltChars) - 1)];
        }
    }
    // the salt gets prepended to the user-provided password
    $key = $salt . $password;
    for ($i = 0; $i < 1000; ++$i) {
        // 1000 rounds of sha512
        $key = hash('sha512', $key, true);
    }
    /* The hashed password can contain binary, unreadable characters. To avoid problems
     * in storing it, we get its base64 representation. The plaintext salt used is prepended
     * in order to be able to recalculate the same hash when checking the user password.
     */
    return $salt . base64_encode($key);
}
```

#### Editing values in mysql
You can update user properties and more through mysql, log in with a privileged account or just use the server account created above on the command line like this:
```
mysql -u servatrice -pfoobar servatrice
# in mysql giving a user admin(1), moderator(2) and judge(4)
update cockatrice_users set admin=7 where name="[username]";
# checking afterwards can be done with select
select * from cockatrice_users where name="[username]";
```

### Creating a Room
When using the SQL backend, there are no rooms by default.  To create your first room, you can run the following SQL command against the Servatrice database:

```
insert into servatrice.cockatrice_rooms (name,descr,permissionlevel,privlevel,auto_join,join_message,chat_history_size) values ('General room','Play anything here.','NONE','NONE',1,'This message is only here to show that rooms can have a join message.',100);
```

You can change the permissionlevel above to be one of `'NONE'`, `'REGISTERED'`, `'MODERATOR'`, or `'ADMINISTRATOR'`.  The privlevel can be one of `'NONE'`, `'PRIVILEGED'`, `'VIP'`, `'DONATOR'`, and you can disable auto-join by setting that value to `0`.


### Using Docker

You can use Docker to set up the database and build Servatrice with possibly minimal hassle. 
Follow these steps:

#### 1. Database setup

**1.1. Clone the Cockatrice repository locally**
```
    git clone <repo_url>
    cd Cockatrice
```
**1.2. Create the container to run the MySQL database**
> [!NOTE] 
> The following instructions have been tested and work on Ubuntu 24.04.4 LTS. I cannot guarantee the efficacy of this method or accuracy of commands for other distributions.
```
    docker create -v ./mysql-db --name servatrice-db mysql /bin/true
```

**1.3 Database setup**

Create a directory for the mysql config file
`mkdir mysql-conf`

Create a file named `my.conf` in this directory, containing: 
```
[mysqld]
sql_mode = " "
```
This disables strict mode on the MySQL database, which causes errors

**1.4. Mount the SQL Server to this directory**
```
docker run --name servatrice-mysql \
    -e MYSQL_ROOT_PASSWORD=password \
    --volumes-from servatrice-db \
    -v $(pwd)/mysql-conf/my.cnf:/etc/mysql/conf.d/my.cnf \
    -d mysql
```
This creates a MySQL container mounted to the config directory we created, disabling strict mode 
> Don't worry about the MySQL root password being `password`; this container is only visible internally within Docker.

**1.5 Create and run a quick SQL script to set up the database schema**

Create the database before running it, then populate it with the admin user after it is initialized. This should be ran directly in Cockatrices directory.
```
    sed '1s/^\xEF\xBB\xBF//' < ./servatrice/servatrice.sql > db_setup.sql
    echo -e "create database servatrice;\nuse servatrice;\n$(cat db_setup.sql)" > db_setup.sql
    echo "
    insert into servatrice.cockatrice_users (admin,name,password_sha512,active)
    values (1,'servatrice','jbB4kSWDmjaVzMNdU13n73SpdBCJTCJ/JYm5ZBZvfxlzbISbXir+e/aSvMz86KzOoaBfidxO0s6GVd8t00qC0TNPl+udHfECaF7MsA==',1);
    " >> db_setup.sql
```

Then, run it using the following command:

```
    docker exec -i servatrice-mysql mysql -uroot -ppassword < db_setup.sql
```

#### 2. Servatrice server build and setup

Once you have the database going, you can look at Servatrice itself.

**2.1. Build Servatrice**
```
    docker build -t servatrice .
```
> This takes a LONG time.

**2.2 Configure Servatrice**
```
    cp ./servatrice/servatrice.ini.example servatrice.ini
```
Then, edit `servatrice.ini` to your pleasure. Most importantly, make sure your database settings are as below:
```
    hostname=servatrice-mysql
    username=root
    password=password
```

**2.3 Run Servatrice**
```
    docker run -it -d --link servatrice-mysql \
        --mount type=bind,source=$PWD/servatrice.ini,target=/tmp/servatrice.ini \
        -p 4748:4748 \
        --name servatrice \
        servatrice --config /tmp/servatrice.ini --log-to-console
```
That's it!


#### Docker Compose

There is also a docker-compose file available which will configure and run both a MySQL server and Servatrice.
The docker-compose setup scripts can be found in the [`servatrice/docker`](https://github.com/Cockatrice/Cockatrice/tree/master/servatrice/docker) folder and vary only slightly from the default sql and server .ini files. The setup scripts can either be modified in place, or docker-compose can mount alternative files into the images if you prefer.

To run Servatrice via docker-compose, first install docker-compose following the [install instructions](https://docs.docker.com/compose/install/).<br>
Once installed, run the following from the root of the repository:
```bash
docker-compose build    # Build the Servatrice image using the same Dockerfile as above.
docker-compose up       # Setup and run both the MySQL server and Servatrice.
```

>[!NOTE]
>Similar to the above Docker setup, this will expose port 4748 for websocket connections.

>[!NOTE]
>The first time running the docker-compose setup, the MySQL server will take a little time to run the initial setup scripts. Due to this, the Servatrice instance may fail the first few attempts to connect to the database. Servatrice is set to `restart: always` in the docker-compose.yml, which will allow it to continue attempting to start up. Once the MySQL scripts have completed, Servatrice should then connect automatically on the next attempt.

#### Docker Compose in Windows

A out of box working docker-compose file has been added to help setup in Windows.

Docker in Windows requires additional steps in form of using Docker Desktop to allow resource sharing from the drive the volumes are mapped from, as well as potential workarounds needed to get file sharing working in Windows. This [StackOverflow discussion sheds some light on it](https://stackoverflow.com/questions/42203488/settings-to-windows-firewall-to-allow-docker-for-windows-to-share-drive)


### Using Docker Compose
#### 1. Clone the Cockatrice repository locally
```
    git clone <repo_url>
    cd Cockatrice
```
#### 2. Run the docker-compose.yml
Depending on the version and type of install of docker you have (see [here](https://forums.docker.com/t/docker-compose-vs-docker-compose/137884) and [here](https://docs.docker.com/compose/install/standalone/)) then run either of the following depending on your install:  

**2a. with docker-compose**
```
docker-compose build    # Build the Servatrice image using the same Dockerfile as above.
docker-compose up       # Setup and run both the MySQL server and Servatrice.
```
**2b. with docker compose**
```
docker compose build    # Build the Servatrice image using the same Dockerfile as above.
docker compose up       # Setup and run both the MySQL server and Servatrice.
```
#### 3. Tweaks and Longevity
Once you're sure it is running correctly you can utilize the `-d` flag after the `up` command to detach from the container when starting it.   Additionally, adjusting the `Cockatrice/servatrice/docker/servatrice-docker.ini` can be done in order to add additional settings changes the same as the regular servatrice.ini file. You can find an example in `Cockatrice/servatrice.ini.example`. Don't forget to restart the Servatrice container if you do!  


### Hosting servatrice on PaaS platforms like Heroku

Servatrice will respect the `PORT` and `DATABASE_URL` environmental variables, using them instead of a config file if present.
When the `DATABASE_URL` variable is present, servatrice also assumes the `cockatrice` table prefix as well as `sql` mode for authentication and room creation.
`DATABASE_URL` should be a full mysql connection string: ex. `mysql://user:pass@host.com/database`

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
- SSL Websockets (NGINX): https://github.com/Cockatrice/Cockatrice/wiki/Using-NGINX-to-Wrap-Servatrice-Websockets-in-SSL

***

***
