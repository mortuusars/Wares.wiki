Sealed Agreement allows to randomize some of the elements of an agreement.
When opened - it is finalized to the regular Delivery Agreement.



### Structure

Agreement data is stored in NBT of a Sealed Delivery Agreement item. You can see example by using an in-game command `/wares give sealedAgreementExample` <br>
Relevant class: `wares.data.agreement.SealedAgreement`

- `id` - _string_ - Transfered as is.
- `buyerName` - _either [Component] or [List of WeightedComponent]_.
- `buyerAddress` - _either [Component] or [List of WeightedComponent]_.
- `title` - _either [Component] or [List of WeightedComponent]_.
- `message` - _either [Component] or [List of WeightedComponent]_.
- [`seal`](https://github.com/mortuusars/Wares/wiki/Seal) - _string_ - Transfered as is.
- `sealTooltip` - _component_ - Text shown on seal mouse over. Not transfered.
- `backsideMessage` - _component_ - Text shown on the back of a letter (In the inspect screen). Not transfered.
- `requested` - _either **[LootTable path]** or **[List of [Sealed Requested Items](https://github.com/mortuusars/Wares/wiki/Sealed-Delivery-Agreement#sealed-requested-item)]**_ - Gets the list of items from a loot table or just transfers as is if list is provided.
- `payment` - _either **[LootTable path]** or **[List of ItemStack]**_ - Gets the list of items from a loot table or just transfers as is if list is provided.
- `ordered` - _[Integer] or [[Stepped Int]](https://github.com/mortuusars/Wares/wiki/Sealed-Delivery-Agreement#stepped-int)_ - Finalized to a number.
- `experience` - _[Integer] or [[Stepped Int]](https://github.com/mortuusars/Wares/wiki/Sealed-Delivery-Agreement#stepped-int)_ - Finalized to a number.
- `deliveryTime` - _[Integer] or [[Stepped Int]](https://github.com/mortuusars/Wares/wiki/Sealed-Delivery-Agreement#stepped-int)_ - Finalized to a number.
- `expiresInSeconds` - _[Integer] or [[Stepped Int]](https://github.com/mortuusars/Wares/wiki/Sealed-Delivery-Agreement#stepped-int)_ - Finalized to a number.

#### Note:
_expiresInSeconds_ - Is relative to when the player opens the Sealed Agreement. When opened - this time is multiplied by 20 (ticks) and combined with **current game time** to create an **_expireTimestamp_** for the Agreement.

As with the regular Agreement - all elements except `requested` and `payment` are optional and will have their default values if omitted.

### Example:
`/give @s wares:sealed_delivery_agreement{title:'{"text":"A Great Deal"}',requested:[{id:"minecraft:stick",Count:{min:4,max:16,step:4}}],payment:[{id:"minecraft:emerald",Count:1}],ordered:10}`

---

# Stepped Int
Simple integer provider that allows snapping to nearest step value. 

When sealed agreement is finalized into a regular agreement - value from a SteppedInt will be chosen at random (within min-max bounds) and rounded up to a step, but not larger than a max value.

<br>

Given the **SteppedInt** [__min = 2, max = 14, step = 4__] 
- if random value chosen to be **9** - it will be rounded to **12** as it is the next "step" from 8. 
- if random value chosen to be **13** - it will be rounded to **16** as it is the next "step" from 12. **BUT** it is then clamped to the _max_ value and we get **14** as the result.

Possible values for the example above would be: [4, 8, 12, 14].
<br>

### Example json
```json
{
  "min": 2,
  "max": 14,
  "step": 4
}
```
_step_ is optional. If omitted - it is defaulted to **1**.

---

# Sealed Requested Item

Sealed Requested Item is mostly the same as [Requested Item](https://github.com/mortuusars/Wares/wiki/Delivery-Agreement#requested-item) but with one small difference - `Count` can also be defined as a [Stepped Int](https://github.com/mortuusars/Wares/wiki/Sealed-Delivery-Agreement#stepped-int) in addition to a regular number.

### Examples:
`{id:"minecraft:emerald", Count:{min:4,max:16,step:4}}` - 4/8/12/16 Emeralds
<br><br>
For regular Delivery Agreement's `requestedItems` see [Requested Item](https://github.com/mortuusars/Wares/wiki/Delivery-Agreement#requested-item).
