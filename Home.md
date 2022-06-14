Welcome to the Custom Fluid Mixin wiki!
Custom Fluid Mixin is a mod that let you change or add via datapacks what a flowing fluid should generate when touching other fluids/blocks.

Fluid mixins are placed in `data/<namespace>/custom_fluid_mixin`.

As of 1.1.0 the mixins will show in JEI!
 
## Properties
* `type`: mixin type, can be "fluid_mixin" or "block_transform"
* `flowing`: the fluid tag that's flowing (tags require a # before the name). Mandatory
* `block_to_transform`: block or block tag that will transform when `flowing` block, flows near it. Mandatory for `type`: "block_transform"
* `blocks_nearby`: list of blocks or block tags nearby required for the result to apply. Requires at least one block for `type`: "fluid_mixin". Mandatory
* `result`: Mandatory
  * `type`: result type, can be "block", "explosion", "function". Mandatory
  * `block`: The block generated from the mixing. Mandatory for result `type`: "block"
  * `power`: The power of the explosion generated from the mixing. Mandatory for result `type`: "power"
  * `function`: The function to execute from the mixing. Mandatory for result `type`: "function"
  * `chance`: Chance for this result to happen.

## Example

Here's an example datapack: 
[ExampleDataPack_1.2.0.zip](https://github.com/Insane96/CustomFluidMixin/files/8781340/ExampleDataPack_1.2.0.zip)

Here's the jsons found in the Example DataPack:

### `block.json`
```json
{
    "type": "flowing_block",
    "flowing": "#minecraft:lava",
    "blocks_nearby": [
        "minecraft:diamond_block",
        "minecraft:beacon",
        "#minecraft:water"
    ],
    "result": {
        "type": "block",
        "block": "minecraft:diamond_ore"
    }
}
```

### `sand_to_glass.json`
```json
{
    "type": "block_transform",
    "flowing": "#minecraft:lava",
    "block_to_transform": "#minecraft:sand",
    "blocks_nearby": [
        "minecraft:magma_block"
    ],
    "result": {
        "type": "block",
        "block": "minecraft:glass"
    }
}
```

### `explosion.json`
```json
{
    "type": "flowing_block",
    "flowing": "#minecraft:lava",
    "blocks_nearby": [
        "minecraft:obsidian",
        "#minecraft:water"
    ],
    "result": {
        "type": "explosion",
        "power": 2
    }
}
```


### `function.json`
```json
{
    "type": "flowing_block",
    "flowing": "#minecraft:lava",
    "blocks_nearby": [
        "minecraft:wither_skeleton_skull",
        "minecraft:creeper_head",
        "minecraft:soul_sand"
    ],
    "result": {
        "type": "function",
        "function": "examplefluidmixin:summon_wither"
    }
}
```


### `summon_wither.mcfunction`
```mcfunction
fill ~-2 ~-2 ~-2 ~2 ~2 ~2 air
particle explosion_emitter ~ ~ ~
summon lightning_bolt ~ ~ ~
summon wither ~ ~ ~ {Invul:1}
```