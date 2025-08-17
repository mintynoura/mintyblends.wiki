# Herb 
ID: `mintyblends:herb`

Applies the specified Herbal Effect when consumed.

Fields:
- `herbal_effect`: A Herbal Effect ID. Defaults to `mintyblends:empty` when undefined.

# Herbal Brew
ID: `mintyblends:herbal_brew`

Applies the specified Herbal Effects, potion effects, and shows ingredients on a tooltip.

Fields:
- `herbal_effects`: An Array list of Herbal Effect IDs.
- `potion_effects`: An Array list of Status Effect Instances, similar to the `custom_effects` field of the `minecraft:potion_contents` component.
- `ingredients`: An Array list of translation strings to show in the tooltip.


# Censer Contents
ID: `mintyblends:censer_contents`

Component for CenserItems, applies the specified Herbal Effects, potion effects, and ConsumeEffects in a range around the user.

Fields:
- `range`: The radius of the censer in blocks. Must be a positive float.
- `herbal_effects`: An Array list of Herbal Effect IDs.
- `potion_effects`: An Array list of Status Effect Instances, similar to the `custom_effects` field of the `minecraft:potion_contents` component.
- `ingredients`: An Array list of translation strings to show in the tooltip.
- `consume_effects`: An Array list of ConsumeEffects to apply, similar to the `on_consume_effects` field of the `minecraft:consumable` component.