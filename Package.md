Packages are created by opening a Cardboard Box, placing items inside and packing it. They will store name of a player who packed it as a 'sender' and will display it on the tooltip.
Packages can also be used as simple loot-boxes by adding the _packedItems_ tag to the Package NBT.

_packedItems_ can either be a _[LootTable path]_ or _[List of ItemStack]_.

### Loot Table example:
`/give @s wares:package{packedItems:"minecraft:chests/simple_dungeon"}`
```json
{
  "packedItems": "minecraft:chests/simple_dungeon"
}
```

### Items example:
`/give @s wares:package{packedItems:[{id:"minecraft:emerald",Count:2},{id:"minecraft:rotten_flesh",Count:1}]}`
```json
{
  "packedItems": [
    {
      "id": "minecraft:emerald",
      "Count": 2
    },
    {
      "id": "minecraft:rotten_flesh",
      "Count": 1
    }
  ]
}
```