# Welcome to the Christmas Spirit wiki!

## Information about the features

### Christmas Tree  
A Christmas tree is an entity that when placed, can be decorated using 4 internal slots; one for the start and 3 for the ornaments. The first block/item right-clicked into the tree will become its star. After the star has been placed, right-clicking a block/item will place ornaments. Right-click with an empty hand to remove decorations and the star.  
The **Christmas Tree** will give nearby players one stack of the **Holiday Spirit** effect, a fully decorated one will give 2 stacks.

### Daily Santa Presents  
Start this event by using executing the command: `/cspirit startDailyGiftEvent` and stop it by executing the command: `/cspirit stopDailyGiftEvent`

When this event has started, players will receive a **Santa Present** every day. **Santa Presents** will only be given when you log on; meaning if a player stays logged on when the day changes, they will have to relog to get their present.

Executing the command: `/cspirit removePresentData` will allow players to receive **Santa Presents** for the current day again.
Executing the command: `/cspirit gift (number)` will give the player a **Santa Present** with a set day value.
Executing the command: `/cspirit reloadSantaGifts` will reload the "SantaGiftList.json" file. This is useful for refreshing any changes made in the file.

### Holiday Spirit Effect  
When a player eats holiday baked goods or stands by a **Christmas Tree**, they'll receive the **Holiday Spirit** effect. Sometimes the effect can stack. With this effect active, the items received when opening **Santa Presents** have a greater chance to be something rare. Stacks of the effect increase this chance.

### Naughty Effect  
When a player does a naughty deed, they'll gain the **Naughty** effect.

Here's a list of all naughty deeds
* Killing a player (that is not on the **Naughty List**)
* Killing a Wolf, Fox, Cat, Horse, Villager, any baby animal, and any named animal.

Having 5 stacks of the effect will put them on the **Naughty List**.

### Naughty List  
Having 5 stacks of the effect will put them on the **Naughty List**.

If a player is on the **Naughty List**, they will receive **Lumps of Coal** in their **Santa Presents**. The amount of **Lumps of Coal** can be increased with higher stacks of the **Naughty** effect.

Eating a **Santa Cookie** (hard-to-craft) will remove them from the **Naughty List**.

### Jack Frost  
Jack Frost will have a chance to appear at midnight when it's snowing. He will fall from the sky at night and ascend back at dusk. He will attack players who are not on the **Naughty List**, but will be neutral to players who are on it.  
If a player gives him 5 **Lumps of Coal**, he will give a **Frostbourne Ingot** in return. This ingot can be used to craft **Naughty Items**.  
  
## Information about the config files  

### DailyPresentData.json  
This file holds the data to determine if a player has already received a **Santa Present** on the current day.
In the file, there is a list of entries. Each entry contains a UUID of the player, and the day they have received a present.  

### NaughtyList.json  
This file holds the data to determine if a player is on the **Naughty List**.
In the file, there is a list of entries. Each entry contains a UUID of the player who is on the **Naughty List**.  

### SantaGiftList.json  
This file holds the data to determine what a player receives when they open a **Santa Present**.
In the file, there is a list of entries. Each entry contains...
* Name (Must be unique, only the code uses this value)
* "stackStr" (The registry name for the item)
* "maxAmount" (The maximum amount possible to give the player)
* "rarityIndex" (Can be 0, 1, 2, 3, or 4. Used to determine its rarity, the higher the value, the less often it appears.)
* "minDay" (the first day this entry will appear)
* "maxDay" (the last day this entry will appear) 