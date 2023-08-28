Works for Server Version 0.8.1

## Project requirements
### Project setup
- Output type: Class Library
- .NET Framework 4.7.2

### Project References:
- [Adammantium Multiplayer Mod](https://github.com/AdammantiumMultiplayer/AMP) (DLL file) 
- [AMP-Server](https://github.com/AdammantiumMultiplayer/Server/releases) (AMP_Server.exe)

## Required Class
### Plugin Starter Class:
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