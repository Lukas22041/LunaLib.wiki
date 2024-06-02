A plugin that functions similary as to a CombatLayeredRenderingPlugin but for campaign use.  
Allows rendering without having to add your own entity for everything.

Needs to be added to the campaign through ``LunaCampaignRenderer.addRenderer()`` or ``LunaCampaignRenderer.addTransientRenderer()``.
Transient Renderers are removed on safe-load, non Transient Renderers remain until expired.

**Important**: Any SpriteAPI variables used within a non-transient renderer should be set as transient. SpriteAPIs that arent transient (dont have a "transient" keyword when the variable is declared) will crash the game. Transient SpriteAPIs will be null after a save is loaded, so you will have to re-assign them their sprite.