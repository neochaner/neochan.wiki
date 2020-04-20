For beginners, I have prepared a script that will do everything for you.

1. Create **NEW** vps with Ubuntu18
2. Copy and execute this command: 
"bash <(wget -qO- https://raw.githubusercontent.com/neochaner/neochan/master/static/docs/autoinstall.sh)"


After install, open https://{your-site}/mod.php?/ and login with credentials admin/password and **Change default password**!


After that, the script will install all the necessary software.
The site will be located in the folder **/var/www/neochan**
The password from the database will be written to **/var/www/neochan/inc/secrets.php**

If you use cloudflare you will need to add additional lines to nginx.conf

https://support.cloudflare.com/hc/en-us/articles/200170786-Restoring-original-visitor-IPs-Logging-visitor-IP-addresses-with-mod-cloudflare-

