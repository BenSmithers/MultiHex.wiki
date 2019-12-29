# [Home](https://github.com/BenSmithers/MultiHex/wiki) > [Core](https://github.com/BenSmithers/MultiHex/wiki/Core) > Region

## Overview

These are generic collections of Hexes.

Constructor is called with a [HexID](https://github.com/BenSmithers/MultiHex/wiki/HexIDs), representing the first hex belonging to the Region, and the parent [Hexmap](https://github.com/BenSmithers/MultiHex/wiki/Hexmap) this Region belongs to. The later gives meaning to the former. 

## Class Attributes

 - color: a length-3 tuple. Elements are integers ranging from 0-255 

 - ids: a list of HexIDs belonging to this Region. 

 - name: a string. The Region's name. 

 - parent: a pointer to the parent Hexmap. 

 - perimeter: a list of [Points](https://github.com/BenSmithers/MultiHex/wiki/Point). These form a closed-shape around the Hexes contained in this Region. The border. 

 - enclaves: a list of lists of Points. These lists of Points represents closed shapes within the bounds of the perimeter. These enclaves contain Hexes not contained by the region. 

## Class Methods

 - add_hex_to_self: takes a HexID. Assuming it shares a border, adds the hex to this region and updates the borders. Throws `RegionMergeError` on failure. 

 - get_center_size: No arguments. Returns a length-2 tuple of Points. The first is the averaged center of the Region. The second is a vector representing the extend of the region. 

 - merge_with_region: takes another Region. Merges these regions assuming they share a border and have no overlap. Throws `RegionMergeError` on failure. 

 - pop_hexid_from_self: takes a HexID. Removes the associated hex from this Region and updates the borders. Throws `RegionPopError` if doing so would divide the region into two. Throws `ValueError` if the HexID is not in the Region. 

 - set_color: takes an integer. Sets the region to a corresponding color from a list of color presets. 

## Border Merging and Splitting

This needs to be written! 

## See Also

 - [HexID](https://github.com/BenSmithers/MultiHex/wiki/HexIDs)

 - [Hexmap](https://github.com/BenSmithers/MultiHex/wiki/Hexmap)

 - [Point](https://github.com/BenSmithers/MultiHex/wiki/Point)