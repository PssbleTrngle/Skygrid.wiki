Every dimension can be configured to generate a skygrid.
There are several default configurations, including the [vanilla dimensions](https://github.com/PssbleTrngle/Skygrid/tree/1.18.x/Common/src/generated/resources/data/minecraft/skygrid/dimensions).

Additional or modified configurations can be included using [Datapacks](https://minecraft.fandom.com/wiki/Data_pack).

For example the configuration for the dimension `somemod:thedimensions` would be placed at
`data/somemod/skygrid/dimensions/thedimension.xml`

## XML Syntax

These config files are XML files with the `<dimension>` element as a root tag.
The value of the property `replace` defines, how duplicate config files with this ID will be handled.
If `false`, they will be merged, if `true`, the last one replaces the previous, similar to [JSON Format of tag files](https://minecraft.fandom.com/wiki/Tag).

The `<blocks>` element contains a list of [Block Providers](#block-providers) to be generated.
The `<loot>` element contains a list loot tables that are generated in chests & other containers.
The `<mobs>` element contains a list of mobs that will be placed in generated spawners.

All of the above's children elements have the `weight` attribute, which defaults to `1.0`.
This value is a decimal point number defining the probability. An element with a weight of `3.0` is 2 times more likely to occur than one with a weight of `1.5`.

```xml
<dimension replace="false" >
   <blocks>
      <block id="clay" />
      <!-- More block providers -->
   </blocks>
   <loot>
      <table id="chests/spawn_bonus_chest" weight="2.0" />
      <!-- More loot tables -->
   </loot>
   <mobs>
      <mob id="minecraft:creeper" />
      <mob id="ghast" weight="0.1" />
      <!-- More mobs -->
   </mobs>
</dimension>
```

## Block Providers

## Extras

## Property Transformers