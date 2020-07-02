### __*Commands and Permissions*__
___
> Now that you've configured the plugin how you want, we've got to move on to the in-game portion of things!
There's not many commands, but it's important to know how they all work if you're to use it most effectively.

Command Syntax Keys
#### Inequality Symbols
> **\<textkey\>** \
Any argument surrounded with LessThan( **<** ) and GreaterThan( **>** ) Symbols is a required argument for the command to successfully run.
#### Brackets
> **\[textkey\]** \
Any argument surrounded with LeftBracket( **[** ) and RightBracket( **]** ) Symbols is a optional argument for the command to augment/change how it processes.
___


### Commands
___

>## **/wondertrade**
- **Aliases** > ``/wondertrade, /wtrade``
- **Permission** > ``wondertrade.command.base``

---
  - ``menu`` - User Command
	- __Usage__ > ``/wondertrade menu``
	- __Function__ > ``Opens the WonderTrade menu and allows you to trade your Pokemon via the interactive GUI.``
    - __Aliases__ > ``/wt``
	- __Permission__ > ``wondertrade.command.menu.base``

---
  - ``trade`` - User Command
	- __Arguments__ > ``<slot>`` __ArgumentTypes__ > ``<integer>``
	- __Usage__ > ``/wondertrade trade <slot>``
	- __Function__ > ``Trades a specified party slot Pokemon without opening the trading GUI, no confirmation.``
	- __Permission__ > ``wondertrade.command.trade.base``\
    ``Admin Version``
		- __Arguments__ > ``[player] <slot>``  __ArgumentTypes__ > ``[playerName] <integer>``
		- __Usage__ > ``/wondertrade trade [player] <slot>``
		- __Function__ > ``Trades a specified party slot Pokemon for a target player, no confirmation.``
		- __Permission__ > ``wondertrade.command.trade.other``

---
  - ``regen`` - Admin Command
	- __Arguments__ > ``[overwrite-players]`` __ArgumentTypes__ > ``<true/false>``
	- __Usage__ > ``/wondertrade regen [overwrite-players]``
	- __Function__ > ``Regenerates the WonderTrade pool, taking the argument if applicable to overwrite player inputs within the pool.``
	- __Permission__ > ``wondertrade.command.regen.base``
		- __ArgumentPermission__ > ``wondertrade.command.regen.overwrite-players``

---
  - ``pool`` - Admin Command
	- __Usage__ > ``/wondertrade pool``
	- __Function__ > ``Opens a pagable menu displaying all Pokemon currently in the WonderTrade pool.``
	- __Permission__ > ``wondertrade.command.pool.base``
    ``Extension``
		- __Permission__ > ``wondertrade.command.pool.take``
		- __Function__ > ``Allows you to take Pokemon from the pool via the pool menu by clicking on them.``

---
  - ``take`` - Admin Command
	- __Arguments__ > ``<slot>`` __ArgumentTypes__ > ``<integer>``
	- __Usage__ > ``/wondertrade take <slot>``
	- __Function__ > ``Takes a Pokemon from the pool from the slot you specify.``
	- __Permission__ > ``wondertrade.command.take.base``

---


### Permissions
___
Permission Source | Permission | Permission Type | Purpose
------------ | ------------- | ------------- | -------------
**/wondertrade** | wondertrade.command.base | Node | Command
**/wondertrade menu (/wt)** | wondertrade.command.menu.base | Node | Command
**/wondertrade trade \<slot>** | wondertrade.command.trade.base | Node | Command
**/wondertrade trade [player] \<slot>** | wondertrade.command.trade.other | Node | Argument
**/wondertrade regen** | wondertrade.command.regen.base | Node | Command
**/wondertrade regen [overwrite-players]** | wondertrade.command.regen.overwrite-players | Node | Argument
**/wondertrade pool** | wondertrade.command.pool.base | Node | Command
**WonderTrade Pool Menu** | wondertrade.command.pool.take | Node | Menu Tool
**/wondertrade take \<slot>** | wondertrade.command.take.base | Node | Command
**Trade Restriction Bypass** | wondertrade.trade.eggbypass | Node | Egg Check Bypass
**Trade Restriction Bypass** | wondertrade.trade.untradeablebypass | Node | Untradeable Spec Check Bypass
**Trade Restriction Bypass** | wondertrade.trade.cooldownbypass | Node | Cooldown Check Bypass
**WonderTrade Cooldown Meta** | wondertrade:cooldown | Meta | Cooldown Management

### **``Cooldown Meta``**
> Through your permission plugin, you can specify a cooldown for the permission holder (Group or User) by specifying their **"wondertrade:cooldown"** meta. \
This is stored in Milliseconds, meaning every second of cooldown is a value of 1000 and every minute is 60000.

___