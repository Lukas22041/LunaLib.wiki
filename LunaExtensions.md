LunaExtensions adds some Kotlin-Only (**Java does not support this feature**) Extension Functions.  
Most Extension Functions in LunaLib are just adaptations of [LunaUtils](https://github.com/Lukas22041/LunaLib/wiki/LunaUtils) but in a more convenient form.

Extension Functions are functions that can visibly add functions to other Classes. While this doesnt technicly extend the class, they can be used as if they were part of it.

```Kotlin
 import lunalib.lunaUtil.*

 override fun onNewGameAfterProcGen() {
        var hegemonyShipSpecs = Global.getSector().getFaction("hegemony").getKnownShipSpecs()
        var planetsWithVastRuins = Global.getSector().getPlanetsWithCondition(Conditions.RUINS_VAST)
        //Do Stuff
    }
```

``getPlanetsWithCondition()`` is not part of SectorAPI, as LunaUtils adds it, but you can use it as if it is part of SectorAPI.  
Currently, most parts of ``LunaUtils.FactionUtils`` and ``LunaUtils.SectorUtils`` have extension functions for them in ``SectorAPI`` and ``FactionAPI``.

All extensions can be found in the [LunaExtensions.kt](https://github.com/Lukas22041/LunaLib/blob/main/src/lunalib/lunaUtil/LunaExtensions.kt) file

