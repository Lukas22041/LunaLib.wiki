![](https://imgur.com/S89CkqX.png)

## **About**

Allows adding buttons to a sub-section of the refit screen added by Lunalib.
Those buttons can either simply change part of the selected ship, or open entirely new UI panels that modders can add functionality to.

## **Warning**
This heavily uses reflection and works with obfuscated code. There is no guarantee that this feature will continue to exist forever, and things may not always go as planned. Only use it if you are fine with those terms.

## **Examples**
There are currently two ingame examples, one for a button that modifies the hull, another one which opens a simple custom ui panel. Both can be seen ingame while in **devmode**. The code for the functional button can be found [here](https://github.com/Lukas22041/LunaLib/blob/main/src/LunaLib-Core/lunalib/lunaRefit/RefitEffectButtonExample.java) and the panel button can be found [here](https://github.com/Lukas22041/LunaLib/blob/main/src/LunaLib-Core/lunalib/lunaRefit/RefitPanelButtonExample.java).

## **Integrating**

To get started, you have to create a new class and extend [BaseRefitButton](https://github.com/Lukas22041/LunaLib/blob/main/src/LunaLib-Core/lunalib/lunaRefit/BaseRefitButton.java) from it. Then you want to add your own RefitButton to the ``LunaRefitManager``. This only needs to be done once, as buttons persist for the entire runtime of the application (unless removed through the LunaRefitManager). This also means that you want to avoid creating class-scope variables that refer to campaign objects in it, as that may cause a memory leak.

```java
public class ExampleModPlugin extends BaseModPlugin {

    @Override
    public void onApplicationLoad() {
        LunaRefitManager.addRefitButton(new ExampleRefitButton());
    }
}
```