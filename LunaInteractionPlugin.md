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