### __*Developer Events*__
___
> We provide **2** events currently for Developers to hook into and use within their own plugins. Below you can find the information regarding what these events can provide. These events are provided via Sponge, and as such requires it as a platform (Like the plugin itself!)
___


### Events
___


>## **WonderTradeEvent**
- **Methods** :
 	- **isCancelled()** > ``boolean``
		- **Description** : Returns if the event has been cancelled or not.
 	- **setCancelled()** > ``void``
 		- **Parameters** : ``(boolean)``
		- **Description** : Set if the event should be cancelled or not.
	- **getPlayer()** > ``org.spongepowered.api.entity.living.player.Player``
		- **Description** : Returns Player who the event was triggered by.
	- **getInputEntry()** > ``com.mcsimonflash.wondertrade.sponge.data.TradeEntry``
		- **Description** : Returns TradeEntry of the Pokemon Input by the user.
	- **getOutputEntry()** > ``com.mcsimonflash.wondertrade.sponge.data.TradeEntry``
		- **Description** : Returns TradeEntry of the Pokemon Output by WonderTrade.
- **Description** :
	- Cancellable event that is sent when a player attempts to WonderTrade their pokemon. If cancelled, no cooldown will be triggered and the trade will not be fulfilled.

>## **WonderTradeCooldownEvent**
- **Methods** :
	- **getPlayer()** > ``org.spongepowered.api.entity.living.player.Player``
		- **Description** : Returns Player who the event was triggered by.
- **Description** :
	- Non-Cancellable event that is sent when a player's cooldown for WonderTrade has been completed.
___