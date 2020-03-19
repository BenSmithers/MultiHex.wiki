# Welcome to the MultiHex wiki!

<p align="center">
  <img src="https://github.com/BenSmithers/MultiHex/blob/master/MultiHex/Artwork/wiki_images/multihex_logo.png" alt="MultiHex Logo. A mountain on a hexagon surrounded by trees rises up into the sky." width="500" height="500">
</p>

The wiki, like the code, is still in its infancy and needs a lot of work. Current progress has been made towards documenting the code in the `Core` pages. Eventually there will be pages to help ease the process of contributing to the code base and creating your own map types. 

# Table of Contents 

 a. [Components](https://github.com/BenSmithers/MultiHex/wiki#components)
  1. [Backend](https://github.com/BenSmithers/MultiHex/wiki#backend)
  2. [Generator](https://github.com/BenSmithers/MultiHex/wiki#generator)
  3. [Guis](https://github.com/BenSmithers/MultiHex/wiki#guis)
  4. [Artwork](https://github.com/BenSmithers/MultiHex/wiki#artwork)

 b. [Contributing](https://github.com/BenSmithers/MultiHex/wiki#contributing)

# Components

### Backend 

The main components of MultiHex are defined three py files. [Core](https://github.com/BenSmithers/MultiHex/wiki/Core) defines the basic datatypes and methods that will be shared by all maps: including the Hexmap datatype itself. 
It also defines other features that make up the map and landscape itself. 
The [objects](https://github.com/BenSmithers/MultiHex/wiki/Objects) python script defines the things placed on a map; it establishes parent classes for things like settlements and creatures on the map. The [tools](https://github.com/BenSmithers/MultiHex/wiki/Tools) file is a bit more meta.
Its classes serve as an intermediary between the datatypes themselves and the guis. 
The tools are used for making the map and its features, adding objects to the map, and actually drawing the qt5 objects the viewer sees. 

### Generator 
 
The generator is still pretty early on. 
It serves to procedurally generate a world so an user can start with a non-empty slate and get right to doing cool things.
The procedure follows five steps:

1. First, create a series of high-points in altitude. 

2. Spread the land down from these high points and then fill in the oceans.

3. Run the toy weather model to establish rainfall and temperature patterns

4. Draw rivers from high-points in altitude

5. Using the combined rainfall, altitude, and temperature change the hex colors and establish [Biomes](https://github.com/BenSmithers/MultiHex/wiki/Region). 

See the main [Generator](https://github.com/BenSmithers/MultiHex/wiki/Generator) page for more details

### Guis 

The guis folder is for the most part the output from guis designed in Qt Designer (with some modifications). 
These only establish what's there; they do not establish any connections between the guis and the maps. 

Some dialog boxes are established here too. 

### Artwork 

The artwork folder is divided into four categories: buttons, cursors, map icons, and wiki images. MultiHex automatically discovers pngs and svgs that are put in these folders (minus the wiki folder). 

### Resources and Map Types

Each py file in the map types folder defines a new map type. These files each contain specific versions of the classes defined in [Core](https://github.com/BenSmithers/MultiHex/wiki/Core), [Objects](https://github.com/BenSmithers/MultiHex/wiki/Objects), and [Tools](https://github.com/BenSmithers/MultiHex/wiki/Tools). 
Meanwhile, the resources folder contains various... resources... used by the name generator and (soon) the map types' tilesets. 

# Contributing

If you want to start joining the development of MultiHex, feel free to fork the repository and work on one of the features you see in the [issues](https://github.com/BenSmithers/MultiHex/issues) list (or really just any feature you want to see implemented). 
Once you've implemented the feature make a make request. 

Ultimately, I'd recommend waiting until the TerrainEditorRemix branch is merged back into master (~April).

Style Guide:
 - Always put as a docstring (with triple quotes) as the beginning of a class or function. This docstring should explain the purpose of the function/class, the argument it or its constructor require, and any returns it has. 
 - Generality triumphs! The idea is to be able to generalize the code to support multiple map types and tilesets. 
 - Avoid reusing code. Embrace inheritance. 
 - Since this is Python3, we use four spaces for an indent. No tab characters. 
 - When in doubt, follow PEP8.

