## Assumptions

* You are running Arch Linux + MariaDB + Apache.
* The source code will reside under `/srv/http/tbd`.
* The development site will be available at http://localhost/tbd/www/.
* MariaDB connects with `username=root`, `password=<none>`, `host=localhost`, `database=tbd`.

For different setups, please adapt the instructions below.

## Install required packages

```bash
sudo pacman -S apache mariadb php php-apache git gettext marked
```

## Clone and set up the tbd repo

```bash
cd /srv/http/
sudo git clone https://github.com/CatalinFrancu/tbd
sudo chown -R youruser.youruser tbd
cd tbd
scripts/setup.sh
```

## Edit Config.php

Most likely you will only need to change

* `URL_HOST` and `URL_PREFIX` if your website URL is different;
* `DB_*` if your MariaDB has different connection parameters.

## Create an empty database

```bash
mysql -u root -e 'create database tbd2 charset utf8mb4';
php scripts/migration.php 
```
