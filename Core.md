# [Home](https://github.com/BenSmithers/MultiHex/wiki) > Core

The `core.py` script defines the fundamental datatypes and functions used by MultiHex. These tend to be generic versions; map-specific datatypes should be implemented using these as parent classes. 

## DataTypes

 - [Hex](https://github.com/BenSmithers/MultiHex/wiki/Hex). If a Hexmap were the universe, the Hex would be the nucleon. Hexes have dimension, but that's about it. Derived versions of the Hex add things like temperature and rainfall (or Hydrogen content?)! 

 - [Hexmap](https://github.com/BenSmithers/MultiHex/wiki/Hexmap). Arguably the most important datatype. It maintains catalogs of everything added to it. 

 - [Path](https://github.com/BenSmithers/MultiHex/wiki/path). These are series of Points; they are used for roads, rivers, trade routes, or any other kind of line-like thing. 

 - [Point](https://github.com/BenSmithers/MultiHex/wiki/Point). A pair of doubles with a few other operators added to support vector addition, inner products, etc. There are a few derived classes for N dimensional points. 

 - [Region](https://github.com/BenSmithers/MultiHex/wiki/Region). These are collections of Hexes _on a Hexmap_. They keep a list of HexIDs (the bounds of the Region) and maintain a perimeter (list of Points). 

## Functions

 - de/construct_id - these special functions are used as intermediates for identifying Hexes from positions on the map. The construct_id function takes a grid coordinate (x,y) and grid specifier (see [HexID](https://github.com/BenSmithers/MultiHex/wiki/HexIDs)), and returns a HexID. The deconstruct_id function takes a HexID and returns a tuple: grid coordinates and a grid specifier. 

 - load_map - de-pickles a Hexmap into a Python instance. 

 - save_map - pickles a Hexmap instance to disk. 

## See also

 - [Objects](https://github.com/BenSmithers/MultiHex/wiki/Objects)

 - [Map Types](https://github.com/BenSmithers/MultiHex/wiki/Map-Types-Page)





