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

Once MySQL is installed, follow the [MySQL Setup](https://github.com/QuarkNet-HEP/cima-wzh/wiki/MySQL-Setup) page of this wiki to configure it for use with CIMA.

## Git
You'll access the CIMA source code through the QuarkNet GitHub [repository](https://github.com/QuarkNet-HEP/cima-wzh), so you'll need Git installed.  Git is installed by default on Ubuntu 20.04; if for some reason it isn't on your copy, its package is `git` and you can install it with
```
$ sudo apt install git
```
