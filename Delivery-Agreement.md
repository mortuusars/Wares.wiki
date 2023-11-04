### **Agreement is static, realized contract. If you need to randomly define deals - see [Sealed Agreement](https://github.com/mortuusars/Wares/wiki/Sealed-Delivery-Agreement)**

<br>

## Basics
**Agreements** is an essential part of deliveries. They describe in full detail what items will be traded for what, how many deliveries there can be, and how many time you have for delivering all packages.
<br>

## Structure

**Agreement** data is stored in **NBT** of a **Delivery Agreement** item. You can see **example** by using an in-game command<br>
`/wares give agreementExample`<br>
If you know java, I think it shouldn't be hard to understand how everything works from the code.<br>
Relevant class: `wares.data.agreement.Agreement`

If not - here is the list of elements:

- **_id_** - _string_ - Used to detect specific agreements in quests, for example. _Default: empty string_
- **_buyerName_** - _component_ - Displayed with the message and on seal mouse over. Supports styling. _Default: empty component_
- **_buyerAddress_** - _component_ - Displayed with the message and on seal mouse over. Supports styling. _Default: empty component_
- **_title_** - _component_ - Displayed in the very center of an Agreement. Supports styling. _Default: empty component_
- **_message_** - _component_ - Displayed in the very center of an Agreement. Supports styling. _Default: empty component_
- **_[seal](https://github.com/mortuusars/Wares/wiki/Seal)_** - _string_ - Seal name that will be used. _Default: "default"_
- **_requestedItems_** - list of [Requested Item](https://github.com/mortuusars/Wares/wiki/Requested-Item) - Items that you'll need to deliver.
- **_paymentItems_** - list of ItemStack - Items that you'll receive.
- **_ordered_** - Total number of deliveries. **0 means infinite** (cannot be completed). _Default: 0_
- **_delivered_** - How many packages were delivered. When _delivered_ reaches _ordered_ - agreement is considered complete. _Default: 0_
- **_experience_** - Points of experience that will be dropped when last package is delivered and agreement is completed. _Default: 0_
- **_deliveryTime_** - Time in ticks for one delivery. Overrides value set in config. _Default: 0 (Will use value from config)_
- **_expireTimestamp_**[*](#expiretimestamp) - Level time in ticks at which agreement will expire. By default it will never expire. _Default: -1_

All elements, except `requestedItems` and `paymentItems`, are optional.<br>
If `paymentItems` is set to `id:"minecraft:air"` - Items will be consumed without payment.
Otherwise, if `requestedItems` is set to `id:"minecraft:air"` - you'll be receiving items for free.

#### Example:
`/give @s wares:delivery_agreement{title:'{"text":"A Great Deal"}',requestedItems:[{id:"minecraft:stick",Count:2}],paymentItems:[{id:"minecraft:emerald",Count:1}],ordered:10}`

---

### Requested Item
Requested Item is defined exactly like vanilla item stacks - but with several differences: you can set them to an item tag (in additon to item id), Count is not required for deserialization and they have additional field - 'TagMatching'.

##### TagMatching
To control how nbt tag of items are compared - you set TagMatching field to one of the following:
- _ignore_ - nbt tag does not matter
- _weak_ - item should have specified nbt tags (can have other)
- _strong_ - item nbt should be equal to the specified one (can not have other tags. only the ones specified)

This field is optional and by default it is set to '_weak_'.
<br>
### Examples:

`...requestedItems:[{id:"minecraft:emerald"}]...` - 1 Emerald<br>
`{id:"minecraft:emerald", Count: 4}` - 4 Emeralds<br>
`{id:"minecraft:emerald", Count: 4, tag:{display:{Name:'{"translate":"item.minecraft.diamond"}'}}}` - 4 "Diamonds"<br>
`{id:"#minecraft:logs", Count: 4}` - 4 Logs of any kind _- note the `#` symbol in a tag definition_<br>
`{id:"minecraft:iron_pickaxe", Count: 1, tag:{"Damage":0}, TagMatching:"strong"}` - accept only undamaged Iron Pickaxes.
<br><br>
For Sealed Delivery Agreement's `requested` see [Sealed Requested Item](https://github.com/mortuusars/Wares/wiki/Sealed-Delivery-Agreement#sealed-requested-item).

---

###### expireTimestamp
Timestamp is relative to the world creation. It is possible that by the time player finds your agreement - it will already be expired.<br>
If you want to create agreements that expire relative to the time player opens it at - use [Sealed Delivery Agreement](https://github.com/mortuusars/Wares/wiki/Sealed-Delivery-Agreement).
