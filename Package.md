Packages can be used as simple loot-boxes by adding the _packedItems_ tag to the Package NBT.

_packedItems_ can either be a _[LootTable path]_ or _[List of ItemStack]_.

### Loot Table example:
```json
{
  "packedItems": "minecraft:chests/simple_dungeon"
}
```

### Items example:
```json
{
  "packedItems": [
    {
      "id": "minecraft:emerald",
      "Count": 2
    },
    {
      "id": "minecraft:rotten_flesh"
    },
  ]
}
```