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
# ServerAuth API Functions


