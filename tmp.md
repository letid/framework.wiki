



cd app
wget https://github.com/letid/myordbok/archive/master.tar.gz
nano myordbok/environment.ini

tar -xzvf master.tar.gz

php composer require google/apiclient
php composer.phar update

rsync -avP app/myordbok-master/ app/myordbok




Remove

$ sudo rm -rf /var/www/backup/lethil-master/.git /var/www/backup/lethil-master/assets

Syncing

$ rsync -avP /var/www/backup/lethil-master/ /var/www/tearsgospel/wp-content/themes/lethil




git clone git@github.com:letid/zaideih.git
git clone https://github.com/letid/zaideih.git

tar -zcvf zaideih.tar.gz zaideih/*

wget https://github.com/letid/zaideih/archive/master.tar.gz


"preferred-install": "dist"

tar -xzvf zaideih.tar.gz
tar -xzvf master.tar.gz test




rsync -avzh zaideih-master/* zaideih/


ssh-rsa zomi.developer google-ssh {"userName":"khensolomon","expireOn":"12/12/2018"}

104.197.99.235

ssh://khensolomon@104.197.99.235


10.240.0.2

< Server/test/users.sql
< Server/test/users_desc.sql
< Server/test/visits.sql

# Import Table
mysql -u root -p -D myordbok < users.sql
mysql -u root -p -D myordbok < users_desc.sql
mysql -u root -p -D myordbok < visits.sql
mysql -u root -p -D myordbok < myordbok.sql

ssh -i ~/.ssh/zomi.developer khensolomon@10.240.0.2

ssh khensolomon@10.240.0.2

zip -r zotune.zip html
tar -zcvf zotune.tar.gz html

ssh -i ~/.ssh/zomi.developer khensolomon@104.197.99.235
ssh -i ~/.ssh/zomi.developer khensolomon@104.197.99.235
ssh -i ~/.ssh/zomi.developer khensolomon@104.197.99.235

ssh -A khensolomon@104.197.99.235
ssh -A khensolomon@104.197.99.235

sftp -o IdentityFile ~/.ssh/zomi.developer khensolomon@104.197.99.235

echo "IdentityFile ~/.ssh/zomi.developer" >> ~/.ssh/config


sftp -o IdentityFile ~/.ssh/zomi.developer khensolomon@104.197.99.235


mkdir /path/to/mount
gcsfuse storage.lethil.me /var/www/storage
gcsfuse storage.lethil.me storage


35.225.103.27
35.225.79.37

sudo apt-get update

sudo apt-get install krita
gcsfuse myBucket ~/path/to/mount
fusermount -u /var/www/storage
sudo umount /var/www/storage


sudo chown -R $USER:www-data storage
sudo chown -R $USER:www-data media
sudo chown -R www-data:www-data media
sudo chown -R www-data:www-data storage/
sudo chmod -R 777 storage


gcsfuse -o allow_other -file-mode=777 -dir-mode=777 storage.lethil.me /var/www/storage


storage.lethil.me /var/www/storage gcsfuse rw,allow_other,file_mode=777,dir_mode=777
Uninstall:

You can purge the PPA, which also downgrade Krita to its stock version in your Ubuntu release, via command:

sudo apt-get install ppa-purge && sudo ppa-purge ppa:kritalime/ppa


CREATE USER 'lethil'@'%' IDENTIFIED BY 'remote2SQL;

SET PASSWORD FOR 'root'@'localhost' = PASSWORD('search');

GRANT ALL PRIVILEGES ON *.* TO 'lethil'@'%' IDENTIFIED BY 'remote2SQL';

mysql -u root -p -h localhost

update user set authentication_string=password('search'), plugin='mysql_native_password' where user='root';
update user set authentication_string=password('remote2SQL'), plugin='mysql_native_password' where user='lethil';

sudo /etc/init.d/mysql stop
sudo /etc/init.d/mariadb stop

sudo service mysql stop
sudo service mysql mariadb
sudo mysqld_safe --skip-grant-tables &
mysql -u root

mysql> use mysql;
mysql> update user set password=PASSWORD("NewPasswd") where User='root';
mysql> update user set authentication_string=password('search'), plugin='mysql_native_password' where user='root';
mysql> flush privileges;
mysql> quit

sudo service mysql stop
sudo service mysql start
mysql -u root -p

SELECT User, Host, Password FROM mysql.user;
SELECT User, Host, Password, Plugin FROM mysql.user;

SCP
----
storage.zotune.com
storage.lethil.me
scp  khensolomon@104.197.99.235:/var/www/zotune.tar.gz Temp/
scp -r khensolomon@104.197.99.235:/var/www/storage/MUSIC/* /var/www/storage/music/


sudo scp /var/www/storage/MUSIC/* khensolomon@104.197.99.235:/var/www/storage/music/

scp khensolomon@104.197.99.235:/var/www/storage/test/* test/
rsync -avzh khensolomon@104.197.99.235:/var/www/storage/test/* test/
rsync -avzh khensolomon@104.197.99.235:/var/www/storage/MUSIC/* music/
rsync -avzh khensolomon@104.197.99.235:/var/www/storage/MUSIC/ZOLA/* /var/www/storage/music/ZOLA/
scp -r khensolomon@104.197.99.235:/var/www/storage/MUSIC/* music/


rsync -avzh  media/* khensolomon@35.225.79.37:/var/www/storage/media/

rsync -avzh  storage/media/* media/






$ sudo chown -R $USER:$USER storage


gsutil -m cp -r /var/www/storage/MUSIC/test/* gs://storage.lethil.me/music/test/


ALTER USER 'root'@'localhost' IDENTIFIED BY 'search';

UPDATE mysql.user SET authentication_string = PASSWORD('search') WHERE User = 'root' AND Host = 'localhost';


update user set password=PASSWORD("search") where User='root';



nano /etc/mysql/my.cnf
nano /etc/mysql/my.cnf

sudo mysqld_safe --skip-grant-tables & mysql -u root
wget https://github.com/letid/letId/archive/master.zip
wget https://github.com/letid/letId/archive/master.tar.gz
wget https://github.com/letid/myordbok/archive/master.tar.gz
unzip master.zip


rsync -avP myordbok-master/ myordbok

php composer require google/auth
in_array("php -r '", apache_get_modules());

php -r 'in_array('mod_rewrite', apache_get_modules());';
unzip -a master.zip

gunzip -c master.tar.gz | tar xopf -


rsync -avP myordbok-master/ khensolomonlethil@192.168.1.173:~/khensolomon/Server/app/myordbok/
rsync -avP myordbok-master/ khensolomonlethil@192.168.1.173:~/Server/app/myordbok/
Download

    $ wget https://github.com/khensolomon/tearsgospel/archive/master.zip
    $ wget https://github.com/khensolomon/tearsgospel/archive/master.tar.gz
    $ wget https://github.com/khensolomon/tungzang/archive/master.tar.gz
    $ curl -O https://github.com/letid/myordbok/archive/master.tar.gz
    $ curl -O https://github.com/letid/myordbok/archive/master.zip

Extract

    $ unzip master.zip
    $ tar -xzvf master.tar.gz
    tar -zcvf master.tar.gz

Remove

    $ sudo rm -rf /var/www/backup/lethil-master/.git /var/www/backup/lethil-master/assets

Syncing

    $ rsync -avP /var/www/backup/lethil-master/ /var/www/tearsgospel/wp-content/themes/lethil

    $ rsync -avP /var/www/backup/lethil-master/ /var/www/tearsgospel/wp-content/themes/tearsgospel

    $ rsync -avP /var/www/backup/tungzang-master/ /var/www/tungzangglobal/wp-content/themes/tungzang


    sudo add-apt-repository ppa:ondrej/apache2
    sudo add-apt-repository ppa:ondrej/php
    sudo apt-get install php7.1


