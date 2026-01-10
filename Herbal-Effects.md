# Herbal Effects
- `mintyblends:extinguish`: Extinguishes the user if they are on fire.
- `mintyblends:heal`: Heals 2 health points (1 heart). Values can be modified in the config.
- `mintyblends:feed`: Restores a player's hunger bar by 2 nutrition and 0.8 saturation. Values can be modified in the config
- `mintyblends:convert_negative_to_positive`: Converts harmful potion effects to their helpful counterparts. See below for the conversions
- `mintyblends:convert_positive_to_negative`: Converts helpful potion effects to their harmful counterparts. See below as well
- `mintyblends:clear_negative`: Clears any harmful effect on the user.
- `mintyblends:clear_positive`: Clears any helpful effect on the user.
- `mintyblends:lower_sniffer_cooldown`: An item with the `mintyblends:herb` [component](https://github.com/mintynoura/mintyblends/wiki/Components#herb) and this Herbal Effect can be used on a Sniffer to lower their digging cooldown by half. A Censer with this effect will also apply it to any Sniffers in range.

# Potion Effect Conversions
Effect conversions can be added or removed using the config. Default effect conversions:

Regeneration <-> Poison

Speed <-> Slowness

Strength <-> Weakness

Resistance <-> [Rending](https://github.com/mintynoura/mintyblends/wiki/Status-Effects#rending)

Haste <-> Mining Fatigue

Luck <-> Bad Luck