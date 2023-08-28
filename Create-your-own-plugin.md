Works for Server Version 0.8.1

# Project requirements
### Project setup
- Output type: Class Library
- .NET Framework 4.7.2

### Project References:
- [Adammantium Multiplayer Mod](https://github.com/AdammantiumMultiplayer/AMP) (DLL file) 
- [AMP-Server](https://github.com/AdammantiumMultiplayer/Server/releases) (AMP_Server.exe)

# Available Base Types
## Plugin Starter Class **(required)**:
The `AMP_Plugin` Class will handle all Events coming from the server, if you want to use a event just create an override for the Event you want to use.
A Basic Class will look like this:
```FileLogger.cs
public class FileLogger : AMP_Plugin {
    public override string NAME    => "FileLogger";
    public override string AUTHOR  => "Adammantium";
    public override string VERSION => "1.0.0";

    public override void OnStart() {
        Log.Info("Im logging stuff to the console");
    }
}
```

#### AMP_Plugin Events:
```Events.cs
// Start and Stop of Plugin
OnStart()
OnStop()

// Player Events
OnPlayerJoin(ClientData client)
OnPlayerQuit(ClientData client)
OnPlayerKilled(PlayerNetworkData playerKilled, ClientData killer)
OnPlayerDamaged(ClientData player, float damage, ClientData damager)

// Item Events
OnItemSpawned(ItemNetworkData itemData, ClientData clientSpawned)
OnItemDespawned(ItemNetworkData itemData, ClientData clientDespawned)
OnItemOwnerChanged(ItemNetworkData itemData, ClientData oldOwner, ClientData newOwner)

// Creature Events
OnCreatureSpawned(CreatureNetworkData creatureData, ClientData clientSpawned)
OnCreatureDespawned(CreatureNetworkData creatureData, ClientData clientDespawned)
OnCreatureKilled(CreatureNetworkData creatureData, ClientData killer)
OnCreatureOwnerChanged(CreatureNetworkData creatureData, ClientData oldOwner, ClientData newOwner)
void OnCreatureDamaged(CreatureNetworkData player, float damage, ClientData damager)
```

## Command Handler
Adds server side console commands to your plugin.
Just create a class with `CommandHandler` as a Base Type and the Plugin-Loader will automatically handle it.
```CommandHandler.cs
internal class MyCoolCommand : CommandHandler {

    public override string[] ALIASES => new string[] { "cookies", "meep" }; // all the words that can trigger the command
    public override string   HELP    => "I like cookies."; // Hint what the command does

    public override string Process(string[] args) {
        // Your cool code here
        return "output";
    }
}
```

## Plugin Config
If you want to make a config file available for your plugin. Its very easy to do, just create a `PluginConfig` class and the server will handle the rest.
```PluginConfig.cs
internal class CookieConfig : PluginConfig {
    public string whatILike = "Cookies";
    public int howManyIWant = 100;
}
```
This will result in a json file inside the mods folder. It will have the name of your mod and look like this:
```cookieconfig.json
{
  "whatILike": "Cookies",
  "howManyIWant": 100
}
```
The file will automatically be generated when your plugin starts the first time, and will receive your assigned values as the default ones.
To access your config from the mod, you can use the function `GetConfig` that `AMP_Plugin` contains.
So just do this in your `OnStart` Method:
```Config.cs
private CookieConfig config;
public override void OnStart() {
    config = (CookieConfig) GetConfig();
}
```
