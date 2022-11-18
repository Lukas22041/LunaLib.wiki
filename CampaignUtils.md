Multiple utility classes that tend to fill gaps in the Vannila API. 
Many of their Functionalities are included in the [LunaExtensions](https://github.com/Lukas22041/LunaLib/wiki/LunaExtensions) for Kotlin

## FactionUtils
Adds multiple methods for getting easier access to Faction Data.

```Java
FactionUtils.getMarketsCopy("hegemony");
        
//Ability to get Specs, instead of just known IDs.
FactionUtils.getKnownShipSpecs("hegemony");
FactionUtils.getKnownWeaponSpecs("hegemony");
FactionUtils.getKnownHullmodSpecs("hegemony");
FactionUtils.getKnownFighterSpecs("hegemony");
```

## SectorUtils
Adds multiple methods for getting easier access to Sector Data.
```Java
SectorUtils.getFactionsWithMarkets();

SectorUtils.getPlanetsWithCondition(Conditions.RUINS_VAST);
SectorUtils.getPlanetsWithType("toxic");
SectorUtils.getCustomEntitiesWithType("comm_relay");

````

## SystemUtils
Adds multiple methods for getting easier access to System Data.
```Java
StarSystemAPI exampleSystem = Global.getSector().getStarSystem("ExampleSystem");

SystemUtils.getPlanetsWithCondition(exampleSystem, Conditions.RUINS_VAST);
SystemUtils.getPlanetsWithType(exampleSystem, "toxic");

SystemUtils.getCustomEntitiesWithType(exampleSystem, "comm_relay");
```
