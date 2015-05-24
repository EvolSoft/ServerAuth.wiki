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
