## Kill broken built-in server process (On linux)
1. Find process which uses 8000 port: `lsof -i TCP:8000`
2. Kill found process using its PID: `kill <PID>`

## Regenerate trigers
```
    php app/console m:a:generate-triggers --env=local
````
## Hosts parameters
    `host.borrowers: l.mintos.lv
    host.investors: l.mintos.com`

##  Memcached problem on windows
* Open app/config/parameters.yml
* Add at the end of the file as parameter:

`aequasi_cache_default_type: file_system`

## Setup and run new Symfony application
* Open webserver root directory
* Open CMD console in opened directory
* Execute > php -r "readfile('http://symfony.com/installer');" > symfony
* Execute > php symfony
* Execute > php symfony new my_project_name
* Execute > cd my_project_name/
* Execute > php app/console server:run

[Reference](http://symfony.com/doc/current/book/installation.html#windows-systems)

## Setup virtual host
* Open webserver_directory/apache/conf/extra/httpd-vhosts.conf
* Add at the end of the file and save:

`<VirtualHost *:80>
    ServerName my_project_name.local
    DocumentRoot "E:\webserver\htdocs\my_project_name\web"
    DirectoryIndex app_dev.php
    <Directory "E:\webserver\htdocs\my_project_name\web">
        Options Indexes FollowSymLinks MultiViews
        AllowOverride All
        Order allow,deny
        Allow from all
        <IfModule mod_rewrite.c>
            RewriteEngine On
            RewriteCond %{REQUEST_FILENAME} !-f
            RewriteRule ^(.*)$ /app_dev.php [QSA,L]
        </IfModule>
    </Directory>
</VirtualHost>`

* Open as administrator c:/windows/system32/drivers/etc/hosts
* Add at the end of the file and save:
> 127.0.0.1 my_project_name.local
* Restart webserver
* Open at browser http://my_project_name.local/app/example

## Change application environment
* Open directory my_project_name/web
* Open .htaccess
* Edit and save line:

`RewriteRule .? %{ENV:BASE}/app.php [L]`

to

`RewriteRule .? %{ENV:BASE}/app_dev.php [L]`

## Run local Symfony2 server
* `php app/console server:run --env=local --router=app/config/router_local.php`