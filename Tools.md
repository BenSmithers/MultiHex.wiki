# [Home](https://github.com/BenSmithers/MultiHex/wiki) > Tools 

## Tools

Tools are made to work with the `clicker_control` interfaces. 
The `clicker_control` interface captures`Qt` events (like mouse presses) and passes the events on to whichever Tool is active. The events contain information about what triggered it and where it was triggered. Four tools are implemented:  

 - Hex Brush

 - Region Brush

 - Path Brush

 - Entity Brush

These four are the generic implementations.
New map types should define their own child classes inheriting from one of these four.

## Clicker Control ([QGraphicsScene](https://doc.qt.io/qtforpython/PySide2/QtWidgets/QGraphicsScene.html))

The clicker control is a PyQT5 QGraphicsScene. 
It is the canvas upon which the map is drawn. 

This can catch raw input from the user and call the relevant function on its active tool. 
The active tool is the tool it sends events to. 
Tool-switching is handled by the GUIs. 

## Basic Tool Functions

All of the above tools inherit from `basic_tool` and have the following method functions. 
Mappings between primary/secondary and left/right are handled by the clicker control. 

- `primary_mouse_depressed`: called when the primary button is depressed 

- `primary_mouse_released`: called when the primary button is released 

- `primary_mouse_held`: called continuously as the primary button is depressed and being moved. Note: this is called in *addition* to the `move` function. 

- `secondary_mouse_released`: called when the secondary mouse button is released.

- `secondary_mouse_held`: called continuously as he secondary mouse button is depressed and the mouse is moved. 

- `mouse_moved`: called continuously as the mouse is being moved over the Scene. 

- `drop`: Not called by `clicker_control`. Should be manually called on a tool before it is swapped out for another one. 

- `clear`: Should be manually called on a tool, regardless if it's active or not, when the window is closing. Should clear out any stored drawn Scene items. 

## Creating New Tools 

