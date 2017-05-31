## Package list



## Mysql

[mysqld]
max_allowed_packet = 512M



## Settings of PHP71 macos
```
	
brew update && brew tap homebrew/php
brew options php71
brew install php71 --with-thread-safety --with-phpdbg --with-debug --with-homebrew-curl --with-homebrew-libressl --with-homebrew-libxml2 --with-homebrew-libxslt --with-httpd24 --with-imap --with-pear --with-postgresql
