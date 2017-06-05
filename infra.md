## Package list



## Mysql

[mysqld]
max_allowed_packet = 512M



## Settings of PHP71 macos
```
	
brew update && brew tap homebrew/php
brew options php71

brew install php71  --with-debug --with-homebrew-curl --with-homebrew-libxml2 --with-homebrew-libxslt --with-httpd22 --with-pear --with-phpdbg --build-from-source


brew install php71-igbinary --build-from-source
brew reinstall php71-apcu php71-apcu-bc --build-from-source
brew install php71-intl --build-from-source
brew install php71-opcache --build-from-source
brew install php71-memcached php71-pdo-dblib --build-from-source
brew install php71-uuid php71-yaml php71-mecab php71-v8js php71-event  --build-from-source