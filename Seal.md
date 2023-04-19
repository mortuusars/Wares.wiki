## Seal

**Seals** are used on the **Sealed Delivery Agreements** and regular **Delivery Agreements** as a piece of decoration.
But they can also be used to expand the lore of your pack.

---

## Creation
To create a new seal, you'll need to create a resource pack and add texture(s) to the `assets/wares/textures/gui/seal/` folder.

**Name** of the texture is what defines the seal name in agreements data.
**_Default_** seal can be changed by the resource pack as well.

---

#### Seal texture consists of 4 elements, 48x48px each:
- Shadow
- String
- Base
- Logo

<img src="https://i.imgur.com/ipkIWS7.png" width="350"/>

Elements are stacked on top of each other to form a seal. 
This structure is used to add the depth effect to the **Sealed Delivery Agreement** inspect screen. Regular **Delivery Agreement** just combines them (Shadow is cut off to not extend beyond the paper).

But this exact structure is not required, of course. Feel free to experiment as you need.