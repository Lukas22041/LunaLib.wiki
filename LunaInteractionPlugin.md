A wrapper around InteractionDialogPlugin.  
Notably, it creates default variables for most of the commonly used classes and adds a few utility methods. Mostly intended to make creating new InteractionDialogs quicker and removing some bloat from the class.  
Also introduces some methods that can come in handy for specific use cases.

To make use of it, simply extend a class with it, instead of an InteractionDialogPlugin

## Default Variables
All variables here can be used anywhere within the class.

**dialog:** access to the InteractionDialogAPI  

**textPanel:** access to the textPanelAPI  
**optionPanel:** access to the optionPanelAPI  
**visualPanel:** access to the visualPanel  
**interactionTarget:** The entity you are interacting with.  

**memory:** Global Memory  
**targetMemory:** Interaction Targets Local Memory  

**Default Colors:** playerColor, brightPlayerColor, darkPlayercolor, highlightColor, positiveColor, negativeColor, textColor

## Methods
Non-Exhaustive list of some of the methods. Most methods from InteractionDialogPlugin can still be overriden, except init()

**start()**  
Gets called by the Wrapper after the class initialised. It is the only method that has to be implemented.

**clear()**  
clears the text panel and options panel

**reset()**  
clears the text panel and options panel, then calls the start() method.

**closeDialog**  
immediately closes the dialog upon being called.  

**addLeaveOption()**  
Creates an option that dismisses the Dialog.  
Will not work if optionSelected() is overriden without its super being called.

**addBackToStartOption()**  
Creates an option that will call start() and reset the panel.  
Will not work if optionSelected() is overriden without its super being called.  

**createCostPanel(Map<String, int> commodities, Boolean: border)**  
Creates a cost panel, requires a map of Commodity IDs and the cost. Setting Border to true/false creates a visual border around the cost panel.  
Returns true if the players cargo contains all required commodities.  

**triggerDefenders**  
Creates a battle with Defenders, if a fleet is found in the local memory $defenderFleet.  
Calls defeatedDefenders() after the fight.

## Example Class

```Java
import lunalib.lunaWrappers.LunaInteractionPlugin;

import java.util.HashMap;
import java.util.Map;

public class Example extends LunaInteractionPlugin
{
    @Override
    public void start()
    {
        Map<String, Integer> commodities = new HashMap<String, Integer>();
        commodities.put("organs", 60);
        commodities.put("hand_weapons", 200);

        textPanel.addPara("Your fleet arrives at the most famous pirate base. \n" +
                "As you make your way towards the docks, you get stopped by security. " +
                "If you want to continue inwards, they expect us to pay a little \"Donation\"\n");

        textPanel.addPara("Required Materials: ");

        Boolean metRequirement = createCostPanel(commodities, true);
        optionPanel.addOption("Donate items", "DONATE");
        optionPanel.setEnabled("DONATE", metRequirement);
        addLeaveOption();
    }

    @Override
    public void optionSelected(String optionText, Object optionData) {
        super.optionSelected(optionText, optionData);

        if (optionData == "DONATE") donated();
    }

    public void donated()
    {
        clear();
        //Do Stuff
    }
}
```

![](https://cdn.discordapp.com/attachments/1016810965569916948/1042241247810699355/image.png)
