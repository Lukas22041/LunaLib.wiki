A utility class that can be used to interact with the MemoryAPI more conveniently.  
No data, except the ID is stored within the LunaMemory object. It only makes calls to return the value of the ID its assigned to.  

Instantiation requires an ID, that ID will be the ID of the Memory Entry. The ID should not include the & symbol.  
Afterwards, you can access the value through the .get() and .set() methods.  

```java
import lunalib.lunaUtil.LunaMisc;
import lunalib.lunaWrappers.LunaMemory;

public class IntelMessage
{
    LunaMemory message = new LunaMemory("VariableID");

    //Puts a value in to memory
    public void setIntelMessage()
    {
        message.set("A test String");
    }

    //Sends an intel message using the variable in memory.
    public void sendIntelMessage()
    {
        String string = message.getString();
        LunaUtil.createIntelMessage("Title", string);
    }
}

```

The Class also has a secondary constructor, taking in a SectorEntityToken. If supplied, the memory is accessed and set from that Entities local memory.
```java
public class IntelMessage
{
    LunaMemory message = new LunaMemory("VariableID", Global.getSector().getPlayerFleet());

    //Puts a value in to memory
    public void setIntelMessage()
    {
        message.set("A test String stored in the player fleets memory");
    }

    //Sends an intel message using the variable in memory.
    public void sendIntelMessage()
    {
        String string = message.getString();
        LunaMisc.createIntelPopup("Title", string);
    }
}
```

The Constructor also allows adding a default value that is to be set on instantiation if the memory under the set ID results null . This avoids the object returning null if no value was set yet.

```Java
    LunaMemory memory = new LunaMemory("VariableID", "TestString", Global.getSector().getEntityById("Jangala"));

    public void exampleMethod()
    {
        Boolean stringFromJangala = memory.getBoolean();
    }
```

Keep in mind that using this class Outside of a Campaign context will cause issues, as MemoryAPI is a CampaignEngine class.