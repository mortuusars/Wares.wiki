Sealed Agreement allows to randomize some of the elements of an agreement.
When opened - it is finalized in the regular Delivery Agreement.

### Structure:

- **_id_** - _string_ - Transfered as is.
- **_buyerName_** - _[TextProvider](https://github.com/mortuusars/Wares/wiki/Sealed-Delivery-Agreement#text-provider)_ - Randomly chooses a component.
- **_buyerAddress_** - _textProvider_ - Same as above.
- **_title_** - _textProvider_ - Same as above.
- **_message_** - _textProvider_ - Same as above.
- **_[seal](https://github.com/mortuusars/Wares/wiki/Seal)_** - _string_ - Transfered as is.
- **_sealTooltip_** - _component_ - Text shown on seal mouse over. Not transfered.
- **_backsideMessage_** - _component_ - Text shown on the back of a letter (In the inspect screen). Not transfered.
- **_requested_** - _either **[LootTable path]** or **[List of ItemStack]**_ - Gets the list of items from a loot table or just transfers as is if list is provided.
- **_payment_** - _either **[LootTable path]** or **[List of ItemStack]**_ - Gets the list of items from a loot table or just transfers as is if list is provided.
- **_ordered_** - _[Integer] or [[Stepped Int]](https://github.com/mortuusars/Wares/wiki/Sealed-Delivery-Agreement#stepped-int)_ - Finalized to a number.
- **_experience_** - _[Integer] or [[Stepped Int]](https://github.com/mortuusars/Wares/wiki/Sealed-Delivery-Agreement#stepped-int)_ - Finalized to a number.
- **_deliveryTime_** - _[Integer] or [[Stepped Int]](https://github.com/mortuusars/Wares/wiki/Sealed-Delivery-Agreement#stepped-int)_ - Finalized to a number.
- **_expiresInSeconds_** - _[Integer] or [[Stepped Int]](https://github.com/mortuusars/Wares/wiki/Sealed-Delivery-Agreement#stepped-int)_ - Finalized to a number.

#### Note:
_expiresInSeconds_ - Is relative to when the player opens the Sealed Agreement. When opened - this time is multiplied by 20 (ticks) and combined with **current game time** to create an **_expireTimestamp_** for the Agreement.

As with the regular Agreement - all elements are optional and will have their default values if omitted.


## Text Provider


## Stepped Int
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
