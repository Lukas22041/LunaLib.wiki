A class that holds some utility functions for Procgen.

## generateDerelictShip

Generates a derelict ship when called. Can generate in any system if systemTags is null, and can generate in any system Location if systemLocations is null, or it found no other suiting locations. printLocation sets if it should debug "LunaProcGen: Generated (variantid) in the (system)" message in to the log

Should be called in onNewGameAfterEconomyLoad or onNewGameAfterProcGen

```Java
 //Tags for where it generates in.
List<String> tags = new ArrayList<>();
tags.add(Tags.THEME_REMNANT);
        
//Location within a system, and the likelyhood of it spawning there.
Map<BaseThemeGenerator.LocationType, Float> locations = new HashMap<>();
locations.put(BaseThemeGenerator.LocationType.NEAR_STAR, 3f);
locations.put(BaseThemeGenerator.LocationType.JUMP_ORBIT, 5f);
        
LunaProcgen.generateDerelictShip("VariantID", "ChooseYourOwnID", tags, locations, true);
```