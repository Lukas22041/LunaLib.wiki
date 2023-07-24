![](https://imgur.com/S89CkqX.png)

## **About**

Allows adding buttons to a sub-section of the refit screen added by Lunalib.
Those buttons can either simply change part of the selected ship, or open entirely new UI panels that modders can add functionality to.

## **Warning**
This heavily uses reflection and works using obfuscated code. There is no guarantee that this feature will continue to exist forever, and things may not always go as planned. Only use it if you are fine with those terms.

## **Examples**
There are currently two ingame examples, one for a button that modifies the hull, another one which opens a simple custom ui panel. Both can be seen ingame while in **devmode**. The code for the functional button can be found [here](https://github.com/Lukas22041/LunaLib/blob/main/src/LunaLib-Core/lunalib/lunaRefit/RefitEffectButtonExample.java) and the panel button can be found [here](https://github.com/Lukas22041/LunaLib/blob/main/src/LunaLib-Core/lunalib/lunaRefit/RefitPanelButtonExample.java).

## **Integrating**

To get started, you have to create a new class and extend [BaseRefitButton](https://github.com/Lukas22041/LunaLib/blob/main/src/LunaLib-Core/lunalib/lunaRefit/BaseRefitButton.java) from it. Below is an example of what that may look like.

```java
public class ExampleRefitButton extends BaseRefitButton {

    @Override
    public String getButtonName(FleetMemberAPI member, ShipVariantAPI variant) {
        return "Install ITA";
    }

    @Override
    public String getIconName(FleetMemberAPI member, ShipVariantAPI variant) {
        return "graphics/hullmods/integrated_targeting_unit.png";
    }

    @Override
    public void onClick(FleetMemberAPI member, ShipVariantAPI variant, InputEventAPI event, MarketAPI market) {
        super.onClick(member, variant, event, market);

        //Always use the provided ShipVariantAPI instead of calling member.getVariant(), as modifying the variant assigned to the member causes issues while in the refit screen.
        variant.addPermaMod(HullMods.INTEGRATED_TARGETING_UNIT);

        //Has to be called after modifying the variant
        refreshVariant();

        //We want the button to dissapear after installing the hullmod, so refresh the list to make shouldShow() run again.
        refreshButtonList();
    }

    @Override
    public boolean shouldShow(FleetMemberAPI member, ShipVariantAPI variant, MarketAPI market) {
        return !variant.getPermaMods().contains(HullMods.INTEGRATED_TARGETING_UNIT);
    }
}
```


Then you want to add your own RefitButton to the ``LunaRefitManager``. This only needs to be done once, as buttons persist for the entire runtime of the application (unless removed through the LunaRefitManager). This also means that you want to avoid creating class-scope variables that refer to campaign objects in it, as that may cause a memory leak.

```java
public class ExampleModPlugin extends BaseModPlugin {

    @Override
    public void onApplicationLoad() {
        LunaRefitManager.addRefitButton(new ExampleRefitButton());
    }
}
```

If you were to follow this, you should now be able to see a "Install ITU" Button in refit, which on click would built-in Integrated Targeting Unit. You can look at the overrides in the [BaseRefitButton](https://github.com/Lukas22041/LunaLib/blob/main/src/LunaLib-Core/lunalib/lunaRefit/BaseRefitButton.java) class to see on how you can further customise the button.

## **Important**

Most Methods in the ``BaseRefitButton`` class provide both a FleetMemberAPI and a ShipVariantAPI. Whenever your button wants to modify something on the variant, use the provided ShipVariantAPI. Do **NOT** use member.getVariant(). Modifying this variant usually has no effect while in the refit screen. Whenever you modify something about the variant, you want to call refreshVariant(), as otherwise changes will likely not be saved, and the refit screen wont update.