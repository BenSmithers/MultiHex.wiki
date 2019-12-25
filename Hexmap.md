## Overview

The Hexmap is the core class representing the map *itself*. It maintains and catalogs Hexes and Regions (soon to be more); maintaining IDs for each of these to support quick mapping between draw-space and the things contained there. 

Yes, I know all the 'catalogue' like attributes are spelled incorrectly. Will be fixed soon... 

## Attributes

Only those attributes to be accessed by other functions are listed here. Generally, ones prefixed with a `_` should not be accessed by non-member functions. 

 - catalogue: a dictionary containing this map's [Hexes](https://github.com/BenSmithers/MultiHex/wiki/Hex). Keys are [HexIDs](https://github.com/BenSmithers/MultiHex/wiki/HexIDs), values are the hexes themselves.

 - drawscale: the scaling constant used for all the Hex owned by this Hexmap. 

- Entity-related

    - eid_catalogue: dictionary containing this maps's Entities. Keys are entity IDs (eIDs), values are the entities themselves. 

    - eid_map: A map between eIDs and HexIDs. Keys are HexIDs, the values are lists (standard Python lists) of eIDs. 

- Paths: A list of Path objects. **This is subject to change. Paths will need to be generalized to support multiple types of paths**

- Region-related 

    - rid_catalogue: similar to the eid_catalogue. Dictionary with region ID (rID) keys and Region objects as values. 

    - id_map: dictionary to map between HexID and rID. 

## Methods

## Also See

- save_map

- load_map 