Sealed Agreement allows to randomize some of the elements of an agreement.
When opened - it is finalized in the regular Delivery Agreement.

### Structure:

- **_id_** - _string_ - Transfered as is.
- **_buyerName_** - _[TextProvider](https://github.com/mortuusars/Wares/wiki/Sealed-Delivery-Agreement#text-provider)_ - Randomly chooses a component.
- **_buyerAddress_** - _textProvider_ - Same as above.
- **_title_** - _textProvider_ - Same as above.
- **_message_** - _textProvider_ - Same as above.
- **_[Seal](https://github.com/mortuusars/Wares/wiki/Seal)_** - _string_ - Transfered as is.
- **_sealTooltip_** - _component_ - Text shown on seal mouse over. Not transfered.
- **_backsideMessage_** - _component_ - Text shown on the back of a letter (In the inspect screen). Not transfered.
- **_requested_** - _either **[LootTable path]** or **[List of ItemStack]**_ - Gets the list of items from a loot table or just transfers as is if list is provided.
- **_payment_** - _either **[LootTable path]** or **[List of ItemStack]**_ - Gets the list of items from a loot table or just transfers as is if list is provided.
- **_ordered_** - _**[Integer]** or **[[SteppedInt]](https://github.com/mortuusars/Wares/wiki/Stepped-Int)**_ - Finalized to a number.
- **_experience_** - _**[Integer]** or **[[SteppedInt]](https://github.com/mortuusars/Wares/wiki/Stepped-Int)**_ - Finalized to a number.
- **_deliveryTime_** - _**[Integer]** or **[[SteppedInt]](https://github.com/mortuusars/Wares/wiki/Stepped-Int)**_ - Finalized to a number.
- **_expiresInSeconds_** - _**[Integer]** or **[[SteppedInt]](https://github.com/mortuusars/Wares/wiki/Stepped-Int)**_ - Finalized to a number.

#### Note:
_expiresInSeconds_ - Is relative to when the player opens the Sealed Agreement. When opened - this time is multiplied by 20 (ticks) and combined with **current game time** to create an **_expireTimestamp_** for the Agreement.

As with the regular Agreement - all elements are optional and will have their default values if omitted.


## Text Provider

