Pyrellium is extensively configurable, but it might not always be as clear what each config option does, this page is meant to combat that, and properly explain what each config option does, and what quirks it might have.

# `biomes`
Each config option functions the same way in this section, simply determining if the biome can generate in the world.

**Note:** Better Nether ignores this part of the config, it doesn't take vanilla worldgen into account, and adds biomes bases on the inclusion in the `is_nether` worldgen tag. This can be manually overridden as shown in [Issue #2](https://github.com/Theawsomelamp/pyrellium/issues/2).


# `features_global`
This section is for mod features that effect more that effect more than one biome, and generally most config options tend to work slightly different from eachother here.

`192_block_nether_height`: determines if pyrellium should make the nether be 192 blocks tall instead of 128, this also effects the shape of the nether slightly to account for the extra 64 blocks. Setting this to false will just return the vanilla nether shape. If another mod/datapack also effects the height/shape of the nether, this option will be ignored in favour of letting the other mod take charge and avoiding compatibility issues.

`gilded_blackstone_patches`: determines for any biome that has surface exposed blackstone, if there should be a small chance for some blocks to be gilded blackstone instead

`lava_lake_additions`: general wrapper option for any changes made to the lava lakes by pyrellium, most notably the magma blocks and blackstone rocks on the surface in "colder" biomes

`nether_forest_fallen_logs`: determines if the crimson and warped forests should contain fallen logs of their respective trees, good chance this doubles up with other mods/datapacks that also do this

`opal_geodes`: determines if opal geodes should generate across the nether

`thicker_bedrock_ceiling`: determines if pyrellium should increase the amount of layers of full blocks of the bedrock ceiling from 1 to 5. This is generally a soft prevention method for using the nether roof, so in case you do plan on using that, this is a good one to turn off.


# `features_biome`
Any biome specific mod feature that only targets an addition to a specific biome, most of these only affect the pyrellium added biomes. Each option also begins with which biome it affects.

`blackstone_springs_blackstone_rocks`: determines if the blackstone rocks should be added to the deltas in blackstone springs. This option will not affect the `lava_lake_additions` config option and vice versa, despite also adding blackstone rocks as it specifically only targets the deltas.

`burning_grove_pyrolily`: determines if pyrolilies should be naturally generated in the burning grove, this does not affect if the flower can be gotten from bone mealing amber nylium.

`crystal_forest_floor_crystals`: determines if the amethyst and opal crystals of all growth stages should generate.

`ghostly_woods_headstones`: determines if headstones naturally generate in the ghostly woods, if your game gets laggier in and around the ghostly woods, it might be this causing it.

`infested_valley_floor_decorations`: determines if cobwebs and silk carpets should be placed on the floor of the infested valley.

`infested_valley_hanging_silk`: determines if hanging silk should generate from the ceiling in the infested valley.

`monolith_plains_bomb_flowers`: determines if the bomb flowers spawn in monolith plains, the explosions of these can be a cause for lag, and jumpscares as they can be activated by any entity.

`monolith_plains_monolith`: determines if monoliths should generate in monolith plains, this is one of the more resource intensive worldgen additions, and disabling it might lead to improvements regarding worldgen speed

`mushroom_wastes_spores`: determines if spores generate in mushroom wastes

`mushroom_wastes_wall_mushrooms`: determines if wall mushrooms should generate in mushroom wastes

`quartz_caverns_spikes`: determines if the large smooth quartz spikes should generate in quartz caverns

`soul_sand_valley_bones`: determines if the placeable bones should generate across soul sand valley, this is the only biome specific addition to a vanilla biome


# `blocks`:
Adjusts some values of certain blocks, quite limited at the moment, though is sure to expand when more complex blocks get added. These are also the only config options that can be edited on the fly. It is recommended to sort out the others before making any sort of permanent world.

`bomb_flower_explosion_strength`: determines how large and damaging the explosion from the bomb plants and flowers should be, defaults to 1, value doesn't exactly correlate directly to damage, so it might be a bit of trial and error to find a value that works here

`brown_bounceshroom_bounce`: determines the upwards velocity added when jumping on a brown bounceshroom, defaults to 0.75. Similar to bomb flowers, lacking a direct correlation to blocks, so trial and error may be needed here as well

`red_bounceshroom_bounce`: separate config option for the red bounceshroom, same deal as the brown one, defaults to 1.