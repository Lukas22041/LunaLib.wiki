A wrapper around InteractionDialogPlugin.  
Notably, it creates default variables for most of the commonly used classes and adds a few utility methods. Mostly intended to make creating new InteractionDialogs quicker and removing some bloat from the class.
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