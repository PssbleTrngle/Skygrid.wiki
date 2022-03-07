This mod includes support for various mods out of the box.  
There are 3 different types of support:

1. Support via [Block Tags](https://minecraft.fandom.com/wiki/Tag#Block_tags)
2. Support for specific blocks from a specific mod
3. Support for modded dimensions using a provided datapack

> You want support for a specific mod, that is not already support, feel free to open a feature request on the [issue tracker](https://github.com/PssbleTrngle/Skygrid/issues).  
> Until I get to it, you can always create support yourself by expanding the default configuration as described in [here](Skygrid-Configuration-Files)

## Support via Block Tags

As described in [here](https://github.com/PssbleTrngle/Skygrid/wiki/Skygrid-Configuration-Files#tag), skygrid generators can be configured to generate a [Block Tag](https://minecraft.fandom.com/wiki/Tag#Block_tags).  
Most of the tags used, like `#logs_that_burn` or `#forge:barrels/wooden` are used by mods to include their own blocks.  
For example the custom stone types from [Quark](https://quarkmod.net/) are included in `#base_stone_overworld` and probably any modded saplings are included in `#saplings`

## Support for specific mods

Some modded blocks are simply hard-coded into the default config files, like some storage blocks from [Quark](https://quarkmod.net/) or the [Abnormals Mods](https://www.teamabnormals.com/).  
If you are unsure wether or not a specific block is supported you can check the [default configurations](https://github.com/PssbleTrngle/Skygrid/tree/1.18.x/Common/src/generated/resources/data/minecraft/skygrid/dimensions) or use the website (*Coming Soon (hopefully)*)

## Support for modded dimensions

To enable support for a modded dimension, grab the respective datapack from [datapacks folder](https://github.com/PssbleTrngle/Skygrid/tree/1.18.x/datapacks) and add it to your worlds `datapacks` folder.

Datapacks are available for:
- *None for now, will come in the future*

> If you want to add support for a dimension yourself, see the [instructions](Managing-Dimensions#adding-a-configuration-for-an-existing-dimension)