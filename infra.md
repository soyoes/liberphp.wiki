## Package list



## Mysql

[mysqld]
max_allowed_packet = 512M

## MacOS with 56
https://php-osx.liip.ch/

## Settings of PHP54 linux
```

#!/bin/sh
cd /tmp/
mkdir php54
cd php54

#yum install libc-client
#yum install libicu
#yum install gcc libevent  #php-event only

wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-bcmath-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-cli-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-common-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-devel-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-fpm-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-gd-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-imap-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-intl-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-mbstring-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-mcrypt-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-mysqlnd-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-pdo-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-pear-1.9.5-2.ius.centos6.noarch.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-pecl-apc-3.1.13-2.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-pecl-geoip-1.0.8-3.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-pecl-memcached-2.2.0-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-pecl-redis-2.2.7-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-pecl-xdebug-2.3.3-1.ius.centos6.x86_64.rpm
#wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-pgsql-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-process-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-xml-5.4.45-1.ius.centos6.x86_64.rpm
wget http://mirror.team-cymru.org/ius/archive/CentOS/6/x86_64/php54-xmlrpc-5.4.45-1.ius.centos6.x86_64.rpm    
rpm -Uvh *.rpm


```