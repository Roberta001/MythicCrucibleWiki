Crucible supports all other triggers that would generally make sense, and also adds new triggers designed specifically for items, blocks and furniture. This page contains all possible triggers.


[[_TOC_]]

# Item Triggers

| Trigger                                | When it fires...                                             |
|----------------------------------------|--------------------------------------------------------------|
| [onAttack](/Skills/Triggers/onAttack) | When the player hits another entity                                                                                                                                                                                                   |
| [onBreak](/Skills/Triggers/onBreak) | When the player holding or equipping the item breaks it                                                                                                                                                                                                   |
| [onCancelUse](/Skills/Triggers/onCancelUse) | When the player stops using the item                                                                                                                                                                               |
| [onConsume](/Skills/Triggers/onConsume) | Triggered when the item is eaten                                                                                                                                                                               |
| [onCrouch](/Skills/Triggers/onCrouch) | When the player crouches                                                                                                                                                                                                              |
| [onUnCrouch](/Skills/Triggers/onUnCrouch)     | When the player stops crouching                                                                                                                                                                                                       |
| [onDamaged](/Skills/Triggers/onDamaged) | When the player is damaged                                                                                                                                                                                                            |
| [onDeath](/Skills/Triggers/onDeath) | When the player dies                                                                                                                                                                                                                  |
| [onEquip](/Skills/Triggers/onEquip) | When a player equips an armor piece.                                                                                                                                                                                                  |
| [onUnEquip](/Skills/Triggers/onUnEquip) | When a player unequips an armor piece.                                                                                                                                                                                                |
| [onInteract](/Skills/Triggers/onInteract) | When the player interacts with an entity                                                                                                                                                                                              |
| [onItemDrop](/Skills/Triggers/onItemDrop) | When the player drops an item                                                                                                                                                                                              |
| [onItemPickup](/Skills/Triggers/onItemPickup) | When the player picks up an item                                                                                                                                                                                            |
| [onBowHit](/Skills/Triggers/onBowHit) | When a player hits an entity with an arrow                                                                                                                                                                                            |
| [onPotionSplash](/Skills/Triggers/onBowHit) | Triggered if the item is a potion that was thrown                                                                                                                                                                                     |
| [onRightClick](/Skills/Triggers/onRightClick) | When the player right-clicks                                                                                                                                                                                                          |
| [onShoot](/Skills/Triggers/onShoot) | When the player shoots a bow                                                                                                                                                                                                          |
| [onSpawn](/Skills/Triggers/onSpawn) | When the player logs in or respawns                                                                                                                                                                                                   |
| [onSwing](/Skills/Triggers/onSwing) | When the player left-clicks                                                                                                                                                                                                           |
| [onTimer](/Skills/Triggers/onTimer) | Every # ticks (where # is the interval in ticks)                                                                                                                                                                                      |
| [onUse](/Skills/Triggers/onUse) | When the player right-clicks while holding the item                                                                                                                                                                                   |
| [onFish](/Skills/Triggers/onFish) | When a player is fishing, ie casting the line out                                                                                                                                                                              |
| [onFishBite](/Skills/Triggers/onFishBite)| Called when there is a bite on the hook and it is ready to be reeled in                                                                                                                                                                                         |
| [onFishCatch](/Skills/Triggers/onFishCatch)| When a player has successfully caught a fish and is reeling it in                                                                                                                                                                                |
| [onFishGrab](/Skills/Triggers/onFishGrab)| When a player has successfully caught an entity                                                                                                                                                        |
| [onFishGround](/Skills/Triggers/onFishGround)| When a bobber is stuck in the ground                                                                                                                                                                                                |
| [onFishReel](/Skills/Triggers/onFishReel)| When a player reels in their hook without receiving any bites                                                                                                                                                                |
| [onFishFail](/Skills/Triggers/onFishFail) | When a player fails to catch a bite while fishing usually due to poor timing                                                                                                                                                                   |
| [onPressQ](/Skills/Triggers/onPressQ) | When a player presses Q to drop the item. Requires ProtocolLib                                                                                                                                                                        |
| [onPressCtrlQ](/Skills/Triggers/onPressCtrlQ)| When a player presses CTRL+Q to drop the item. Requires ProtocolLib                                                                                                                                                                   |
| [onPressF](/Skills/Triggers/onPressF) | When a player presses F to swap the item                                                                                                                                                                         |
| [onPressF_HAND](/Skills/Triggers/onPressF_HAND)| When a player presses F to swap the item, and it ends up in the main hand                                                                                                                                                                        |
| [onPressF_OFFHAND](/Skills/Triggers/onPressF_OFFHAND) | When a player presses F to swap the item, and it ends up in the offhand                                                                                                                                                                        |
| onPress        | When a player presses a key. Requires [MythicKeysPlugin](https://www.spigotmc.org/resources/mythickeysplugin-custom-keybinds-api.98893/) for the server and [MythicKeys mod](https://github.com/ASangarin/MythicKeys) for the client  |
| onRelease      | When a player releases a key. Requires [MythicKeysPlugin](https://www.spigotmc.org/resources/mythickeysplugin-custom-keybinds-api.98893/) for the server and [MythicKeys mod](https://github.com/ASangarin/MythicKeys) for the client |
| [onJoin](/Skills/Triggers/onJoin)| When a player joins the server                                                                                                                                                                                                        |
| [onRespawn](/Skills/Triggers/onRespawn) | When a player respawns                                                                                                                                                                                                                |
| [onPickup](/Skills/Triggers/onPickup)| When a player picks up the crucible item                                                                                                                                                                                                |
| [onHold](/Skills/Triggers/onHold)| When the player holds an item                                                                                                                                                                                                         |
| [onUnHeld](/Skills/Triggers/onUnHeld) | When the player switches off the item from their hotbar                                                                                                                                                                               |
| [onJump](/Skills/Triggers/onJump) | When the Player jumps                                                                                                                                                                            |
| [onPaint](/Skills/Triggers/onPaint) | When a [Paint Brush](Paint-Brush) paints a furniture                                                                                                                                                                            |
| [onKill](/Skills/Triggers/onKill) | When the Player kills an entity                                                                                                                                                                            |
| [onKillPlayer](/Skills/Triggers/onKillPlayer) | When the Player kills another player                                                                                                                                                                            |
| [onProjectileThrow](/Skills/Triggers/onProjectileThrow) | When a special projectile is thrown                                                                                                                                                                            |
| [onStartDestroyBlock](/Skills/Triggers/onStartDestroyBlock) | When the player starts destroying a block  |
| [onStopDestroyBlock](/Skills/Triggers/onStopDestroyBlock) | When the player stops destroying a block  |




# Custom Block Triggers
These triggers can be used with [Custom Blocks](/Custom-Blocks)
| Trigger                                | When it fires...                                             |
|----------------------------------------|--------------------------------------------------------------|
| [onBlockBreak](/Skills/Triggers/onBlockBreak) | When the player breaks the custom block                                                                                                                                                          |
| [onBlockPlace](/Skills/Triggers/onBlockPlace) | When the player places the custom block                                                                                                                                                                                                        |

# Furniture Triggers 
All these triggers can be used with [Furnitures](/Furniture)
| Trigger                                | When it fires...                                             |
|----------------------------------------|--------------------------------------------------------------|
| [onBlockPlace](/Skills/Triggers/onBlockPlace) | When the furniture is placed                                 |
| [onBlockBreak](/Skills/Triggers/onBlockBreak) | When the furniture is broken                                 |
| [onBlockRotate](/Skills/Triggers/onBlockRotate) | When the furniture is rotated  |
| [onBlockSit](/Skills/Triggers/onBlockSit) | When a player sits on the furniture  |
| [onDamaged](/Skills/Triggers/onDamaged) | When the furniture is punched                                |
| [onFurnitureStateChange](/Skills/Triggers/onFurnitureStateChange) | When the furnitures state changed. This is triggered every time the [FurnitureState](/Skills/Mechanics/furniturestate) mechanic is used, even if the state stays the same.                                                                                                   |
| [onFurnitureInventoryOpen](/Skills/Triggers/onFurnitureInventoryOpen) | When the [Furniture Inventory](/Skills/Mechanics/furnitureinventory) is opened                                                        |
| [onFurnitureInventoryClose](/Skills/Triggers/onFurnitureInventoryClose) | When the [Furniture Inventory](/Skills/Mechanics/furnitureinventory) is closed                                                        |
| [onInteract](/Skills/Triggers/onInteract) | When a player right clicks the furniture                     |
| onPaint                                | When a paintbrush is used on a furniture                     |
| [onTimer](/Skills/Triggers/onTimer)                     | Every X ticks                     |


# Examples

**MythicKeys Triggers**
```yml
COOL_ITEM:
  Id: STICK
  Display: I'm a cool stick
  Skills:
    - message{m="You pressed the jump key"} @Self ~onPress ?keyid{id=minecraft:jump}
    - message{m="You released the jump key"} @Self ~onRelease ?keyid{id=minecraft:jump}
```