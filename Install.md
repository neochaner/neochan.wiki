Installation process
-----------


#### Example for Ubuntu18 :


##### 1. Update and install software
```
apt-get update & upgrade
apt-get install nginx git php-fpm php-mysql php-mbstring php-apcu php-memcached php-gd php-bcmath mysql-server memcached graphicsmagick gifsicle imagemagick ffmpeg exiftool
apt-get install php
```


##### 2. Clone repository
```
mkdir /var/www/neochan
git clone https://github.com/neochaner/neochan /var/www/neochan
```


##### 3. Create database and user

###### neo_user - change username! 
###### neo_pass - change password!

```
mysql
CREATE DATABASE neochan;
CREATE USER 'neo_user'@'127.0.0.1' IDENTIFIED BY 'neo_pass';
GRANT ALL PRIVILEGES ON neochan.* TO 'neo_user'@'127.0.0.1';
FLUSH PRIVILEGES;
exit
```


##### 4. Restart Services
```
service nginx restart
service mysql restart
service php7.2-fpm restart
```


##### 5. Set Rights
```
chown -R www-data /var/www/neochan/*
```


##### 6. Add cron job
```
*/1 * * * * cd /var/www/neochan; php /var/www/neochan/cron.php
```

##### 7. Apply database login/password (после окончания будет создана доска /b)
```
php /var/www/neochan/install.php "/var/www/neochan" "neochan" "neo_user" "neo_pass"
```


##### 8. Change default password

Open browser:  https://site.com/mod.php?/

login 		- admin
password 	- password

Change default password





