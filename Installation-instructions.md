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

## Set up the log file

Replace `/var/log/tbd.log` with the value you chose for `LOG_FILE` in `Config.php`.

```bash
sudo touch /var/log/tbd.log
sudo chmod 666 /var/log/tbd.log
```

## Create an empty database

```bash
mysql -u root -e 'create database tbd charset utf8mb4'
php scripts/migration.php 
```

## Modify /etc/httpd/conf/httpd.conf (as root)

Activate `mod_rewrite`: ensure the following line is not commented out:

```
LoadModule rewrite_module modules/mod_rewrite.so
```

Configure [php-apache](https://wiki.archlinux.org/index.php/Apache_HTTP_Server#Using_libphp) following the instructions.

Allow `.htaccess` files:

```
<Directory "/srv/http">
    ...
    AllowOverride All
    ....
</Directory>
```

## Restart the services

```bash
sudo systemctl restart mariadb
sudo apachectl restart
```

## Try it!

Now http://localhost/tbd/www/ should work.

## Keeping up to date

Update the code:

```bash
git pull
```

Git will let you know if any further action is needed:

* database schema changes: run `php tools/migration.php`;
* config file changes: compare your `Config.php` file with `Config.php.sample`;
* htaccess changes: compare your `www/.htaccess` file with `www/.htaccess.sample`.

## Coding style

We follow the [Google Java style guide](https://google.github.io/styleguide/javaguide.html). Most of the time you can just follow the style of existing code.

## Localization

See [Localization](https://github.com/CatalinFrancu/tbd/wiki/Localization).
