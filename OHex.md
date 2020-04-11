# [Home](https://github.com/BenSmithers/MultiHex/wiki) > [Map Types](https://github.com/BenSmithers/MultiHex/wiki/Map-Types-Page) > [Overland](https://github.com/BenSmithers/MultiHex/wiki/Overland-Map-Type) > OHex

This is the [Hex](https://github.com/BenSmithers/MultiHex/wiki/Hex) implementation for the overland map type.

## Class Attributes
 - All [Hex](https://github.com/BenSmithers/MultiHex/wiki/Hex) attributes 

 - altitude (float, 0-1): altitude of hex. 

 - biodiversity (float, 0-1): unused

 - biome (string): misnomer! Holds the "climate" at the hex, set by the Climatizer. No relation to [Biomes](https://github.com/BenSmithers/MultiHex/wiki/Biome) or [Regions](https://github.com/BenSmithers/MultiHex/wiki/Region). Needs to be renamed. 

 - rainfall (float, 0-1): average rainfall on hex

 - temperature (float, 0-1): average temperature on hex

## Class Methods  
 - All [Hex](https://github.com/BenSmithers/MultiHex/wiki/Hex) Methods

 - rescale_color: changes the Hexes' fill color according to the altitude attribute. 

 - set_altitude: setter for the altitude attribute. Accepts int or float.

 - set_biodiversity: setter for the biodiversity attribute. Accepts int or float.

 - set_rainfall: setter for the rainfall attribute. Accepts int or float.

 - set_temperature: setter for the temperature attribute. Accepts int or float.