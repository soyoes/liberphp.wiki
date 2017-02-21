edit vhost

```
<VirtualHost *:80>
    DocumentRoot "YOUR_PATH"
    ServerName app.dev
    RewriteEngine on
    #RewriteBase /
    RewriteRule  images/(.*)$ /webroot/images/$1  [L]
    RewriteRule  css/(.*)$ /webroot/css/$1    [L]
    RewriteRule  js/(.*)$ /webroot/js/$1    [L]
    RewriteRule  font/(.*)$ /webroot/font/$1    [L]
    RewriteRule  ^(.*)\.html$ /webroot/html/$1.htm    [L]
    RewriteRule !\.(svg|ttf|htc|ico|php|gif|png|jpg|jpeg|css|js|swf|html|htm|php)$ /index.php?url=%{REQUEST_URI}&__URL__=$1 [QSA,NE,L]
</VirtualHost>
```