# [Home](https://github.com/BenSmithers/MultiHex/wiki) > Core

The `core.py` script defines the fundamental datatypes and functions needed by MultiHex.

## DataTypes

 - [Hex](https://github.com/BenSmithers/MultiHex/wiki/Hex). If a Hexmap were the universe, the Hex would be the nucleon. Hexes have dimension, but that's about it. Derived versions of the Hex add things like temperature and rainfall (or Hydrogen content?)! 

 - [Hexmap](https://github.com/BenSmithers/MultiHex/wiki/Hexmap). Arguably the most important datatype. It maintains catalogs of everything added to it. 

 - [Path](https://github.com/BenSmithers/MultiHex/wiki/path). These are series of Points; they are used for roads, rivers, trade routes, or any other kind of line-like thing. 

 - [Point](https://github.com/BenSmithers/MultiHex/wiki/Point). A pair of doubles with a few other operators added to support vector addition, inner products, etc. There are a few derived classes for N dimensional points. 

 - [Region](https://github.com/BenSmithers/MultiHex/wiki/Region). These are collections of Hexes _on a Hexmap_. They keep a list of HexIDs (the bounds of the Region) and maintain a perimeter (list of Points). 

## Functions

construct_id - 

deconstruct_id - 

load_map

save_map

## See also

 - Objects





