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
id 		= "BIGINT NOT NULL AUTO_INCREMENT"
fb_id		= "BIGINT(16)"
fb_token	= "BINARY(32)"
name		= "CHAR(32)"
gender		= "ENUM('male','female')"
birth		= "INT(8)"
place		= "CHAR(64)"
tags 		= "VARCHAR(128)"
desc		= "TEXT"
data		= "TEXT"
regAt 		= "BIGINT(13)"
updAt 		= "BIGINT(13)"

[index]
fb_id	        = "unique"
name	        = "normal"
birth		= "normal"
place		= "normal"
```

