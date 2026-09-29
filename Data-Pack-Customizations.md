# Data Pack Customizations

## Drinkable Items

Customizations for mods should be added to a ***.json*** file in ***~/data/{mod_id}/environment/drinkable/*** and have the name ***{item_id}.json*** [Example](https://github.com/wendall911/Homeostatic/blob/1.20.1/src/generated/resources/data/minecraft/environment/drinkable/apple.json)

Example (apple.json):
```
{
  "type": "minecraft:apple",
  "amount": 2,
  "effect_chance": 0.0,
  "effect_duration": 0,
  "effect_potency": 0,
  "saturation": 0.6
}
```

***Properties***
  * type - item id for drinkable item
  * amount - amount of hydration restored
  * effect_chance - chance of causing thirst effect (dirty water does this)
  * effect_duration - duration of effect
  * effect_potency - potency of effect
  * saturation - hydration saturation

## Drinkable Fluids

Customizations for mods should be added to a ***.json*** file in ***~/data/{mod_id}/environment/fluids/*** and have the name ***{fluid_id}.json*** [Example](https://github.com/wendall911/Homeostatic/blob/1.20.1/src/generated/resources/data/minecraft/environment/fluids/water.json)

Example (water.json):
```
{
  "amount": 1,
  "effect_chance": 0.2,
  "effect_duration": 200,
  "effect_potency": 45,
  "fluid": "minecraft:water",
  "saturation": 0.0
}
```

***Properties***
  * fluid - fluid id for drinkable fluid
  * amount - amount of hydration restored
  * effect_chance - chance of causing thirst effect (dirty water does this)
  * effect_duration - duration of effect
  * effect_potency - potency of effect
  * saturation - hydration saturation

## Block Radiation

Customizations for mods should be added to a ***.json*** file in ***~/data/{mod_id}/environment/block_radiation/*** and have the name ***{block_id}.json*** [Example](https://github.com/wendall911/Homeostatic/blob/1.20.1/src/generated/resources/data/minecraft/environment/block_radiation/blast_furnace.json)

Example (blast_furnace.json):
```
{
  "block": "minecraft:blast_furnace",
  "max_radiation": 1800.0
}
```

***Properties***
  * block - block id of radiation block
  * max_radiation - maximum radiation a block can produce, ***WARNING*** changing this to values above 10000 will have terrible gameplay results. Try to not change this to be like TAN, just go use that mod.

## Biome Category

Customizations for mods should be added to a ***.json*** file in ***~/data/{mod_id}/environment/biome_category/*** and have the name ***{biome_id}.json*** [Example](https://github.com/wendall911/ClimateSettings/blob/26.3/Common/src/generated/resources/data/minecraft/environment/biome_category/plains.json)

Example (plains.json):
```
{
  "biome": "minecraft:plains",
  "category": "PLAINS"
}
```

***Properties***
  * biome - biome id for target biome
  * category - [Biome Category](https://github.com/wendall911/ClimateSettings/blob/26.3/Common/src/main/java/climatesettings/common/biome/BiomeCategory.java#L48)

## Biome Type Data

Customizations for mods should be added to a ***.json*** file in ***~/data/{mod_id}/environment/biome_type_data/*** and have the name ***{biome_type}.json*** [Example](https://github.com/wendall911/ClimateSettings/blob/26.3/Common/src/generated/resources/data/climatesettings/environment/biome_type_data/plains.json)

New biome types cannot be added. Only existing types will be read in. All others will be defined as [missing](https://github.com/wendall911/ClimateSettings/blob/26.3/Common/src/generated/resources/data/climatesettings/environment/biome_type_data/missing.json)

Example (plains.json):
```
{
  "day_night_offset": 15.0,
  "humidity": 60.0,
  "is_frozen": false,
  "location": "climatesettings:plains",
  "season_variation": 40.0,
  "temperature": 0.774
}
```

***Properties***
  * day_night_offset - Double value that represents the temperature changes between night and day in number of Minecraft degrees. Internally is offset * Minecraft degree.
  * humidity - Double value that represents the humidity percentage. This is overridden and set to 20 when a specific biome of this type has precipitation set to SNOW.
  * is_frozen - Global value that offsets the entire biome temperature by 13 Minecraft degrees. (See NOTES below.)
  * season_variation - Double value that represents the temperature changes between early spring and latewinter in number of Minecraft degrees. Internally is variation * Minecraft degree.
  * temperature - Float that represents the biome temperature in Minecraft degrees. (See Notes below.)

***Notes***
Important values for biome type temperature calculation:
  - Minecraft degree: 0.022289157
  - Frozen offset: -0.31 Minecraft degrees
  - Snow offset: -0.446 Minecraft degrees

The temperature used internally in Homeostatic is in Minecraft degrees.

  - Convert Minecraft degrees to Fahrenheit
    - ({minecraft_degrees} / 0.5556) + 32
  - Convert Minecraft degrees to Celcius
    - (({minecraft_degrees} / 0.5556) + 32) - 25.27027027) / 44.86486486

When messing with these values, set debugEnabled to true in the common config. It will display the biome type used for the specific biome and some other useful information.
