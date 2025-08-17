Recipe type ID: `mintyblends:kettle_brewing`

Fields:
- `ingredients`: An Array list of ingredients, similar to vanilla's shapeless crafting, but with a maximum size of 4.
- `container`: The ItemStack required to be in the cup slot. Defaults to a Water Bottle when undefined.
- `brewing_time`: Integer amount of ticks for the brewing time. Defaults to `200` when undefined.
- `result`: The outputted ItemStack.