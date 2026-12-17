### Last update: 0.5.1

Pyrellium is extensively configurable, but some options are not always clearly available, this page is meant to combat that, and properly explain what all configuration does, and what quirks it might have.

# Config

The configuration file can be found at `/config/pyrellium.json5`
```json5 

{
  // Configuration options applying to blocks
  "blocks": {
    // Makes the vanilla bone item placeable
    // Has no effect on if the block can generate in the world
    "placeable_bones": true,
    // Makes the vanilla mushroom items placeable on walls
    // Has no effect on if the block can generate in the world
    "placeable_wall_mushrooms": true,
    // Determines if black ice gives powdered snow like freezing when standing on it
    "black_ice_freezing": true,
    // The upwards velocity gained by landing on a red bounceshroom
    // 1.0 correlates to about 4 blocks
    "red_bounceshroom_bounce": 1.0,
    // The upwards velocity gained by landing on a brown bounceshroom
    // 0.75 correlates to about 2.5 blocks
    "brown_bounceshroom_bounce": 0.75,
    // Strength of the explosion caused by disturbing a bomb plant
    // Value controls both the size and the damage
    "bomb_plant_explosion_strength": 1.0,
    // The status effect spores should give on contact
    "spores_effect": "minecraft:poison",
    // The time in ticks the status effect given by spores should be applied for
    // 20 ticks is 1 second
    "spores_effect_time": 100
  },
  // Configuration options applying to items
  "items": {
    // Strength of the explosion caused by a thrown bomb flower
    // Value controls both the size and the damage
    "bomb_flower_explosion_strength": 1.0,
    // Determines if players are able to share blocks marked by their opal spyglass to other players
    // Server config has control over this
    "opal_spyglass_block_sharing": true,
    // The amount the effects in 'mushroom_cap_effects' should be multiplied with when wearing the mushroom cap
    // 0.5 means they are halved
    "mushroom_cap_effect_multiplier": 0.5,
    // A list of effects that are affected by the mushroom cap
    "mushroom_cap_effects": [
      "minecraft:poison"
    ],
    // The radius the amethyst and opal arrow deal damage in when shattering
    "crystal_arrow_shatter_radius": 2,
    // The damage the amethyst and opal arrow deal when shattering
    "crystal_arrow_shatter_damage": 2
  },
  // Configuration options applying to entities
  "entities": {
    // The chance from 0 to 1 for a skeleton in the Nether to spawn holding either an Opal or Amethyst Arrow
    // Only applies to skeletons that spawn in the Nether
    "skeleton_crystal_arrow_chance": 0.05,
    "geodin": {
      // The likelihood of an entity to spawn
      // Higher numbers mean more likely, though is also dependent on spawn group
      // Setting this to 0 will prevent the entity from spawning at all
      "spawn_weight": 80,
      // The attributes of the mob
      // See https://minecraft.wiki/w/Attribute if you need more information
      "attributes": {
        "max_health": 16.0,
        "armor": 4.0,
        "movement_speed": 0.2
      },
      // The time in ticks a geodin needs to be stuck for to convert into block form
      "conversion_time": 1200
    }
  },
  // Configuration options applying to enchants
  "enchants": {
    "rebound": {
      // Maximum level of the enchantment
      // Setting this to 0 means it cannot appear in survival
      "max_level": 3,
      // The amount of velocity each level of the enchantment adds to the redirected entity
      "added_velocity_per_level": 0.2,
      // The range in blocks that you can redirect entities from
      // Due to fast movement and still needing to hit the hitbox,
      // this number can feel a lot lower than it actually is.
      "rebound_range": 6.0
    },
    "wind_rider": {
      // Maximum level of the enchantment
      // Setting this to 0 means it cannot appear in survival
      "max_level": 3,
      // The amount of upwards velocity each level of the enchantment adds to the base updraft velocity
      // Base value can be set with 'updraft_velocity'
      "added_updraft_velocity_per_level": 0.3,
      // The amount durability damage a single level adds when catching an updraft
      // Unenchanted durability damage is 1
      "added_durability_damage_per_level": 1
    },
    "glide": {
      // Maximum level of the enchantment
      // Setting this to 0 means it cannot appear in survival
      "max_level": 1
    }
  },
  // Configuration options for aspects that didn't really fit any other category
  "misc": {
    // The base amount of upwards velocity gained by catching an updraft
    // The wind rider enchant adds onto this
    "updraft_velocity": 1.2,
    // Whether players can catch updrafts while elytra flying
    // Also determines whether elytra can be enchanted with wind rider
    "elytra_catch_updrafts": true
  },
  // World generation features that apply to multiple biomes
  "global_features": {
    // Raises the nether height to 192
    // Will be ignored when another mod/datapack already changes the nether height
    "raised_nether_height": true,
    // Makes the ceiling of the nether 5 solid layers of bedrock, compared to one
    // Intended to discourage nether roof usage
    "thicker_bedrock_ceiling": true,
    // Whether to generate opal geodes across all nether biomes
    "opal_geodes": true,
    // Whether to generate patches of basalt iron ore in basalt all across the nether
    "basalt_iron_ore": true,
    // Whether to add magma blocks and blackstone rocks to 'colder' nether biomes
    "lava_lake_additions": true,
    // Whether to add fallen logs to crimson and warped forests
    "nether_forest_fallen_logs": true,
    // Whether to add occasional gilded blackstone in biomes with a lot of blackstone
    "gilded_blackstone_patches": true,
    // Whether to generate bones on the floor of soul sand valley
    "soul_sand_valley_bones": true,
    // Whether to add basalt vents across the basalt deltas
    "basalt_deltas_vents": true
  },
  // Configuration for the individual biomes Pyrellium adds
  "biomes": {
    "blackstone_springs": {
      // Whether to generate the biome in the world
      "enable_biome": true,
      // Whether to generate blackstone rocks in the deltas
      "generate_blackstone_rocks": true
    },
    "burning_grove": {
      // Whether to generate the biome in the world
      "enable_biome": true,
      // Whether to generate patches of pyrolilies on the floor
      // Does not affect the ability for pyrolilies to spawn from bone mealing amber nylium
      "generate_pyrolily": true
    },
    "crystal_forest": {
      // Whether to generate the biome in the world
      "enable_biome": true,
      // Whether to generate patches of amethyst and opal buds on the floor
      "generate_floor_crystals": true
    },
    "frostburn_valley": {
      // Whether to generate the biome in the world
      "enable_biome": true
    },
    "ghostly_woods": {
      // Whether to generate the biome in the world
      "enable_biome": true,
      // Whether to generate headstones on the floor. Can cause world gen lag
      "generate_headstones": true
    },
    "infested_valley": {
      // Whether to generate the biome in the world
      "enable_biome": true,
      // Whether to generate cobwebs and silk carpets on the floor
      "generate_floor_decorations": true,
      // Whether to generate hanging silk from the ceiling
      "generate_hanging_silk": true
    },
    "monolith_plains": {
      // Whether to generate the biome in the world
      "enable_biome": true,
      // Whether to generate bomb plants across the floor
      "generate_bomb_flowers": true,
      // Whether to generate the obsidian pillars
      "generate_monolith": true
    },
    "mushroom_wastes": {
      // Whether to generate the biome in the world
      "enable_biome": true,
      // Whether to generate spores in the air
      "generate_spores": true,
      // Whether to generate any of the wall mushrooms
      "generate_wall_mushrooms": true
    },
    "quartz_caverns": {
      // Whether to generate the biome in the world
      "enable_biome": true,
      // Whether to generate the smooth quartz spikes across the biome
      "generate_quartz_spikes": true,
      // Whether to generate cracks of rough and budding quartz
      "generate_quartz_cracks": true
    }
  },
  // Configuration options applying to compatibility between other mods
  // Will do nothing if the relevant mod is not installed
  "compatibility": {
    "curios": {
      // Whether apply the effects of Pyrellium equipment when in a Trinkets slot
      "apply_equipment_effects": true
    }
  }
}
```

# Datapack

There's a few configuration options that can be changed via datapack, these generally tend to be things that you really wouldn't change outside of modpack development and/or require existing technical knowledge

## Biomes
Pyrellium actually uses vanilla datapack defined biomes, with serveral things added later (which you can toggle in config), but for the options that aren't there, you can edit the biome files with a datapack. Of course this requires knowledge on how the biome files work. https://minecraft.wiki/w/Biome_definition and https://misode.github.io/worldgen/biome/ can help with that.

## Biome placement
Pyrellium actually custom defines biome placement in `worldgen/biome_noise` folder. Mod id does not matter, so use the one for your datapack. It works the same as adding it under noise in a dimension definition (https://minecraft.wiki/w/Dimension_definition), it is just isolated to a single biome, and safely merged with the other biome placement.

Example:
```json5
{
  // The biome that the parameters apply to
  // The file name doesn't matter, but you probably want to match it up with this
  "biome": "pyrellium:blackstone_springs",
  // Where the biome is placed according to minecraft's noise placement.
  // Vanilla nether biomes only use temperature, humidity, and offset.
  // See https://minecraft.wiki/w/World_generation#Biomes for more information.
  "parameters": {
    "temperature": -0.25,
    "humidity": 0,
    "continentalness": 0,
    "erosion": 0,
    "weirdness": 0,
    "depth": 0,
    "offset": 0.15
  }
}

```

## Features
Features, like biomes, are also entirely defined by vanilla datapack in pyrellium, the notable difference here, is that pyrellium adds some custom feature types as well you can use in datapack, which can be found in the Features part (https://github.com/Theawsomelamp/pyrellium/wiki/Feature-Types).


## Surface Rules
Similarly to biome noise, pyrellium seperates surface rules into its own file, this time found in `worldgen/surface_rules`. Like biome noise it will safely merge with the other surface rules, so for pyrellium only the mod-specific surface rules are defined (found [here](https://github.com/Theawsomelamp/pyrellium/blob/1.21.1/src/main/resources/data/pyrellium/worldgen/surface_rules/pyrellium.json))

## Gliding & Updrafts
For compatibility purposes, Pyrellium exposes parts of it's gliding and updraft systems to datapack

To define more updraft creating blocks, blocks can be added to the `updraft_blocks` tag, located in Pyrellium's block tag folder

To define more gliding items, items can be added to the `gliders` tag, located in Pyrellium's item tag folder.
To define more updraft catching items, items can be added to the `updraft_catchers` tag. The `gliders` tag is automatically added.

(1.21.1+)
To define more items that can be enchanted with wind rider, items can be added to the `wind_rider_enchantable` item tag. The glide enchantment works the same way, with the `glide_enchantable` item tag.

