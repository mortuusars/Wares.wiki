*Added in version 1.2.4*

## There are now three conditions that can help you create custom Wares advancements for your modpack:
- `wares:batch_delivered`
- `wares:agreement_completed`
- `wares:agreement_expired`

All three are triggered from the **Delivery Table** when a corresponding event occurs.
When a player places or interacts with a **Delivery Table**, they are considered an `owner` of this table (you can confugure it to the last interacted player instead).<br>
When the event occurs, **Delivery Table** attempts to trigger corresponding condition on the `owner`. If `owner` is offline or not set, condition would not be triggered. This can be problematic in server scenarios, but shoudn't be an issue in singleplayer. <br>
*There is an option in config which will trigger the condition for closest player instead, if the owner is missing. (Disabled by default)*

They are identical in the structure and have these properties: 
- `agreement`
- `agreement_nbt`
- `location`

---

## Agreement Predicate
`agreement` - is a custom predicate that allows you to match properties of an agreement in the table. It has these properties:
- `id` - *string*
- `seal` - *string*
- `ordered` - *MinMaxBounds.Ints*
- `delivered` - *MinMaxBounds.Ints*
- `experience` - *MinMaxBounds.Ints*
- `delivery_time` - *MinMaxBounds.Ints*

*MinMaxBounds is vanilla number predicate which allows matching in range from min to max, or specific number.

## Nbt Predicate
`agreement_nbt`- is vanilla NbtPredicate that allows you to match Delivery Agreement item in table's agreement slot. Useful if you have custom nbt data in your agreement or Agreement Predicate does not have property you need.

## Location Predicate
`location` - is vanilla LocationPredicate that allows matching, you guessed it, location of the Delivery Table. Can be used to check dimension/biome/structure that the table is in, for example.