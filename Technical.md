This page is directed at all the sweaty datapacker and modder nerds ;)  

<br>

## Block Tags
### Infested Blocks
`mobtalismans:infested`  
This block tag should include all blocks that can be infested by Silverfish.  
If you made a mod that adds additional blocks to be infested and wanna make sure it's compatible, just make sure they are added to `BLOCK_BY_HOST_BLOCK` in `net.minecraft.world.level.block.InfestedBlock` via Mixin.

<br>

## Item Tags
### Talismans
`mobtalismans:talismans`  
Includes every talisman.

<br>

### Talisman Vessels
`mobtalismans:talisman_vessels`  
Includes every talisman vessel.

<br>

## Entity Type Tags
### Hostile Aquatic
`mobtalismans:hostile_aquatic`  
Any mob on this list will be hurt by a [Conduit Necklace.](https://github.com/the-drunken-cod/MobTalismans/wiki/Talismans#conduit-necklace)

<br>

## Advancement Criteria
### Talisman Triggered
`mobtalismans:talisman_triggered`  
This advancement criterion will trigger every time a talisman applies its effect. It won't trigger immediately when worn.  
  
<details><summary>Example - click to expand</summary>

```json
{
    "parent": "minecraft:root",
    "display": {
        "icon": {
            "id": "mobtalismans:conduit_talisman",
            "count": 1
        },
        "title": {
            "translate": "advancements.mobtalismans.conduit_talisman.title"
        },
        "description": {
            "translate": "advancements.mobtalismans.conduit_talisman.description"
        }
    },
    "criteria": {
        "talisman_triggered": {
            "trigger": "mobtalismans:talisman_triggered",
            "conditions": {
                "input": {
                    "items": [
                        "mobtalismans:conduit_talisman"
                    ]
                }
            }
        }
    },
    "requirements": [
        [
            "talisman_triggered"
        ]
    ]
}
```
</details>

<br>

## Conditions
### Config Enabled
`mobtalismans:config_enabled`  
This condition can be passed the prop `config_key` set to one of the talismans (without the namespace), to check whether it was enabled in the config or not.  
This could be used in a `neoforge:conditions` block or elsewhere when modifying recipes.  
  
<details><summary>Example - click to expand</summary>

```json
{
    "neoforge:conditions": [
        {
            "type": "mobtalismans:config_enabled",
            "config_key": "conduit_talisman"
        }
    ],
    "type": "minecraft:crafting_shaped",
    "category": "building",
    "pattern": [
        "GGG",
        "GRG",
        "NCN"
    ],
    "key": {
        "G": {
            "tag": "c:ingots/gold"
        },
        "R": {
            "item": "mobtalismans:refined_talisman_vessel"
        },
        "N": {
            "tag": "c:nuggets/gold"
        },
        "C": {
            "item": "minecraft:conduit"
        }
    },
    "result": {
        "id": "mobtalismans:conduit_talisman"
    }
}

```
</details>
