# [Home](https://github.com/BenSmithers/MultiHex/wiki) > Tools 

## Tools

Tools are made to work with the `clicker_control` interfaces. 
The `clicker_control` interface captures`Qt` events (like mouse presses) and passes the events on to whichever Tool is active. The events contain information about what triggered it and where it was triggered. Three tools are implemented:  

 - Hex Brush

 - Region Brush

 - Path Brush

 - Entity Brush

## Creating New Tools 

### Description

Generic versions of these tools are described in the `tools.py` script. 
These generic versions should not be used; map-type specific versions should be implemented, inheriting from the generic ones, in a relevant python script in the `map_types` directory.
There are four generic tools: 

- `hex_brush`

- `region_brush`

- `path_brush`

- `entity_brush`

### Generic Method Functions

All tools have the following method functions. By default they do nothing. Currently the primary button is the *right* button, and the secondary button is the *left* button. These mappings may be swapped, and would be swapped at the `clicker_control` level. 

- `press`: called when the primary button is depressed 

- `activate`: called when the primary button is released 

- `move`: called continuously as the primary button as being moved. 

- `hold`: called continuously as the primary button is depressed and being moved. Note: this is called in *addition* to the `move` function. 

- `select`: called when the secondary button is released 

- `drop`: Not called by `Qt`. Should be manually called on a tool before it is swapped out for another one. 
