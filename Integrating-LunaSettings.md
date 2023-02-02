LunaSettings is an UI-Based Config Solution.  
It can read and save Settings from within the game, either during the process of creating a new game, or in the middle of a save.   

![](https://media.discordapp.net/attachments/1016810965569916948/1070774142892257290/image.png?width=1606&height=904)

## Why use this, instead of MagicSettings?
Both implementations come with advantages and disadvantages. 
MagicSettings is faster to implement, and allows Lists and Maps in its configs. LunaSettings in exchange comes with the ability to:  
-> Modify settings ingame  
-> Persist through different mod versions, as the data is not stored in the mod folder  

## **Getting Started**

To get started, you first need to create a LunaSettings.csv File in /data/config/LunaSettings.csv.   
This file is used to tell the mod what variables you need, what types they are, what the default settings are, and other UI related information. The CSV itself does not save any data.

I recommend to just copy the existing one from the LunaLib mod folder. It includes an example for each type.  
It can also be [downloaded from the git](https://raw.githubusercontent.com/Lukas22041/LunaLib/main/data/config/LunaSettings.csv) (Press CTRL + S to save it)  

To find out what each Column does, [read up on it here](https://github.com/Lukas22041/LunaLib/wiki/LunaSettings.CSV).

The LunaSettings Menu can either be accessed from the "Mod Settings" button during a new game creation, or by pressing F2 within the Campaign.

## **Accessing the data**

Now that you have your variables setup, accessing them can be done by using the LunaSettings class. The Class has getter methods for the different
types of variables.

```java
import lunalib.lunaSettings.LunaSettings;

public class Example
{
    public void exampleMethod()
    {
        String exampleString = LunaSettings.getString("ModID", "FieldID", false);
    }
}

```

The First Variable in getString() is the ModID, secondly is the FieldID.

If you want to keep LunaLib as a soft dependency, you want to surround the call with a check. This way users could use your mod without this dependency (asuming no other functions of the Library are used), aslong as you provide some default setting to your variable.

```java
public class Example
{
    public void exampleMethod()
    {
        String exampleString = "defaultString";
        if (Global.getSettings().getModManager().isModEnabled("lunalib"))
        {
            exampleString = LunaSettings.getString("ModID", "FieldID");
        }
    }
}
```

## **Save Location**
Any data is saved to saves/common/LunaSettings/modname.json.data  
This file will be automaticly created, and have new values added to it if the CSV gets updated.  
If you need to, you can delete the file and it will be re-generated on the next launch with its default settings.

## Examples
There are a few examples that can be compared against to make integrating this feature easier.  
The LunaSettings.CSV in LunaLib itself includes a few examples, which can be seen ingame in LunaLibs own Settings tab.  

One of them is the Hotkey Setting, which the useage of you can find [here](https://github.com/Lukas22041/LunaLib/blob/main/src/lunalib/lunaSettings/LunaSettingsHotkeyListener.kt).

It checks the setting for the hotkey, checks what String the hotkey enum returns, and then uses that to check when a hotkey is pressed. It also integrates the [LunaSettingsListener](https://github.com/Lukas22041/LunaLib/wiki/LunaSettingsListener) to update the hotkey whenever Settings were saved, instead of checking for the config every frame.

