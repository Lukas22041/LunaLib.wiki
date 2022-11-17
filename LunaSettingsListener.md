Since you can expect users to modify values while the game is open, LunaLib adds a Listener that can be used to re-adjust values whenever
settings are changed. Alternatively you could reload Settings on SaveLoad, but that is less convenient and requires the user to be aware of that downside.

To use this listener, just implement the interface "LunaSettingsListener".  
Due to some jankiness with Starsectors CampaignListener, this Listener instead implements EveryFrameScript, so you have to add all of EveryFrameScripts methods, plus the LunaSettingsListeners own ``settingsChanged()`` Method.

Once done, make sure to either add the script to the Sector through Global.getSector().addTransientScript() or Global.getSector().addScript().  
Afterwards, whenever the Settings Menu is used to Save variables, ``settingsChanged()`` is called.

```Java
import com.fs.starfarer.api.Global;
import lunalib.lunaSettings.LunaSettings;
import lunalib.lunaSettings.LunaSettingsListener;

public class Example implements LunaSettingsListener {

    float exampleFloat = LunaSettings.getFloat("lunalib", "testFloat", false);

    public Example()
    {
        Global.getSector().addTransientScript(this);
    }

    @Override
    public void settingsChanged() {
        exampleFloat = LunaSettings.getFloat("lunalib", "testFloat", false);
    }

    @Override
    public void advance(float amount) {

    }
    
    @Override
    public boolean isDone() {
        return false;
    }

    @Override
    public boolean runWhilePaused() {
        return false;
    }
}
```