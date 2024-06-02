A plugin that functions similary as to a CombatLayeredRenderingPlugin but for campaign use.  
Allows rendering without having to add your own entity for everything.

Needs to be added to the campaign through ``LunaCampaignRenderer.addRenderer()`` or ``LunaCampaignRenderer.addTransientRenderer()``.
Transient Renderers are removed on safe-load, non Transient Renderers remain until expired.
