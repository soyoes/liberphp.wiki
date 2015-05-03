# Single table



# Multiple tables

Given that you have 2 tables posts, comments<br>
each post could has multiple comments.<br>
then u can design your schema like this way.<br>

### 1) in your ini file
* posts.ini
```ini
[general]
name = posts
...
[schema]
id 			= "BIGINT NOT NULL AUTO_INCREMENT"
text		= "char(255)"
[connect]
comments 	= "id=comments.pid" ; posts.id is linked to comments.pid
```

* comments.ini
```ini
[general]
name = comments
...
[schema]
id 			= "BIGINT NOT NULL AUTO_INCREMENT"
pid 		= "BIGINT"
text		= "char(255)"
...
```

### 2) in your controller or auto-RESTful call
* use in your controller
```PHP
$table = "posts";
//Example 1 : to find all columns of comments
db_find($table, [
    'fields' => 'id,text,comments'
]);

//Example 2 : to find specified columns of comments
db_find($table, [
    'fields' => 'id,text,comments{id,text}'
]);

//Example 3 : to find comments with additional conditions
db_find($table, [
    'fields' => 'id,text,comments{id,text}',
    'id' => 123, //this is post id
    'comments.text@?' => 'Good%', //this is query condition for comments.
]);

```