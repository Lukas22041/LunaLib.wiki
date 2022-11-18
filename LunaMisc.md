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

## SectorUtils

Adds several methods related to the SectorAPI that i felt were missing.

```Java
import com.fs.starfarer.api.impl.campaign.ids.Conditions;
import com.fs.starfarer.api.impl.campaign.ids.Tags;
import lunalib.lunaUtil.LunaUtils;

public class Example
{
    public void exampleMethod()
    {
        //Returns all factions that own atleast one Market in the sector.
        LunaUtils.SectorUtils.getFactionsWithMarkets();

        LunaUtils.SectorUtils.getCustomEntitiesWithType("comm_relay");
        
        LunaUtils.SectorUtils.getPlanetsWithType("toxic");
        LunaUtils.SectorUtils.getPlanetsWithCondition(Conditions.RUINS_VAST);
        
        LunaUtils.SectorUtils.getSystemsWithTag(Tags.THEME_REMNANT_MAIN);
    }
}
```
