Packages are created by opening a Cardboard Box, placing items inside and packing it.<br>
They will store name of a player who packed it as a 'sender' and will display it on the tooltip. (Only in 1.1.0 and up)
<br><br>
Packages can also be used as simple loot-boxes by adding the `packedItems` tag to the Package NBT.<br>
`packedItems` can either be a _LootTable path_ or _List of ItemStack_.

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