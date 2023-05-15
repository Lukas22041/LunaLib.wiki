Since users can modify values while the game is open, LunaLib adds a Listener that can be used to reload values whenever
settings are changed. Alternatively you could reload Settings on SaveLoad, but that is less convenient and requires the user to be aware of that downside.  

Keep in mind that settings could be saved from the Main Menu or from the Campaign, if you want the listener to only do a certain thing while in the Campaign, make use of ``Global.getCurrentState()`` to check if its been changed from the titlescreen or campaign.

To use this listener, just implement the ``LunaSettingsListener`` interface.  
After implementing it, you need to add its only method ``public void settingsChanged()`` to your Class.  

Then you want to add the listener using ``LunaSettings.addSettingsListener(new ExampleSettingsListener());``.  
The listener remains for the entirety of the games runtime and adding it is best to add it OnApplicationLoad in your mod plugin.

```Java
import com.fs.starfarer.api.Global;
import lunalib.lunaSettings.LunaSettings;
import lunalib.lunaSettings.LunaSettingsListener;

public class ExampleSettingsListener implements LunaSettingsListener {

    double exampleDouble = LunaSettings.getDouble("lunalib", "luna_testDouble");

    //Gets called whenever settings are saved in the campaign or the main menu.
    @Override
    public void settingsChanged(String modID) {
        exampleDouble = LunaSettings.getDouble("lunalib", "luna_testDouble");
    }
}
```