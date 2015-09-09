## Diffrent engine in MySQL & Memcached performance

### INSERT & SELECT Result

DB | INSERT(10000 times) | SELECT(10000 times)
----|----|----
InnoDB | 0m1.296s | 0m0.567s
MyIsam | 0m0.201s | 0m0.545s
Memory | 0m0.094s | 0m0.507s
Memcache | 0m0.707s | 0m0.490s


## Test environment
### TEST TABLE
```sql
-- MySQL dump 10.13  Distrib 5.6.22, for osx10.10 (x86_64)
--
-- Host: localhost    Database: kvs
-- ------------------------------------------------------
-- Server version	5.6.22

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8 */;
/*!40103 SET @OLD_TIME_ZONE=@@TIME_ZONE */;
/*!40103 SET TIME_ZONE='+00:00' */;
/*!40014 SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0 */;
/*!40014 SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0 */;
/*!40101 SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='NO_AUTO_VALUE_ON_ZERO' */;
/*!40111 SET @OLD_SQL_NOTES=@@SQL_NOTES, SQL_NOTES=0 */;

--
-- Table structure for table `kvs_innodb`
--

DROP TABLE IF EXISTS `kvs_innodb`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `kvs_innodb` (
  `key` bigint(20) NOT NULL AUTO_INCREMENT,
  `value` varchar(512) DEFAULT NULL,
  PRIMARY KEY (`key`)
) ENGINE=InnoDB AUTO_INCREMENT=10001 DEFAULT CHARSET=utf8;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `kvs_mem`
--

DROP TABLE IF EXISTS `kvs_mem`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `kvs_mem` (
  `key` bigint(20) NOT NULL AUTO_INCREMENT,
  `value` char(40) DEFAULT NULL,
  PRIMARY KEY (`key`) USING HASH
) ENGINE=MEMORY AUTO_INCREMENT=50001 DEFAULT CHARSET=utf8;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `kvs_myisam`
--

DROP TABLE IF EXISTS `kvs_myisam`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `kvs_myisam` (
  `key` bigint(20) NOT NULL AUTO_INCREMENT,
  `value` varchar(512) DEFAULT NULL,
  PRIMARY KEY (`key`)
) ENGINE=MyISAM AUTO_INCREMENT=10001 DEFAULT CHARSET=utf8;
/*!40101 SET character_set_client = @saved_cs_client */;
/*!40103 SET TIME_ZONE=@OLD_TIME_ZONE */;

/*!40101 SET SQL_MODE=@OLD_SQL_MODE */;
/*!40014 SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS */;
/*!40014 SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS */;
/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
/*!40111 SET SQL_NOTES=@OLD_SQL_NOTES */;

-- Dump completed on 2015-09-09 11:29:06

```


### Test scripts

#### INSERT
**kvs_innodb.sql**
```sql
DELIMITER $$
drop procedure if exists dummyData1 $$
CREATE PROCEDURE dummyData1()
      BEGIN
declare i integer;
set i=0;
while i <10000 do
begin
	insert kvs_innodb(`value`) value(uuid());
	SET i=i+1;
end;
end while;

    END$$

DELIMITER ;

call dummyData1();
```

**kvs_myisam.sql**
```sql
DELIMITER $$
drop procedure if exists dummyData2 $$
CREATE PROCEDURE dummyData2()
      BEGIN
declare i integer;
set i=0;
while i <10000 do
begin
	insert kvs_myisam(`value`) value(uuid());
	SET i=i+1;
end;
end while;

    END$$

DELIMITER ;

call dummyData2();
```

**kvs_memory.sql**
```
DELIMITER $$
drop procedure if exists dummyData3 $$
CREATE PROCEDURE dummyData3()
      BEGIN
declare i integer;
set i=0;
while i <10000 do
begin
	insert kvs_mem(`value`) value(uuid());
	SET i=i+1;
end;
end while;

    END$$

DELIMITER ;

call dummyData3();
```

**kvs_memcached_set.php**
```php
<?php
    $mem  = new Memcached();

    $mem->addServer('127.0.0.1',11211);

    for ($i = 1; $i <= 10000; $i++) {
        $mem->set("$i",uniqid(),3600);
    }
?>
```

#### SELECT

```Bash
InnoDB
$ time ((for i in $(seq 1 10000); do echo "select * from kvs_innodb where \`key\`= 123; "; done) | mysql -u kvs -pkvs kvs > /dev/null )
MyIsam
$ time ((for i in $(seq 1 10000); do echo "select * from kvs_myisam where \`key\`= 123; "; done) | mysql -u kvs -pkvs kvs > /dev/null )
Memory
$ time ((for i in $(seq 1 10000); do echo "select * from kvs_mem where \`key\`= 123; "; done) | mysql -u kvs -pkvs kvs > /dev/null )
```

**kvs_memcached_get.php**
```php
<?php
    $mem  = new Memcached();
    $mem->addServer('127.0.0.1',11211);
    for ($i = 1; $i <= 10000; $i++) {
    	$mem->get("123");
    }
?>
```