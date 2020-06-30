### __*Configuration*__
___
> Within your ``../config/wondertraders/wondertraders.conf`` File you will find many attributes that you can configure within the plugin so that it is uniquely tailored to your server. This page will document in more detail what each ConfigurationNode does and how it will be reflected within your server!
If you update your config, remember to regenerate the WonderTrade pool for the Pokemon within to reflect your changes.
___

___
> **\# If true, trades involving shiny/legendary Pokemon will be broadcast \
> broadcast-trades=true**
**`` DefaultValue = True``** \
``Boolean (True/False) :`` \
``This setting controls if the server will make attempts to broadcast a message to everyone should a player either input, or recieve a shiny/legendary pokemon.``

---
> **\# What type of special trades should be broadcast if they occur**
```
broadcastTypes = [
    "SHINY",
    "ULTRABEAST",
    "LEGENDARY",
    "CUSTOMTEXTURE",
    "SPECIALTEXTURE",
    "AURA"
]
```
>**`` DefaultValue = See Above List``** \
``Boolean (True/False) :`` \
``Should "broadcast-trades" be enabled, this list controls a set of associated BroadcastTypes that define what types of trades will be broadcast. By removing a type, and reloading the config data of this plugin, you can change which kinds of Pokemon will trigger a Broadcast. All types are Broadcast by default. Elements of this list are to be COMMA (,) seperated should another elment follow it. Use the above default setting as an example.``

---
> **\# If true, the pool will be regenerated when the server restarts \
> regen-on-restart=false**
**`` DefaultValue = False``** \
``Boolean (True/False) : `` \
``This setting controls if during server restarts the pool of Pokemon should be emptied and completely regenerated deleting any and all Pokemon within the pool. ``

---
> **\# If true, the pool will overwrite player trades when regenerating on startup (if enabled)
> regen-overwrite-players=false**
**`` DefaultValue = False``** \
``Boolean (True/False) : `` \
``This setting controls if during server restarts where the pool of Pokemon will be regenerated, whether or not player inputted Pokemon will be overwritten with a new Pokemon. See "regen-on-restart" for restart setting.``

---
> **\# The number of pokemon in the pool \
> pool-size=250**
**`` DefaultValue = 250``** \
``Integer (Between -2,147,483,648 and 2,147,483,647) : `` \
``This setting controls how many Pokemon the WonderTrade pool will initially generate and maintain within itself.``

---
> **\# The default cooldown (in milliseconds) for users without a permission option set (0 to disable) \
> default-cooldown=1200000**
**`` DefaultValue = 1200000``** \
``Long (Between -9,223,372,036,854,775,808 and 9,223,372,036,854,775,807) : `` \
``This setting controls the default cooldown users will have on WonderTrading Pokemon. Divide this value by 1000 to find the equivilent time in SECONDS. Defaults to 20 minutes. See Permission Wiki Page to modify cooldown per permission group.``

---
> **\# The minimum level of Pokemon generated for the pool \
> min-level=5**
**`` DefaultValue = 5``** \
``Integer (Between -2,147,483,648 and 2,147,483,647) : `` \
``This setting controls the minimum level any Pokemon can be generated at regardless of other enabled settings.``

---
> **\# The maximum level of Pokemon generated for the pool \
> max-level=65**
**`` DefaultValue = 65``** \
``Integer (Between -2,147,483,648 and 2,147,483,647) : `` \
``This setting controls the maximum level any Pokemon can be generated at regardless of other enabled settings outside of Legendary Pokemon who have set levels and can exceed this value.``

---
> **\# The rate of shiny pokemon generated for the pool (1/rate) \
> shiny-rate=2048**
**`` DefaultValue = 2048``** \
``Integer (Between -2,147,483,648 and 2,147,483,647) : `` \
``This setting controls the chance for a generated Pokemon to be a shiny, calculated via 1/value. Lower the value, the more often shiny Pokemon will appear. Inversely, Higher the value the less shiny Pokemon will appear. Default is the same as Pixelmon's divided by 2.``

---
> **\# The rate of legendary pokemon generated for the pool (1/rate) \
> legendary-rate=4096**
**`` DefaultValue = 4096``** \
``Integer (Between -2,147,483,648 and 2,147,483,647) : `` \
``This setting controls the chance for a generated Pokemon to be a Legendary, calculated via 1/value. Lower the value, the more often Legendary Pokemon will appear. Inversely, Higher the value the less Legendary Pokemon will appear. Default is the same as Pixelmon's shiny rate.``

---
> **\# The interval (in milliseconds) of the announcement message (0 to disable) \
> announcement-interval=1800000**
**`` DefaultValue = 1800000``** \
``Integer (Between -2,147,483,648 and 2,147,483,647) : `` \
``This setting controls the time between WonderTrade announcements, broadcasting information regarding the existing pool of pokemon. Divide this value by 1000 to find the equivilent time in SECONDS. Defaults to 30 minutes.``

---
> **\# The interval (in milliseconds) of the trade storage saving all entrys \
> entry-storage-save-interval=300000**
**`` DefaultValue = 300000``** \
``Integer (Between -2,147,483,648 and 2,147,483,647) : `` \
``This setting controls the time between saves of the WonderTrade pool, storing the Pokemon entrys to an external file. Divide this value by 1000 to find the equivilent time in SECONDS. Defaults to 5 minutes. ``

---
> **\# Prefix for messages sent to the player/server \
> message-prefix="&8[&9WonderTrade&8] "**
**`` DefaultValue = "&8[&9WonderTrade&8] "``** \
``String (Text) : `` \
``This setting controls the prefix that will be placed before most messages sent by the plugin, with full ampersand formatting support. A select few messages will not include this prefix, namely the interval based announcement.``

---
> **\# Ampersand format of the primary color used to style menus for the plugin \
> primary-color="&3"**
**`` DefaultValue = "&3"``** \
``String (Text) : `` \
``This setting controls the primary color that will be used for GUI Chest Menu elements, Text elements within those, and the title of said Menus. Provided via "ampersand" format only COLORS are supported.``

---
> **\# Ampersand format of the secondary color used to style menus for the plugin \
> secondary-color="&9"**
**`` DefaultValue = "&9"``** \
``String (Text) : `` \
``This setting controls the second color that will be used as an accent color to the primary color for GUI Chest Menu elements, Text elements within those, and the title of said Menus. Provided via "ampersand" format only COLORS are supported.``

---
> **\# Ampersand format of the highlighting color used to style menus for the plugin \
> highlight-color="&e"**
**`` DefaultValue = "&e"``** \
``String (Text) : `` \
``This setting controls the highlight color that will be used to highlight abnormal or otherwise out of the ordinary information for GUI Chest Menu elements, Text elements within those, and the title of said Menus. Provided via "ampersand" format only COLORS are supported.``

---
> **\# Should Pokemon generate within their natural level ranges? - Legendarys will only be added at their default level \
> valid-level-pokemon=true**
**`` DefaultValue = True``** \
``Boolean (True/False) :`` \
``This setting controls if the server will only attempt to generate naturally leveled Pokemon, instead of entirely randomly leveled Pokemon. If disabled, can cause Pokemon obtained to missout on learning moves, and be evolved before their intended level.``

---
> **\# Should we use a level range when determining which pokemon the player will receive? (Increase Pool Size for best results) \
> use-level-range=true**
**`` DefaultValue = True``** \
``Boolean (True/False) :`` \
``This setting controls if the server will attempt to return a Pokemon within a certain level range of their inputted pokemon. This can be used to stop players from repeatedly trading lowlevel Pokemon in hopes to obtain higher level Pokemon. Increase your poolSize for best results as more Pokemon provides a higher variety in different level ranges. Legendarys are randomly checked BEFORE making the calculations required for this, meaning trading highlevel Pokemon has the same chance as low level Pokemon for obtaining a Legendary.``

---
> **\# Level ranges a player can receive from wondertrade based on their input pokemon;** 
```
return-pokemon-level-ranges = [
    {
        range = 5
        chance = 60
    },
    {
        range = 10
        chance = 25
    },
    {
        range = 15
        chance = 10
    },
    {
        range = 20
        chance = 5
    }
]
```
>**`` DefaultValue = See Above List``** \
``Boolean (True/False) :`` \
``Should "use-level-ranges" be enabled, this list controls a set of associated Ranges and Chances that will be randomly selected based on their chance. The range is calculated as both an upper and lower bound, and the chances are cumulative. This is used along with the Level value of the inputted Pokemon to choose an appropriate replacement. Elements of this list are to be COMMA (,) seperated should another elment follow it. Use the above default setting as an example.``

**`` Example:``** \
A level 35 Pokemon is WonderTraded and the user rolls a "10" level range. This means the returned Pokemon will be within the level ranges of 25 to 45, and randomly chosen of all available Pokemon within those levels (Excluding Legendary Pokemon).`` 

 **`` Example:``** \
You configure 10 sets of ranges and chances, and their total "chance" equates to 630. The chance is cumulative, meaning the chance of you rolling a certain range is based on that range's chance over the total. See Math Below
> 200 + 100 + 80 + 60 + 50 + 40 + 25 + 25 + 25 + 25 = 630. \
> 200/630 = .3174 (*100) = approximately 31.74% chance to roll. ----  50/630 = .0793 (*100) = 7.93% chance to roll.
---
> **\# Allows eggs to be added into the pool \
> allow-eggs=false**
**`` DefaultValue = false``** \
``Boolean (True/False) :`` \
``This setting controls if players are allowed to WonderTrade "Egg" Pokemon which have yet to be hatched. Egg Pokemon will be represented by their level1 nature should you combine this being "enabled" and "use-level-ranges".``

---
> **\# Allows "Untradable" spec pokemon to be added into the pool \
> allow-untradeable=false**
**`` DefaultValue = false``** \
``Boolean (True/False) :`` \
``This setting controls if players are allowed to WonderTrade "Untradeable" Pokemon(Those who have the "Untradeable" SpecFlag).``

---
> **\# Causes all pokemon generated into the pool to be "Unbreedable" \
> unbreedable-pool=false**
**`` DefaultValue = false``** \
``Boolean (True/False) :`` \
``This setting controls if Pokemon generated into the pool will have the "Unbreedable" SpecFlag, however will not modify Pokemon other user's input.``

---
> **\# Causes all pokemon generated into the pool to be "Undexable" REQUIRES ANOTHER PLUGIN WHICH IMPLEMENTS (NerfThis by Licious) \
> undexable-pool=false**
**`` DefaultValue = false``** \
``Boolean (True/False) :``\
``This setting controls if Pokemon generated into the pool will have the "Undexable" SpecFlag causing them to not be added to your Pokedex when you obtain them, however will not modify Pokemon other user's input. See "undexable-player-trades" for more regarding the "Undexable" SpecFlag.``

---
> **\# Causes all pokemon traded into the pool by players to be "Undexable" REQUIRES ANOTHER PLUGIN WHICH IMPLEMENTS (NerfThis by Licious) \
> undexable-player-trades=false**
**`` DefaultValue = false``** \
``Boolean (True/False) :``\
``This setting controls if Pokemon traded into the pool by players will have the "Undexable" SpecFlag added to them. Causing other players who obtain them to not gain PokeDex credit for them. See "undexable-pool" for more regarding the "Undexable" SpecFlag.``

---
> **\# Should WonderTrade generated pokemon have their original trainer changed when a player obtains them? \
> modifyOriginalTrainer = false**
**`` DefaultValue = false``** \
``Boolean (True/False) :`` \
``This setting controls if Pokemon generated into the pool will have their "OriginalTrainer" value changed to be the User who obtained them when they are recieved.``

---
> **\# Custom OriginalTrainer name for pokemon generated into the WonderTrade pool \
> customOriginalTrainerName = "WonderTrade"**
**`` DefaultValue = "WonderTrade"``** \
``String (Text) : `` \
``This setting controls the "OriginlTrainer" name that is initially given to all Pokemon generated into the pool. This is occompanied by an empty UUID(ZeroUUID) and can only be modified by an external plugin or by enabling "modifyOriginalTrainer".``

---
> **\# Notify players when their WonderTrade cooldown has expired, allowing them to trade again \
> notify-player-cooldown = true**
**`` DefaultValue = true``** \
``Boolean (True/False) :``\
``This setting controls whether or not players will be notified when their cooldown for WonderTrade has elapsed. The internal Event is thrown regardless, such that if you wish to handle it yourself (Developer) you can by disabling this feature.``

---