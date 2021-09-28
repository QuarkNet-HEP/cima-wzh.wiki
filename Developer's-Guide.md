# Software
CIMA runs on the LAMP stack in production:
* Ubuntu 16.04 - 20.04
* Apache 2.4
* MySQL 8
* PHP 7.0 - 7.4

You'll need PHP and MySQL.  If you wish to try a different OS and webserver, you're welcome to.  Document your experience so we can include it here.

To install a standard stack in one line, use
```
$ sudo apt install apache2 php libapache2-mod-php mysql-server
```
If you want to experiment with the stack, use the following sections for individual components.

[Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-20-04) has a great guide to installing the LAMP stack on Ubuntu 20.04.  Look there for anything not covered by what's below.

## Apache
Apache is not installed by default in Ubuntu 20.04.  Its repository package is `apache2`; install it with
```
$ sudo apt install apache2
```
Get used to including the version number in all commands, since Ubuntu uses `apache2`, not `apache` (i.e., `$ sudo systemctl reload apache2`).  Be aware that Debian Linux and its derivatives, including Ubuntu, have created their own file structure and configuration system for Apache, so if you have experience with it on other platforms, your knowledge may not carry over.

## PHP
PHP is not installed by default in Ubuntu 20.04.  The repository package `php` is a dependency package that installs whatever the latest version available for that Ubuntu release is, which is almost certainly what you want.  If you intend to use Apache as your webserver, you'll also want the Apache PHP mod, `mod_php`, which is installed as the package `libapache2-mod-php`.  So, in most cases, run
```
$ sudo apt install php libapache2-mod-php
```

## MySQL
MySQL has separate packages for its client and server programs, and neither are installed by default in Ubuntu 20.04.  CIMA requires only the server.  That Ubuntu repository package is `mysql-server`; install it with
```
$ sudo apt install mysql-server
```

## Git
You'll access the CIMA source code through the QuarkNet GitHub [repository](https://github.com/QuarkNet-HEP/cima-wzh), so you'll need Git installed.  Git is installed by default on Ubuntu 20.04; if for some reason it isn't on your copy, its package is `git` and you can install it with
```
$ sudo apt install git
```

# Configuration

## MySQL
As always, [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04) has a great guide on getting MySQL up and running.

MySQL maintains its own set of user accounts that are separate from those of your operating system.  This includes a MySQL 'root' user, which is distinct from your Linux 'root' user, but which plays the same role as a "superuser" within the context of MySQL.  If you've just installed MySQL, you should run the `$ sudo mysql_secure_installation` script to set the MySQL 'root' user's password, as described in the article above.

MySQL includes its own "shell" program you can access with the `mysql` command.  Specifically, login as

    $ mysql -u root -p

where `-u root` means "use `mysql` as the 'root' user", and `-p` means "prompt me for the user's password".  When prompted, enter the password you set for the 'root' user when you ran `mysql_secure_installation`.  You should see a MySQL shell prompt `mysql >` where you can type commands.

Once you have MySQL installed with a 'root' user and password, you need to do five things to make it work with CIMA:

1) Create a MySQL user for CIMA
2) Create a MySQL database for CIMA
3) Give the user permission to use the database
4) Create the right schema within the database, either manually or by loading a backup
5) Configure CIMA to use this MySQL installation

### 1) The CIMA MySQL user
Like the Linux 'root' user, the MySQL 'root' user has elevated permissions, so you shouldn't use it for everyday work.  Instead, create an *ad hoc* user for CIMA to access the database with.  We'll call it 'cimauser', but you can name it whatever you want to.

Login to your MySQL shell as 'root' as shown above (since root permissions are required to create a new user).  What MySQL considers a "user" is really a combination of a username and a hostname, where the hostname in this case is the location of the MySQL server installation with respect to the Apache installation.  If you're running both from the same machine, the host will be `localhost`; if your MySQL server is on a separate server (say, `i2u2-db.crc.nd.edu`), you'll use that.  We'll assume `localhost` for the sake of discussion, in which case what we'll be creating is a MySQL user 'cimauser'@'localhost'.  Note that MySQL insists on the use of single quotes around each part, as shown.

Run this command to create the user:

    mysql> CREATE USER 'cimauser'@'localhost' IDENTIFIED BY '{pw}';

where `{pw}` is the new user's password.  This can be any strong password you like, just make sure you remember it.

### 2) The CIMA database
Now create the database.  It's common for some names and locations that will be stored in it to use non-Latin characters, so you should keep the character set and collation options shown:

    mysql> CREATE DATABASE `CIMA` CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
    
`CIMA` is the name of the database you're creating; like the MySQL username and password, this can be anything you like.

### 3) Database permissions
Give the new MySQL user permissions to use this database:

    mysql> GRANT ALL ON CIMA.* TO 'cima'@'localhost';

`GRANT ALL` means "give all permissions," and `CIMA.*` means "all tables within the `CIMA` database."  If you named your database something other than `CIMA`, you should use that name instead.

### 4) Create the CIMA database schema

CIMA does not require any "initial" data to function, it needs only the right set of tables and relations (the "schema") to write to.  If you don't have access to a database backup for testing, you can create your own schema as shown in a separate location (TODO: make this exist).

If you do have a backup dump file, say `backup.sql`, you can now upload it to the database you just created, which will automatically create the schema and fill its tables with whatever data was in the database used to create the dump.  You'll do this from the Linux command line, not the `mysql` command line, so if you're still in the `mysql` shell, exit with `mysql> exit;` and run

    $ mysql -u root -p CIMA < /path/to/backup.sql

where the angle bracket is used as an "arrow" to show that the data in `backup.sql` is being loaded into the `CIMA` database that we created above.  The database must already exist when you run this command; it won't create one automatically.  We're using the MySQL 'root' user to avoid permissions issues, since we only need to do this once.  Again, if you named your database something other than `CIMA`, use that name instead.

### CIMA MySQL configuration
During the process of setting up the MySQL database, you established four parameters:

1) The hostname for the MySQL server
2) The MySQL username for its CIMA user
3) The password by which this user authenticates to MySQL
4) The name of the CIMA database

CIMA needs to know these four parameters in order to interact with the database.  This is accomplished via the `mc.config` file which, for security, is never placed in a directory where Apache might serve it to a user.

Within the `mc.config` file, you should see a PHP function `getDBConfig()` that defines and returns an associative array of configuration parameters, `$db_config`, as in the sample file:
```
function getDBConfig(){
        $db_config = array(
                "db_host" => "database_hostname";
                "db_login" => "database_user_login",
                "db_pw" => "database_user_password",
                "db_name" => "database_name"
        );

        return $db_config;
}
```
For each parameter, replace the value on the right side of the `=>` symbol with the appropriate value (keep the double quotes).  Save and close the file.

CIMA and MySQL should now be fully prepared to work with each other.  If you get errors at any part of the process, do a web search for the error message or contact Joel.
