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
**Description:**<br>
Initialize a new ServerAuth Web API instance<br>
**Parameters:**<br>
*$host* MySQL database host<br>
*$port* MySQL database port (default 3306)<br>
*$username* MySQL database username<br>
*$password* MySQL database password<br>
*$database* MySQL ServerAuth database<br>
*$table_prefix* ServerAuth MySQL database table prefix<br>

### Get Status:
```php
int getStatus()
```
**Description:**<br>
Initialize a new ServerAuth Web API instance.<br>
**Return:**<br>
*SUCCESS*, *ERR_OUTDATED_WEBAPI*, *ERR_OUTDATED_PLUGIN* or *ERR_MYSQL*<br>

### Get ServerAuth plugin version:
```php
string|int getVersion()
```
**Description:**<br>
Get ServerAuth plugin version.<br>
**Return:**<br>
The current version *string* on *SUCCESS*, otherwise the current status<br>

### Get ServerAuth plugin API version:
```php
string|int getAPIVersion()
```
**Description:**<br>
Get ServerAuth plugin version.<br>
**Return:**<br>
The current API version *string* on *SUCCESS*, otherwise the current status<br>

### Get ServerAuthWebAPI API version:
```php
string getWebAPIVersion()
```
**Description:**<br>
Get ServerAuthWebAPI version<br>
**Return:**<br>
The current ServerAuthWebAPI version *string*.<br>

### Get ServerAuth Password Hash:
```php
string getPasswordHash()
```
**Description:**<br>
Get ServerAuth Password Hash.<br>
**Return:**<br>
*string*<br>

### Get MySQL host:
```php
string getHost()
```
**Description:**<br>
Get MySQL host.<br>
**Return:**<br>
*string*<br>

### Get MySQL port:
```php
int getPort()
```
**Description:**<br>
Get MySQL port.<br>
**Return:**<br>
*int*<br>

### Get MySQL username:
```php
string getUsername()
```
**Description:**<br>
Get MySQL username.<br>
**Return:**<br>
*string*<br>

### Get MySQL password:
```php
string getPassword()
```
**Description:**<br>
Get MySQL password.<br>
**Return:**<br>
*string*<br>

### Get MySQL ServerAuth database name:
```php
string getDatabaseName()
```
**Description:**<br>
Get MySQL ServerAuth database name.<br>
**Return:**<br>
*string*<br>

### Get MySQL ServerAuth table prefix:
```php
string getTablePrefix()
```
**Description:**<br>
Get MySQL ServerAuth table prefix<br>
**Return:**<br>
*string*<br>

### Get Database:
```php
mysqli|boolean getDatabase()
```
**Description:**<br>
Get ServerAuth MySQLi instance.<br>
**Return:**<br>
*mysqli* on success<br>
*false* on MySQL connection failure

### Check if a player is registered to ServerAuth:
```php
boolean|int isPlayerRegistered($player)
```
**Description:**<br>
Check if a player is registered to ServerAuth.<br>
**Parameters:**<br>
*$player* the player name<br>
**Return:**<br>
*true* or *false* on *SUCCESS*, otherwise the current status

### Get player data:
```php
array|int getPlayerData($player)
```
**Description:**<br>
Get player data.<br>
**Parameters:**<br>
*$player* the player name<br>
**Return:**<br>
The *array* of player data on *SUCCESS*, otherwise the current status

### Register a player to ServerAuth:
```php
int|boolean registerPlayer($player, $password, $ip, $firstlogin, $lastlogin)
```
**Description:**<br>
Register a player to ServerAuth.<br>
**Parameters:**<br>
*$player* The player name
*$password* The player password
*$ip* The player IP
*$firstlogin* (UNIX timestamp) The player first login
*$lastlogin* (UNIX timestamp) The player last login
**Return:**<br>
*true* on *SUCCESS* or *false* if the player is already registered, otherwise the current status

### Unregister a player:
```php
int|boolean unregisterPlayer($player)
```
**Description:**<br>
Unregister a player from ServerAuth.<br>
**Parameters:**<br>
*$player* the player name<br>
**Return:**<br>
*true* on *SUCCESS* or *false* if the player is not registered, otherwise the current status

### Change player password:
```php
int|boolean changePlayerPassword($player, $new_password)
```
**Description:**<br>
Change player password.<br>
**Parameters:**<br>
*$player* the player name<br>
*$new_password* the new password<br>
**Return:**<br>
*true* on *SUCCESS* or *false* if the player is not registered, otherwise the current status