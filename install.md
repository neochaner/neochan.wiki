


Установка
-----------

Требования:

* Unix or Unix-like OS
* Apache/Nginx
* MySQL / MariaDB
* PHP >= 5.6 (mysql, mbstring, memcached, gd, bcmath)





#### Пример установки Ubuntu18 :



##### 1. Устанавливаем необходимый софт
```
apt-get update & upgrade
apt-get install nginx git php-fpm php-mysql php-mbstring php-apcu php-memcached php-gd mysql-server memcached graphicsmagick gifsicle imagemagick ffmpeg exiftool
apt-get install php
```


##### 2. Клонируем репозиторий
```
mkdir /var/www/neochan
git clone https://github.com/neochaner/neochan /var/www/neochan
```


##### 3. Создаём базу данных и пользователя

###### neo_user - database username (измените на любое имя!) 
###### neo_pass - database password (измените на любой пароль!)

```
mysql
CREATE DATABASE neochan;
CREATE USER 'neo_user'@'127.0.0.1' IDENTIFIED BY 'neo_pass';
GRANT ALL PRIVILEGES ON neochan.* TO 'neo_user'@'127.0.0.1';
FLUSH PRIVILEGES;
exit
```


##### 4. Перезапускаем службы
```
service nginx restart
service mysql restart
service php7.2-fpm restart
```


##### 5. Меняем права на папки
```
chown -R www-data /var/www/neochan/*
```


##### 6. Настраиваем NGINX по своему вкусу


##### 7. Добавляем NGINX location

```
location ~ ^/embed/ {
    rewrite ^/embed/([\w\d_-]+)/([\w\d_-]+).jpg$ /embed.php?service=$1&id=$2 last;
}
```


##### 8. Настраиваем чан (после окончания будет создана доска /b)
```
php /var/www/neochan/install.php "/var/www/neochan" "neochan" "neo_user" "neo_pass"
```


##### 9. Генерация страниц
------------
Статические страницы (claim.html, boards.html, index.html) нуждаются в постоянной пересборке, 
поэтому необходимо добавить эти задачи в crontab 

```cron
*/10 * * * * cd /srv/http; /usr/bin/php /srv/http/boards.php
*/5 * * * * cd /srv/http; /usr/bin/php /srv/http/claim.php
*/20 * * * * cd /srv/http; /usr/bin/php -r 'include "inc/functions.php"; rebuildThemes("bans");'
*/5 * * * * cd /srv/http; /usr/bin/php /srv/http/index.php
```


##### 10. Меняем пароль по умолчанию

Заходим по адресу https://site.com/mod.php

login 		- admin
password 	- password

Меняем пароль.





