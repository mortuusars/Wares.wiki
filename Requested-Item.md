Requested Item is defined exactly like vanilla item stacks - but with two differences: you can set them to an item tag (in additon to item id) and Count is not required for deserialization. NBT of an item can also be added - same as with ItemStacks.

### Examples:

`...requestedItems:[{id:"minecraft:emerald"}]...` - 1 Emerald<br>
`{id:"minecraft:emerald", Count: 4}` - 4 Emeralds<br>
`{id:"minecraft:emerald", Count: 4, display:{Name:'{"translate":"item.minecraft.diamond"}'}}` - 4 "Diamonds"<br>
`{id:"#minecraft:logs", Count: 4}` - 4 Logs of any kind _- note the `#` symbol in a tag definition_<br>
<br><br>
For Sealed Delivery Agreement's `requestedItems` see [Sealed Requested Item](https://github.com/mortuusars/Wares/wiki/Sealed-Requested-Item).