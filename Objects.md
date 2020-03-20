# [Home](https://github.com/BenSmithers/MultiHex/wiki) > Objects 

The `Objects` script defines various classes of things to be placed _on_ the map, but are not a part of the map. 

## Datatypes 

 - [Entity](https://github.com/BenSmithers/MultiHex/wiki/Entity): the template class for objects existing on a map. 
All points of interest on a Hexmap are either instances of, or inherit from, this class. 

 - [Mobile](https://github.com/BenSmithers/MultiHex/wiki/Mobile): a template class for Entities which can move on a map. 

 - [Government](https://github.com/BenSmithers/MultiHex/wiki/Government): a template for those objects which have a government. 

 - [Settlement](https://github.com/BenSmithers/MultiHex/wiki/Settlement): a generic implementation of a place where people live. Inherits from Entity and Government. 

 - Icons: an object maintaining several QPixIcons for use in GUIs. 