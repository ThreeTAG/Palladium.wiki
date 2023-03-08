# Setup

To create custom items using addonpacks, you have to create a file for them in `addon/<namespace>/items/<item ID>.json`.
After that check the items.html (in mods/documentation/palladium) file for all the settings you can add onto your item, this wiki page will not cover them.


# Required assets
If you load the game up now, you will notice that your item has no model/texture. To provide that you need to create following file:  
`assets/<namespace>/models/item/<item ID>.json`
```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "test:item/example_item"
  }
}
```
`test:item/example_item` would be the path to your item texture.
