# Talismans
Talismans are wearable equipment that will affect mobs or the world around you while worn.  
When triggered, they will take damage by default (can be turned off individually in the config). You may enchant talismans with [Unbreaking](https://minecraft.wiki/w/Unbreaking) or [Mending](https://minecraft.wiki/w/Mending) to prolong how much they last.  
After making a talisman, click the "Open Accessories Screen" button in the top right corner of the character preview in your inventory GUI to wear it.  

<br>

## Conduit Necklace
Hurts [hostile aquatic mobs](https://github.com/the-drunken-cod/MobTalismans/wiki/Technical#hostile-aquatic) in the vicinity.  
By default this applies to [Drowned](https://minecraft.wiki/w/Drowned) and [Guardians](https://minecraft.wiki/w/Guardian), which will slowly take damage, as if the player was actually wearing a [Conduit.](https://minecraft.wiki/w/Conduit)  
Each damage tick will take 1 durability off the talisman.  
  
![Conduit Necklace Recipe](https://raw.githubusercontent.com/the-drunken-cod/MobTalismans/refs/heads/main/.github/assets/recipes/conduit_talisman.png)  
Tier 2 recipe - requires a [Refined Talisman Vessel](https://github.com/the-drunken-cod/MobTalismans/wiki/Talisman-Vessels#refined-talisman-vessel)

<br>

## Creeper Belt
Prevents nearby [Creepers](https://minecraft.wiki/w/Creeper) and [Charged Creepers](https://minecraft.wiki/w/Creeper#Charged_creeper) from doing block damage.  
When wearing this belt, any nearby Creeper will emit a puff of smoke, indicating its block-damaging properties have been removed, and taking 1 durability off the talisman. Upon explosion, the Creeper will only deal HP damage, not block damage.  
This property is persisted using the NBT key `NeoForgeData.mobtalismans:prevent_explosion_block_damage` (until the Creeper despawns).  
  
![Creeper Belt Recipe](https://raw.githubusercontent.com/the-drunken-cod/MobTalismans/refs/heads/main/.github/assets/recipes/creeper_talisman.png)  
Tier 2 recipe - requires a [Refined Talisman Vessel](https://github.com/the-drunken-cod/MobTalismans/wiki/Talisman-Vessels#refined-talisman-vessel)

<br>

## Enderman Anklet
Prohibits nearby [Endermen](https://minecraft.wiki/w/Enderman) from picking up blocks.  
When wearing this belt, any nearby Enderman will emit a puff of smoke, indicating they will no longer be able to pick up or place blocks.  
This will take 1 durability off the talisman per converted enderman.  
This property is persisted using the NBT key `NeoForgeData.mobtalismans:prevent_enderman_griefing` (until the Enderman despawns).  
  
![Enderman Anklet Recipe](https://raw.githubusercontent.com/the-drunken-cod/MobTalismans/refs/heads/main/.github/assets/recipes/enderman_talisman.png)  
Tier 2 recipe - requires a [Refined Talisman Vessel](https://github.com/the-drunken-cod/MobTalismans/wiki/Talisman-Vessels#refined-talisman-vessel)  
[Endermite Scales](https://github.com/the-drunken-cod/MobTalismans/wiki/Materials#endermite-scale) have a chance to drop when killing [Endermites.](https://minecraft.wiki/w/Endermite) The chance increases with each level of [Looting.](https://minecraft.wiki/w/Looting)  

<br>

## Silverfish Bangle
Converts nearby [infested blocks](https://minecraft.wiki/w/Infested_Block) to their non-infested variant, emitting a silverfish sound upon doing so and taking 1 durability off the talisman.  
  
![Silverfish Bangle Recipe](https://raw.githubusercontent.com/the-drunken-cod/MobTalismans/refs/heads/main/.github/assets/recipes/silverfish_talisman.png)  
Tier 1 recipe - requires a [Crude Talisman Vessel](https://github.com/the-drunken-cod/MobTalismans/wiki/Talisman-Vessels#crude-talisman-vessel)  
[Silverfish Scales](https://github.com/the-drunken-cod/MobTalismans/wiki/Materials#silverfish-scale) have a chance to drop when killing [Silverfish.](https://minecraft.wiki/w/Silverfish) The chance increases with each level of [Looting.](https://minecraft.wiki/w/Looting)  

<br>

## Phantom Cloak
Deters [phantoms](https://minecraft.wiki/w/Phantom), in the [same way a cat would.](https://minecraft.wiki/w/Cat#Behavior)  
Each swoop of a phantom targeting the player will take 1 durability and cancel the swoop.  
  
![Phantom Cloak Recipe](https://raw.githubusercontent.com/the-drunken-cod/MobTalismans/refs/heads/main/.github/assets/recipes/phantom_talisman.png)  
Tier 1 recipe - requires a [Crude Talisman Vessel](https://github.com/the-drunken-cod/MobTalismans/wiki/Talisman-Vessels#crude-talisman-vessel)
