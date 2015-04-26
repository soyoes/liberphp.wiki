### Path
All tables' schema files are under 
```
$YOUR_PROJ/conf/schemas/$TABLE_NAME.ini
```

### Syntax & Examples
```ini
[general]
;the table name
name = users  
;PK name of this table
pk = id
;HTTP methods support of auto RESTful
restful = "get,post"
;Access permission of each auth group
permission = F

[schema]
id 	        = "BIGINT NOT NULL AUTO_INCREMENT"
;facebook id, specify the length of 16
fb_id		= "BIGINT UNSIGNED"
;facebook token, since we don't care about the charset we use binary instead.
fb_token	= "BINARY(32)"
;username
name		= "CHAR(32)"
;user's gender, since there are only 2 types, we use enum instead of char()
gender		= "ENUM('male','female','mm','ff','other')"
birth		= "INT(8)"
place		= "CHAR(64)"
tags 		= "VARCHAR(128)"
desc		= "TEXT"
data		= "TEXT"
regAt 		= "BIGINT(13)"
updAt 		= "BIGINT(13)"

[index]
;create a unique index on facebook id
fb_id	    = "unique"
;create a normal index on name
name	    = "normal"
birth		= "normal"
place		= "normal"
```

### Datatypes (Tips of MYSQL)
* use char instead of varchar to improve the performance.
  * index on char will improve the query speed to about 20% .
  * to change varchar to char
  ```sql
  ALTER TABLE tblname ROW_FORMAT=FIXED;
  ```
* use binary/blob/mediumblob to save binary data, such as key,secret,base64
  ```sql
  /*these are equivalent.*/
  CHAR(10) CHARACTER SET binary
  =BINARY(10)
  VARCHAR(10) CHARACTER SET binary
  =VARBINARY(10)
  TEXT CHARACTER SET binary
  =BLOB
  MEDIUMTEXT CHARACTER SET binary
  =MEDIUMBLOB
  ```
* use enum to save data with limited value options.
  ```ini
  gender = "enum('male','female')"
  ``` 
* use analyse function to check exists tables.
  ```sql
  SELECT * FROM tblname PROCEDURE ANALYSE();
  /*this will show recommended data types for your table*/
  ```
