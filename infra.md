## Package list



## Mysql

[mysqld]
max_allowed_packet = 512M



## Settings of PHP71 macos
```
	
brew update && brew tap homebrew/php
brew options php71
brew install php71 --with-thread-safety --with-phpdbg --with-debug --with-homebrew-curl --with-homebrew-libressl --with-homebrew-libxml2 --with-homebrew-libxslt --with-httpd24 --with-imap --with-pear --with-postgresql

brew install php71-lua php71-redis php71-apcu php71-apcu-bc php71-ssh2 php71-mcrypt php71-mecab  php71-event  php71-memcached php71-gearman php71-uuid php71-oauth  php71-opcache   php71-v8js php71-pcntl  php71-xdebug php71-igbinary  php71-yaml