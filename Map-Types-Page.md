# [Home](https://github.com/BenSmithers/MultiHex/wiki) > Map Types

## Default Map Type(s)

Just overland at the moment. More on this later.

## Creating Map Types

Both the Wiki and the code need work in this regard... 

## Layering 

Use this as a reference for choosing a proper Z-level when drawing labels, hexes, rivers, et cetera. 

* < 0 - Hexes. Hexes should be the lowest thing drawn. 
They create a completely opaque background to the map, and so care should be taken to not put anything behind them! 
Regardless, the entire negative space will be reserved for hexes for the possibility of hex-layering (and an isometric art style). 

* 0 - Default. Without specifying a z-value with `setZValue` method on a QScene item, it will be here. 

* 2-4: Paths. 

* 5-7: Entities. 

* 8-9: Region borders and color

* 10 - Outlines.

* 15 - Region Names

* 20 - Cursors.  