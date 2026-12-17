### Last updated: 0.5.1

A collection of pyrellium's custom feature types

### `pyrellium:crack`

A variant of a geode, instead of making a sphere with a possible opening, cracks generate across the floor and are long and narrow.

Fields:

`layers` A geode layer config, see https://minecraft.wiki/w/Configured_feature for more info

`layer_thickness` A geode layer thickness config, same as above

`length` int provider, determines the length of the crack

`width` int provider, determines the maximum width of the crack

`depth` int provider, how deep the crack will go into the ground

`have_budding_blocks` boolean, whether to use budding blocks

`budding chance` float, range 0 to 1, the chance to generate a budding block in the inner layer

`bend_chance` float, range 0 to 1, the chance for the crack to bend (move a block left or right)


### `pyrellium:pair`

A collection of 2 placed features, placing both in the same spot, with the first one going first and the second going after

Fields:

`first_feature` A placed feature, can either be a reference string, or a completely new one

`second_feature` A placed feature, can either be a reference string, or a completely new one


### `pyrellium:pillar`

A version of the dripstone pillar feature, but with the ability to use any block. Works exactly the same besides that.

Unique fields:

`to_place` A block state provider, the block(s) to be used for the pillar


### `pyrellium:replace_wall`

Adds a small blob on a wall of a certain block (or blocks), will only affect the part of the wall that is exposed to air

Fields:

`target` A block target, a list of blocks that are valid to replace.

`provider` A block state provider, the block(s) to replace with

`radius` int provider, the radius of the replaced area


### `pryellium:spike`

A spike, really nothing else to say here...

Fields:

`direction` Direction, which way the spike faces, only accepts up or down

`height` int provider, the maximum height of the spike

`radius` int provider, the radius of the spike

`provider` A block state provider, the block(s) to use for the spike

`tip` A block state provider, the block(s) to use for the top blocks of the spike

`chance` float, range 0 to 1, the chance for a part of the spike to spawn with a tip


### `pyrellium:square`

Generates a square

Fields:

`width` int, range 0 to 16, the width of the square

`height` int, range 0 to 16, the height of the square

`provider` A block state provider, the block(s) to use for the square


### `pyrellium:wall_growth_block`

Places a single block, if the block is next to a wall and has the block states to be attached to the wall, will generate it attached.

Fields:

`to_place` A block state provider, the block(s) to place


## Tree features
Features that can be specifically inserted into the tree feature as either a trunk placer, foliage placer, or decorator

### `pyrellium:burning_trunk_placer`

A trunk placer used by the burning and shadewood trees, bends a little bit before splitting into branches

Fields:

`fork_height` int provider, range 1 to 32, the height at which the trunk will split into branches

`branch_count` int provider, range 1 to 4, the amount of branches to create

`bend_chance` float, range 0 to 1, the chance for each block of the tree to bend, until the branches split


### `pyrellium:hanging_vines`

A decorator that will hang block columns from the leaves, similarly to pale oak hanging moss.

Fields:

`chance` float, range 0 to 1, the chance a vine generates from a leaf block

`length` int provider, range 0 to 16, the length of the vine

`provider` A block state provider, the block(s) to use for the vine

`tip_provider` A block state provider, the block(s) to use for the tip of the vine

`min_offset` int provider, range 0 to 16, how many blocks down it needs to be from the center of the leaves to start generating

`max_offset` int provider, range 0 to 16, the max amount of blocks it can be down from the center before it stops trying to generate


### `pyrellium:weeping_foliage_placer`

Generates a somewhat bushy collection of leaves, with columns of leaves drooping downwards

Fields:

`chance` float, range 0 to 1, the chance for leaves to droop down from a bottom leaf block

`length` int provider, range 0 to 16, the length of the drooping columns


### `pyrellium:willow_foliage_placer`

Generates leaves used by the burning tree, has no unique fields


### `pyrellium:alter_surface`

A tree decorator that work similarly to vanilla's `alter_ground` decorator, but with the distinction to specify the block it can replace, instead of being hardcoded to be the `minecraft:dirt` tag

Fields:

`target` A block target, a list of blocks that are valid to replace

`provider` A block state provider, the block(s) to alter the surface with