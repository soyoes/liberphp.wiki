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

