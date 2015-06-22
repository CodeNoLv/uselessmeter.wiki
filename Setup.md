# Setup and run new Symfony application

1. Open webserver root directory

2. Open CMD console

3. Execute > php -r "readfile('http://symfony.com/installer');" > symfony

4. Execute > php symfony

5. Execute > php symfony new my_project_name

6. Execute > cd my_project_name/

7. Execute > php app/console server:run

# Setup virtual host
1. Open webserver_directory/apache/conf/extra/httpd-vhosts.conf

2. Add at the end of the file and save:

> <VirtualHost *:80>
>     ServerName my_project_name.local
>     DocumentRoot "E:\webserver\htdocs\my_project_name\web"
>     DirectoryIndex app_dev.php
>     <Directory E:\webserver\htdocs\my_project_name\web">
>         Options Indexes FollowSymLinks MultiViews
>         AllowOverride All
>         Order allow,deny
>         Allow from all
>         <IfModule mod_rewrite.c>
>             RewriteEngine On
>             RewriteCond %{REQUEST_FILENAME} !-f
>             RewriteRule ^(.*)$ /app_dev.php [QSA,L]
>         </IfModule>
>     </Directory>
> </VirtualHost>

3. Open as administrator c:/windows/system32/drivers/etc/hosts

4. Add at the end of the file and save:

> 127.0.0.1 uselessmeter.local

5. Restart webserver
