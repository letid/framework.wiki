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

letId: live
----------
a2ensite letId.conf

```xml
<VirtualHost *:80>
  ServerName lethil.me
  ServerAdmin khensolomon@lethil.me
  DocumentRoot /home/khensolomon/server/letId/public
  DocumentRoot /var/www/letId/public
  ServerAlias www.myordbok.com
  ServerAlias www.zaideih.com
  ServerAlias www.nahnuai.com
  ServerAlias zomi.today
  ServerAlias *.lethil.me
  <Directory /var/www/>
    Options Indexes FollowSymLinks
    # Options Indexes FollowSymLinks Includes ExecCGI
    AllowOverride All
    Require all granted
    # Allow from all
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
<VirtualHost *:80>
  ServerName www.lethil.me
  Redirect permanent / http://lethil.me/
</VirtualHost>
<VirtualHost *:80>
  ServerName myordbok.com
  Redirect permanent / http://www.myordbok.com/
</VirtualHost>
<VirtualHost *:80>
  ServerName zaideih.com
  Redirect permanent / http://www.zaideih.com/
</VirtualHost>
<VirtualHost *:80>
  ServerName nahnuai.com
  Redirect permanent / http://www.nahnuai.com/
</VirtualHost>
<VirtualHost *:80>
  ServerName www.zomi.today
  Redirect permanent / http://zomi.today/
</VirtualHost>

```






letid: Orginal(zotune)
--------
```xml
<VirtualHost *:80>
  #ServerName lethil.me
  ServerAdmin khensolomon@lethil.me
  DocumentRoot /var/www/html

  ErrorLog ${APACHE_LOG_DIR}/error.log
  CustomLog ${APACHE_LOG_DIR}/access.log combined
  <directory />
    <IfModule mod_rewrite.c>
        Options +FollowSymlinks -MultiViews
        RewriteEngine On
    </IfModule>
    <IfModule mod_rewrite.c>
      # Redirect Trailing Slashes If Not A Folder...
      #RewriteCond %{REQUEST_FILENAME} !-d
      #RewriteRule ^(.*)/$ /$1 [L,R=301]

      # Handle Front Controller...
      RewriteCond %{REQUEST_FILENAME} !-d
      RewriteCond %{REQUEST_FILENAME} !-f
      RewriteRule ^ index.php [L]

      # On live if (HTTP_HOST) not contain (www)
      #RewriteCond %{HTTP_HOST} !^www\. [NC]
      #RewriteCond %{HTTP_HOST} !\.([a-z-]+\.[a-z]{2,6})$ [NC]
      #RewriteRule ^ http://www.%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
      #RewriteRule ^([^\.]+)$ index.php [L]

      # Just enable one of (Basic Or Advance)

      # Basic
          #RewriteCond %{THE_REQUEST} ^GET\ /pro/
          #RewriteCond %{HTTP_HOST} ^(?:www\.)?(.+)$
          #RewriteRule ^pro/(.*)$ /project/%1/$1 [L]

      # Advance, based on Subdomain Name
          #RewriteCond %{THE_REQUEST} ^GET\ /pro
          #RewriteCond %{HTTP_HOST} !^www
          #RewriteCond %{HTTP_HOST} ^([^\.]+)\.([^\.]+)\.([^\.]+)$
          #RewriteRule ^pro/(.*)$ /var/www/html/project/%1/$1 [L]
          #RewriteCond %{HTTP_HOST} ^(?:www\.)?([^\.]+)\.([^\.]+)$
          #RewriteRule ^pro/(.*)$ /var/www/html/project/%1/$1 [L]
    </IfModule>
  </directory>
  <directory /pro/>
    <IfModule mod_rewrite.c>
      #RewriteCond %{HTTPS} !=on
      #RewriteCond %{HTTP_HOST} ^www\.(.+)$ [NC]
      #RewriteRule ^ http://%1%{REQUEST_URI} [R=301,L]

      #RewriteCond %{THE_REQUEST} ^GET\ /pro/
      RewriteCond %{HTTP_HOST} !^www
      RewriteCond %{HTTP_HOST} ^([^\.]+)\.([^\.]+)\.([^\.]+)$
      RewriteRule ^pro/(.*)$ /project/%1%/$1 [L]
    </IfModule>
  </directory>
</VirtualHost>

<VirtualHost *:80>
  ServerName myordbok.com
  Redirect permanent / http://www.myordbok.com/
</VirtualHost>
<VirtualHost *:80>
  ServerName zaideih.com
  Redirect permanent / http://www.zaideih.com/
</VirtualHost>
<VirtualHost *:80>
  ServerName nahnuai.com
  Redirect permanent / http://www.nahnuai.com/
</VirtualHost>

<VirtualHost *:80>
  ServerName www.zomi.today
  Redirect permanent / http://zomi.today/
</VirtualHost>


<VirtualHost *:80>
  ServerName zaideih.local
  ServerAdmin khensolomon@lethil.me
  DocumentRoot /home/khensolomon/server/zaideih

  <Directory /home/khensolomon/server/zaideih/>
    Options Indexes FollowSymLinks
    # Options Indexes FollowSymLinks Includes ExecCGI
    AllowOverride All
    Require all granted
    # Allow from all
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

  <directory /pro/>
    <IfModule mod_rewrite.c>
      RewriteCond %{HTTP_HOST} !^www
      RewriteCond %{HTTP_HOST} ^([^\.]+)\.([^\.]+)\.([^\.]+)$
      RewriteRule ^pro/(.*)$ /project/%1%/$1 [L]
    </IfModule>
  </directory>
  ErrorLog ${APACHE_LOG_DIR}/error.log
  CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>

<VirtualHost *:80>
  ServerName zaideih.com
  ServerAdmin khensolomon@lethil.me
  ServerAlias www.zaideih.com
  DocumentRoot /var/www/zaideih

  <Directory />
    # Options Indexes FollowSymLinks
    Options Indexes FollowSymLinks Includes ExecCGI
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

  <directory /pro/>
    <IfModule mod_rewrite.c>
      RewriteCond %{HTTP_HOST} !^www
      RewriteCond %{HTTP_HOST} ^([^\.]+)\.([^\.]+)\.([^\.]+)$
      RewriteRule ^pro/(.*)$ /project/%1%/$1 [L]
    </IfModule>
  </directory>
  ErrorLog ${APACHE_LOG_DIR}/error.log
  CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
<VirtualHost *:80>
  ServerName zaideih.com
  Redirect permanent / http://www.zaideih.com/
</VirtualHost>
```





