Virtual host
============


```shell
# PATH:  /etc/apache2/
# enable site
a2ensite default.conf
# disable site
a2dissite default.conf

a2dissite 000-default.conf
```
Default: /etc/apache2/site-available/default.conf
------------
```xml
<VirtualHost *:80>
  ServerName localhost
  ServerAdmin webmaster@localhost
  DocumentRoot /home/khensolomon/server
  <Directory /home/khensolomon/server/>
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
  </Directory>
  ErrorLog ${APACHE_LOG_DIR}/error.log
  CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

letId: /etc/apache2/site-available/letId.conf
----------
```xml
<VirtualHost *:80>
  ServerName lethil.local
  DocumentRoot /home/khensolomon/server/letId/public
  ServerAlias myordbok.local
  ServerAlias *.lethil.local
  <Directory /home/khensolomon/server/letId/>
    Options Indexes FollowSymLinks
    <!-- Options Indexes FollowSymLinks Includes ExecCGI -->
    AllowOverride All
    Require all granted
    Allow from all

    <IfModule mod_rewrite.c>
      <IfModule mod_negotiation.c>
          Options Indexes MultiViews FollowSymLinks
      </IfModule>
      RewriteEngine On
      RewriteBase /
      RewriteRule ^index\.php$ - [L]
      RewriteCond %{REQUEST_FILENAME} !-f
      RewriteCond %{REQUEST_FILENAME} !-d
      RewriteRule . /index.php [L]
    </IfModule>
  </Directory>
  ErrorLog ${APACHE_LOG_DIR}/error.log
  CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

```xml
<VirtualHost *:80>
  ServerName www.virtualhost1.com
  ServerAdmin webmaster@virtualhost1.com
  DocumentRoot /var/www/html/virtualhost1.com
  ErrorLog /var/log/apache2/virtual.host.error.log
  CustomLog /var/log/apache2/virtual.host.access.log combined
  LogLevel warn
</VirtualHost>
```


