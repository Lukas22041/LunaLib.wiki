A Collection of Utility methods that fill gaps within the Vannila API.  
If you use Kotlin, many of those are integrated within Extension functions, check [this part of the wiki for information on that.](https://github.com/Lukas22041/LunaLib/wiki/LunaExtensions)

## FactionUtils

Adds several Utility methods related to Factions.

```Java
import lunalib.lunaUtil.LunaUtils;

public class Example
{
    public void exampleMethod()
    {
        //Gets all Markets that the Faction owns
        LunaUtils.FactionUtils.getMarketsCopy("factionID");
        
        //Gets the Known Specs of the Faction.
        //The vannila implementation (faction.getKnownShips()) only provides the IDs.
        LunaUtils.FactionUtils.getKnownShipSpecs("factionID");
        LunaUtils.FactionUtils.getKnownWeaponSpecs("factionID");
        LunaUtils.FactionUtils.getKnownHullmodSpecs("factionID");
        LunaUtils.FactionUtils.getKnownFighterSpecs("factionID");
    }
}
```

## EntityUtils

Adds several methods related to finding Entities in the sector.

```Java
import com.fs.starfarer.api.impl.campaign.ids.Conditions;
import com.fs.starfarer.api.impl.campaign.ids.Tags;
import lunalib.lunaUtil.LunaUtils;

public class Example
{
    public void exampleMethod()
    {
        LunaUtils.EntityUtils.getCustomEntitiesWithType("comm_relay");
        
        LunaUtils.EntityUtils.getPlanetsWithType("toxic");
        LunaUtils.EntityUtils.getPlanetsWithCondition(Conditions.RUINS_VAST);
        
        LunaUtils.EntityUtils.getSystemsWithTag(Tags.THEME_REMNANT_MAIN);
    }
}
```
