### PHP Read-write splitting

* remove the php-mysql driver 
``` Bash
# yum remove php-mysql
```
* install the php-pecl-mysqlnd-ms
``` Bash
# yum install php-pecl-mysqlnd-ms
```
**This command will be install the php-mysqlnd driver**
* setting php-mysqlnd-ms 
``` Bash
1. Add the value to /etc/php.d/mysqlnd_ms.ini 
; Enable mysqlnd_ms plugin
mysqlnd_ms.enable = 1
; Plugin specific configuration file
mysqlnd_ms.config_file = ${WebDocumentRoot}/conf/mysqlnd_ms.conf

2. Create the configurationg file with json content
ex,
{
    "xxx_Product": {
        "master": {
            "master_0": {
                "host": "192.168.0.11",
                "port": "3306"
            }
        },
        "slave": {
            "slave_0": {
                "host": "192.168.0.100",
                "port": "3306"
            },
            "slave_1": {
                "host": "192.168.1.111",
                "port": "3306"
            }
        },
        "master_on_write": 1,
        "failover": {"strategy": "loop_before_master" },
        "server_charset" : "utf8",
        "filters": [
            "random"
        ]
    }
}
master_on_write: split to write/read 
loop_before_master: when slave connectiong is failover, connection all of the other slave server before connect to master server
filters: random, roundrobin, server's weight
```
_**The section naming rule: APP-NAME_Const:$mode like xxx_Product or xxx_Developing**_

