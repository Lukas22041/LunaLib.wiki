Since users can modify values while the game is open, LunaLib adds a Listener that can be used to reload values whenever
settings are changed. Alternatively you could reload Settings on SaveLoad, but that is less convenient and requires the user to be aware of that downside.  

To use this listener, just implement the ``LunaSettingsListener`` interface.  
After implementing it, you need to add its only method ``public void settingsChanged()`` to your Class.  
Then you want to add the listener using ``Global.getSector().getListenerManager().addListener(this, true);``


```Java
import com.fs.starfarer.api.Global;
import lunalib.lunaSettings.LunaSettings;
import lunalib.lunaSettings.LunaSettingsListener;

public class Example implements LunaSettingsListener {

    //Adds the listener when the class gets innitialized
    public Example()
    {
        //Adds the Listener
        //Has to be getSector().getListenerManager().addListener, not getSector().addListener!!!
        //The "true" sets it to transient, meaning the listener wont get saved in to the save, use this if the Class gets innitialized on every Load.
        Global.getSector().getListenerManager().addListener(this, true);
    }

    double exampleDouble = LunaSettings.getDouble("lunalib", "luna_testDouble", false);

    //Gets called whenever settings are saved while in the Campaign.
    @Override
    public void settingsChanged() {
        exampleDouble = LunaSettings.getDouble("lunalib", "luna_testDouble", false);
    }
}
```