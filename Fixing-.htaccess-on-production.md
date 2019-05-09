In a production environment, a .htaccess file is necessary for the application to handle page routing (amongst other things). Basically need to rewrite how it get's files, routes, and the "base" via RewriteBase. Also makes sure that the base of the application is handled through index.php

The full version I normally use is this:

`RewriteEngine On`

`#### Some hosts may require you to use theRewriteBasedirective. #### If you need to use theRewriteBasedirective, it should be the #### absolute physical path to the directory that contains this htaccess file`

`RewriteBase /`

`RewriteCond %{REQUEST_FILENAME} -s [OR]`

`RewriteCond %{REQUEST_FILENAME} -l [OR]`

`RewriteCond %{REQUEST_FILENAME} -d`

`RewriteRule ^.*$ - [NC,L]`

`RewriteCond %{REQUEST_URI}:: ^(/.+)(.+)::\2$`

`RewriteRule ^(.*) - [E=BASE:%1]`

`RewriteRule ^(.*)$ %{ENV:BASE}index.php [NC,L]`
