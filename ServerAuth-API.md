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
*mysqli* on success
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

### Enable\Disable login messages:
```php
function areRegisterMessagesEnabled()
```
**Description:**<br>
Check if register messages are enabled.<br>
**Return:**<br>
*boolean*

### Check if login messages are enabled:
```php
boolean areLoginMessagesEnabled()
```
**Description:**<br>
Check if login messages are enabled.<br>
**Return:**<br>
*boolean*

