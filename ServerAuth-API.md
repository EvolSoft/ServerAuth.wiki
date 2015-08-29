# Table of Contents
- [Basic Tutorial](#basic-tutorial)
- [ServerAuth API Events](#serverauth-api-events)
- [ServerAuth API Constants](#serverauth-api-constants)
- [ServerAuth API Functions](#serverauth-api-functions)

# Basic Tutorial

*1. Define the plugin dependency in plugin.yml (you can check if ServerAuth is installed in different ways):*
```yaml
depend: [ServerAuth]
```
*2. Include ServerAuth API and ServerAuth Events in your php code:*
```php
//PocketMine Event Listener
use pocketmine\event\Listener;
//ServerAuth API
use ServerAuth\ServerAuth;
//ServerAuth Events
use ServerAuth\Events\ServerAuthRegisterEvent;
```
*3. Create the class:*
```php
class Example extends PluginBase implements Listener {
}
```
*4. Check if ServerAuth API is compatible (insert this code in onEnable() function)*
```php
if(ServerAuth::getAPI()->getAPIVersion() == "(used API version)"){
            //API compatible
            //Register Events
            $this->getServer()->getPluginManager()->registerEvents($this, $this);
        }else{
            //API not compatible
            $this->getPluginLoader()->disablePlugin($this);
        }
  }
```
*5. Handle a ServerAuth event (in this tutorial we will handle the ServerAuthRegisterEvent):*
```php
public function onRegister(ServerAuthRegisterEvent $event){
  $player = $event->getPlayer();
  $player->sendMessage("You are now registered, " . $player->getName());
}
```
*6. Call the API function:*
```php
ServerAuth::getAPI()->api_function();
```
# ServerAuth API Events

### ServerAuthAuthenticateEvent:

This event is handled when a player log into his account.

Event functions are:

###### Get Player:

```php
Player getPlayer()
```
**Description:**<br>
Get event player.<br>
**Return:**<br>
The event player

### ServerAuthDeauthenticateEvent:

This event is handled when a player log out from his account.

Event functions are:

###### Get Player:

```php
Player getPlayer()
```
**Description:**<br>
Get event player.<br>
**Return:**<br>
The event player

### ServerAuthPasswordChangeEvent:

This event is handled when a player changes his account password.

Event functions are:

###### Get Player:

```php
Player getPlayer()
```
**Description:**<br>
Get event player.<br>
**Return:**<br>
The event player

###### Get Password:

```php
string getPassword()
```
**Description:**<br>
Get the new password.<br>
**Return:**<br>
The new password

### ServerAuthRegisterEvent:

This event is handled when a player registers an account.

Event functions are:

###### Get Player:

```php
Player getPlayer()
```
**Description:**<br>
Get event player.<br>
**Return:**<br>
The event player

###### Get Password:

```php
string getPassword()
```
**Description:**<br>
Get password (it can be hashed or not).<br>
**Return:**<br>
The password

### ServerAuthUnregisterEvent:

This event is handled when a player unregisters his account.

Event functions are:

###### Get Player:

```php
Player getPlayer()
```
**Description:**<br>
Get event player.<br>
**Return:**<br>
The event player

# ServerAuth API constants

### ERR_USER_NOT_REGISTERED
**Description:**<br>
User not registered<br>
**Value:**<br>
0

### SUCCESS
**Description:**<br>
Success<br>
**Value:**<br>
1

### ERR_WRONG_PASSWORD
**Description:**<br>
Wrong password error<br>
**Value:**<br>
2

### ERR_USER_NOT_AUTHENTICATED
**Description:**<br>
User not authenticated error<br>
**Value:**<br>
3

### ERR_USER_ALREADY_AUTHENTICATED
**Description:**<br>
User already authenticated error<br>
**Value:**<br>
4

### ERR_USER_ALREADY_REGISTERED
**Description:**<br>
User already registered error<br>
**Value:**<br>
5

### ERR_PASSWORD_TOO_SHORT
**Description:**<br>
Password too short error<br>
**Value:**<br>
6

### ERR_PASSWORD_TOO_LONG
**Description:**<br>
Password too long error<br>
**Value:**<br>
7

### ERR_MAX_IP_REACHED
**Description:**<br>
Max number of same IPs reached error<br>
**Value:**<br>
8

### ERR_GENERIC
**Description:**<br>
A generic error<br>
**Value:**<br>
9

# ServerAuth API Functions

### Get Version:
```php
string getVersion()
```
**Description:**<br>
Get ServerAuth plugin version<br>
**Return:**<br>
plugin version

### Get API Version:
```php
string getAPIVersion()
```
**Description:**<br>
Get the ServerAuth API version.<br>
**Return:**<br>
plugin API version

### Get Database:
```php
mysqli|boolean getDatabase()
```
**Description:**<br>
Get ServerAuth MySQLi instance.<br>
**Return:**<br>
*mysqli* on success<br>
*false* on MySQL connection failure

### Get Database Configuration:
```php
array getDatabaseConfig()
```
**Description:**<br>
Get ServerAuth MySQL configuration array.<br>
**Return:**<br>
*array*

### Get Data Provider:
```php
boolean getDataProvider()
```
**Description:**<br>
Get ServerAuth data provider.<br>
**Return:**<br>
*true* if ServerAuth is using MySQL<br>
*false* if ServerAuth is using YAML config

### Check if register messages are enabled:
```php
boolean areRegisterMessagesEnabled()
```
**Description:**<br>
Check if register messages are enabled.<br>
**Return:**<br>
*boolean*

### Enable\Disable register messages:
```php
function enableRegisterMessages($bool)
```
**Description:**<br>
Enable\Disable register messages.<br>
**Parameters:**<br>
*$bool* true to enable them or false to disable them<br>

### Check if login messages are enabled:
```php
boolean areLoginMessagesEnabled()
```
**Description:**<br>
Check if login messages are enabled.<br>
**Return:**<br>
*boolean*

### Enable\Disable login messages:
```php
function enableLoginMessages($bool)
```
**Description:**<br>
Enable\Disable login messages.<br>
**Parameters:**<br>
*$bool* true to enable them or false to disable them<br>

### Get Player data
```php
array|int getPlayerData($player)
```
**Description:**<br>
Get player data.<br>
**Parameters:**<br>
*$player* The player name<br>
**Return:**<br>
The *array* of player data on *SUCCESS*, otherwise the current error<br>

### Get password hash:
```php
string getPasswordHash()
```
**Description:**<br>
Get password hash.<br>
**Return:**<br>
The password hash algorithm<br>

### Get language data:
```php
Config getLanguage($language)
```
**Description:**<br>
Get language data.<br>
**Parameters:**<br>
*$language* The language file name<br>
**Return:**<br>
A pocketmine\utils\Config instance containing language data<br>

### Get the ServerAuth language specified in config:
```php
Config getConfigLanguage()
```
**Description:**<br>
Get the ServerAuth language specified in config.<br>
**Return:**<br>
A pocketmine\utils\Config instance containing the current language data<br>

### Check if a player is registered:
```php
boolean|int isPlayerRegistered($player)
```
**Description:**<br>
Check if a player is registered.<br>
**Parameters:**<br>
*$player* The player name<br>
**Return:**<br>
*true* or *false* on *SUCCESS*, otherwise the current error<br>

### Check if a player is authenticated:
```php
boolean isPlayerAuthenticated(Player $player)
```
**Description:**<br>
Check if a player is authenticated.<br>
**Parameters:**<br>
*$player* The player instance<br>
**Return:**<br>
*boolean*<br>

### Register a player to ServerAuth:
```php
boolean|int registerPlayer(Player $player, $password)
```
**Description:**<br>
Register a player to ServerAuth.<br>
**Parameters:**<br>
*$player* The player instance<br>
*$password* The password<br>
**Return:**<br>
*true* on *SUCCESS*, otherwise the current error<br>

### Unregister a player:
```php
boolean|int unregisterPlayer(Player $player)
```
**Description:**<br>
Unregister a player.<br>
**Parameters:**<br>
*$player* The player instance<br>
**Return:**<br>
*true* or *false* on *SUCCESS* or *false* if the player is not registered, otherwise the current error<br>

### Authenticate a player:
```php
boolean|int authenticatePlayer(Player $player, $password, $hash = true)
```
**Description:**<br>
Authenticate a player.<br>
**Parameters:**<br>
*$player* The player instance<br>
*$password* The password<br>
*$hash* *true* to hash the password<br>
**Return:**<br>
*true* on *SUCCESS*, otherwise the current error<br>

### Deauthenticate a player:
```php
boolean|int deauthenticatePlayer(Player $player)
```
**Description:**<br>
Deauthenticate a player.<br>
**Parameters:**<br>
*$player* The player instance<br>
**Return:**<br>
*true* on *SUCCESS*, otherwise the current error<br>

### Change player password:
```php
int|boolean changePlayerPassword(Player $player, $new_password)
```
**Description:**<br>
Change player password.<br>
**Parameters:**<br>
*$player* The player instance<br>
*$new_password* The new password<br>
**Return:**<br>
*true* on *SUCCESS* or *false* if the player is not registered, otherwise the current status<br>