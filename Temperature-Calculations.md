# Temperature Calculations

Temperature calculations are complex and require a deep understanding of how the human body maintains temperature. The following is an overview of the basic concepts.

## Environment Temperature

Current environment temperature (Where player is located) has many factors, not just raw biome temperature. When calculating environment information, several pieces of information are gathered to determine environment temperature.

1. Check if player is underground or sheltered
    1. Underground
        1. Checks if player has at least three blocks above them for the surrounding 12 blocks in each direction.
        1. Only valid if in Overworld biome -- TODO: Add dimentions to a registry that check underground. This is hardcoded now to not be calculated in Nether and The End
    1. Sheltered
        1. Checks block above and the surrounding two blocks in each direction.
    1. If player is underground or sheltered, consider the area around the player an "underground" biome and add it in for smoothing
1. Biome Temperature Calculated
    1. If player is underground, only set biome temperature to current underground biome (no smoothing)
    1. Smooth biome data from surrounding biomes
        1. Gather biome average temperature in the surrounding 3 chunk range. (Biome Smoothing)
            1. Uses height adjusted temperature. (Colder above level 80)
            1. Apply season adjusted temperature if using a seasons mod
        1. Gather average humidity in the surrounding 3 chunk range. (Biome Smoothing)
            1. Only enabled if RULE_WEATHER_CYCLE is true.
            1. Humidity is affected by how close the next/last rain is/was, or if it is actively raining.
1. Calculate Radiation
    1. Block Radiation
        1. Checks all blocks in the surrounding 12 block radius for radiation.
        1. Reduces radiation if source is obscured by blocks.
        1. Values are reduced based on distance.
        1. Heat rises, so heat sources above player are only calculated for three blocks above.
        1. Radiation is reduced based on the amount of liquid a player is currently immersed in.
    1. Sun Radiation
        1. Calculated by sun angle in sky and current player position
1. Calculate temperature surrounding player
    1. If player not submerged (not under water)
        1. If player is sheltered or underground
           1. Calculation is ([Heat Index](#heat-index) * 0.7) + ([Black Globe Temperature](#black-globe-temperature) * 0.3)
        1. Normal air temperature conditions
           1. Calculation is ([Heat Index](#heat-index) * 0.7) + ([Black Globe Temperature](#black-globe-temperature) * 0.3) + ([Dry Temperature](#dry-temperature) * 0.1)
    1. If player is submerged or partially submerged in water
       1. If submerged uses [Water Temperature](#water-temperature)
       1. If partially submerged uses ([Water Temperature](#water-temperature) * 0.7) + ({Normal Air Temperature} * 0.3)

### Heat Index

Heat Index is a complex calculation that combines air temperature and relative humidity to produce a "Feels Like" temperature. This was done extracting the calculation from the [Heat Index Calculator](https://www.wpc.ncep.noaa.gov/html/heatindex.shtml) provided by the National Weather Service.

### Black Globe Temperature

Since there isn't real weather in Minecraft (stuff like wind) we use a simulated model for estimating the Black Globe temperature. This is based on the excellent research published in [https://rmets.onlinelibrary.wiley.com/doi/full/10.1002/met.1631](https://rmets.onlinelibrary.wiley.com/doi/full/10.1002/met.1631)

The math is (0.01498 * radiation) + (1.184 * [Dry Temperature Celcius](#dry-temperature)) - (0.0789 * ({Relative Humidity} / 100)) - 2.739;

### Dry Temperature

Dry temperature is the average of all smoothed biome temperatures multiplied by a day / night offset. Day/night offset is part of the biome category data, and sets the temperature differences between day and night in different biome types. Day/night offsets are important to simulate radiation loss from sun exposure during the day.

### Water Temperature

Base water temperature is set to 55°F or 13°C.

1. If [Dry Temperature](#dry-temperature) is at or above Parity (75°F or 24°C) a water temperature increase is applied
    1. Increase calculation is 0.1 + ((1 - {Water Volume} * 0.35)
    1. Water temperature is {base water temperature} + (({Dry Temperature} - {Parity}) * {increase}
1. If Dry Temperature is below Parity
    1. Water temperature is the minimum of ({Parity} - {Dry Temperature}) * 0.5 ***OR*** 28.5°F/-2°C

## Body Temperature

Body temperature mechanic is an attempt to emulate Homeostasis.

Body temperature has three core parts:
1. Wetness
1. Skin Temperature
1. Core Temperature

As environment variables change, core temperature (Shown in HUD) is updated.

TODO: Add math and change characteristics for calculating body temperature