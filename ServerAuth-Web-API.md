# Table of Contents
- [Basic Tutorial](#basic-tutorial)
- [ServerAuth Web API Constants](#serverauth-web-api-constants)
- [ServerAuth Web API Functions](#serverauth-web-api-functions)

# Basic Tutorial
**In this tutorial you will check if a ServerAuth account exists**

*1. Create example.php file in your Web Server directory*<br>
*2. Add ServerAuthWebAPI.php file in the same directory*<br>
*3. Now add this code in example.php*
```php
<?php
//Include ServerAuth Web API
include 'ServerAuthWebAPI.php';
//Player to check
$player = "Steve";
//Initialize a ServerAuthWebAPI instance (put your ServerAuth MySQL data)
$api = new ServerAuthWebAPI("host", 3306, "username", "password", "serverauth", "srvauth_");
var_dump($api->isPlayerRegistered($player));
?>
```

# ServerAuth Web API Constants

### SUCCESS
**Description:**<br>
Success<br>
**Value:**<br>
1

### ERR_OUTDATED_WEBAPI
**Description:**<br>
Outdated ServerAuthWebAPI error<br>
**Value:**<br>
2

### ERR_OUTDATED_PLUGIN
**Description:**<br>
Outdated ServerAuth plugin error<br>
**Value:**<br>
3

### ERR_MYSQL
**Description:**<br>
MySQL error<br>
**Value:**<br>
4

# ServerAuth Web API Functions

### ServerAuth Web API construct:
```php
function __construct($host, $port, $username, $password, $database, $table_prefix)
```
**Parameters:**<br>
*$host* MySQL database host<br>
*$port* MySQL database port (default 3306)<br>
*$username* MySQL database username<br>
*$password* MySQL database password<br>
*$database* MySQL ServerAuth database<br>
*$table_prefix* ServerAuth MySQL database table prefix<br>
**Description:**<br>
Initialize a new ServerAuth Web API instance<br>

### Get Status:
```php
int getStatus()
```
**Description:**<br>
Initialize a new ServerAuth Web API instance<br>
**Return:**<br>
*int* SUCCESS, ERR_OUTDATED_WEBAPI, ERR_OUTDATED_PLUGIN or ERR_MYSQL<br>