# Item Tags
- `mintyblends:blending_ingredients`: Items in this tag can be used for blending, applying their `mintyblends:herb` [component](https://github.com/mintynoura/mintyblends/wiki/Components#herb), SuspiciousStewIngredient, or ConsumeEffects to the Herbal Brew or Censer.
- `mintyblends:cat_loved`: Items in this tag can be used to tame Cats instantly, and will drop an item from the `minecraft:gameplay/cat_morning_gift` loot table. Can also be used to make Ocelots trust you instantly, and drop an item from the new `mintyblends:gameplay/ocelot_gift` loot table.
- `mintyblends:herbs`: Used for blending logic. Items in this tag will apply their SuspiciousStewIngredient effect to the result item.
- `mintyblends:herbal_leaves`: No usages, just for organization.
- `mintyblends:censers`: Used for Censer blending logic. Instances of CenserItem in this tag can be used as a valid Censer ingredient in the crafting recipe.

# Block Tags
- `mintyblends:herbs`: Used in the `minecraft:bee_growables` block tag. Instances of HerbBlock in this tag will occasionally spread when a bee drops pollen on them.
- `mintyblends:cureflower_grown_on`: Blocks in this tag will grow Cureflowers when a Nether flower is bonemealed.
- `mintyblends:rendflower_grown_on`: Blocks in this tag will grow Rendflowers when a Nether flower is bonemealed.

# Biome Tags
- `mintyblends:produces_purple_hortensia`: Biomes in this tag will produce Purple Hortensia when a crop is fully grown.
- `mintyblends:produces_pink_hortensia`: Biomes in this tag will produce Pink Hortensia when a crop is fully grown.
- `mintyblends:produces_blue_hortensia`: Biomes in this tag will produce Blue Hortensia when a crop is fully grown.

## World Generation Tags:
- `mintyblends:has_mint`: Biomes in this tag will generate Mint patches.
- `mintyblends:has_catnip`: Biomes in this tag will generate Catnip patches.
- `mintyblends:has_medicinal_herb`: Biomes in this tag will generate Medicinal Herb patches.
- `mintyblends:has_culinary_herb`: Biomes in this tag will generate Culinary Herb patches.
- `mintyblends:has_sagebrush`: Biomes in this tag will generate Sagebrush patches.

# Entity type tags
- `mintyblends:ignores_censer`: Living entities in this tag are unaffected by Censers.