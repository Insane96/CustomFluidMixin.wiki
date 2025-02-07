Welcome to the Custom Fluid Mixin wiki!
Custom Fluid Mixin is a mod that let you change or add via datapacks what a flowing fluid should generate when touching other fluids/blocks.

Fluid mixins are placed in `data/<namespace>/custom_fluid_mixin`.
 
# Definition
Fields are mandatory unless specified
* `type`: mixin type, can be ["flowing_block"](#fields-for-flowing_block) or ["block_transform"](#fields-for-block_transform)
* `flowing`: the **fluid tag** (e.g. don't use "minecraft:water", use "#minecraft:water") that's flowing
* `blocks_nearby`: list of blocks or block tags nearby required for the result to apply. Requires at least one block. Must use **fluid tags** for fluids
* `fizz`: If the fizz animation will be played (sound + particles)
* [`result`](#result): Object that contains data about what's gonna happen when the mixin succeeds
* `jei_only`: If true will make the transformation will only show on JEI and not happen in the world. Useful if the transformation is already added by other mods and you want to add the mixin to JEI

## Fields for "flowing_block"
No specific fields

## Fields for "block_transform"
* `block_to_transform`: block or block tag that will transform when `flowing` block, flows near it

## Result
* `type`: result type, can be "block", "explosion", "function"
* `chance`: Chance for the mixin to succeed

### "blocks" result
* `blocks`: The block generated from the mixing or a list of blocks with weights.

### "explosion" result
* `explosion_power`: The power of the explosion generated from the mixing
* `fire`: If the explosion generates fire

### "function" result
* `function`: The function to execute from the mixing

## Example
### Example Data Pack
[ExampleDataPack-1.5.1.zip](https://github.com/user-attachments/files/18631769/ExampleDataPack-1.5.1.zip)

### `blocks` example
80% chance for stone, 20% for diamond ore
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
        "type": "blocks",
        "blocks": [
            {
                "block": "minecraft:stone",
                "weight": 4
            },
            {
                "block": "minecraft:diamond_ore",
                "weight": 1
            }
        ]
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
        "type": "blocks",
        "blocks": "minecraft:glass"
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
        "explosion_power": 2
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