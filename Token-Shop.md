# The Token Shop

 * [Customize the Shop](#customize-the-shop)
   * [Examples of items](#examples-of-items)
 * [Removing the Shop](#removing-the-shop)


## Customize the Shop
The shop is defined in `gamebox/tokenShop.yml`. Per default, it is "closed" to prevent any player from buying the example items. You can open the shop for your players by setting "open" to *true*.

The *tokenShop.yml* file is structured as follows:  
* 'shop'  
  * 'button'  - define the shop icon in the GameBox main menu  
  * 'categories'  - list of shop categories shown on the main page of the shop  
    * \<category key>  - the key of a specific category  
      * 'materialData'  - material data of the category icon  
      * 'displayName' [optional] - display name of the category icon  
      * 'lore' [optional] - lore of the category icon  
      * 'glow' [optional] - glowing state of the category item  
      * 'items'  - list of items in the category (automated page system)  
        * \<item key>  - any unique key (opens the section for one shop item)  
          * 'tokens' [optional] - token price to buy  
          * 'money' [optional] - money price  
          * 'materialData' [optional] - display name of the item that the player will get when buying  
          * 'displayName' [optional] - display name of the item that the player will get when buying  
          * 'lore' [optional] - display name of the item that the player will get when buying  
          * 'count' [optional] - display name of the item that the player will get when buying  
          * 'glow' [optional] - display name of the item that the player will get when buying  
          * 'requirements' [optional] - you can define requirements here that need to be met by players in order to buy  
            * 'permissions' [optional] - list of permissions the player needs to have
            * 'noPermissions' [optional] - list of permissions the player is not allowed to have
          * 'commands' [optional] - list of commands to run when the item was bought  
          * 'manipulatesInventory' [optional] - set to true if you add/remove items from the player inventory with the commands  
        * \<second item key>  - any unique key (opens the section for one shop item)  
        * \<third item key>  - any unique key (opens the section for one shop item)  
        * ... as many as you like

### Examples of Items

Minimal example:
```yml
# minimalistic example
#   the following item is a free jungle sapling
minimalExample:
  materialData: "sapling:3"
```

To get a bit more complex we can define a different item to be shown in the inventory then to give to the player. We will also add a price of 15 to the sapling:
```yml
# minimalistic example
#   the following item is a jungle sapling for 15,
#   but is displayed as a birch sapling!
# cost: 15 money
differentItemsExample:
  money: 15
  materialData: "sapling:3"
  buttonItem:
    materialData: "sapling:2"
```

If we don't want to give the player any item (maybe just run a command), just don't define an item apart from the *buttonItem*:
```yml
# Example of not giving any item
#   the following item is displayed as a netherstar
#   but when players buy it, the server will simply whisper "Hi, \<player name>" to them.
#   cost: 1 token
serverWisperHi:
  tokens: 1
  buttonItem:
    materialData: "nether_star"
    displayName: "&9&lWisper Hi"
  commands:
  - "tell %player% Hi, %player%"
```

It is also possible to let the player pay both, token and money, e.g.:
```yml
# Example of not giving any item
#   the following item is displayed as a netherstar
#   but when players buy it, the server will simply whisper "Hi, \<player name>, it's now \<current time>" to them.
#   cost: 1 token and 10 money
serverTellTheTime:
  tokens: 1
  money: 10
  buttonItem:
    materialData: "nether_star"
    displayName: "&9&lTell the time"
  commands:
  - "tell %player% Hi, %player%, it's now %time%"
```

## Removing the Shop

The shop is part of the token system. You can remove it completely by disabling tokens in general. This will remove the shop and token icons from the GameBox menu and will lead to token rewards not being paid to players. You can do this by setting *economy.tokens.enabled* to *false* in the GameBox configuration file.