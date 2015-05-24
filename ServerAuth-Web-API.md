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


# ServerAuth Web API Functions