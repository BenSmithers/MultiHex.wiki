# [Home](https://github.com/BenSmithers/MultiHex/wiki) > [Core](https://github.com/BenSmithers/MultiHex/wiki/Core) > Point

## Overview

A simple implementation of a 2D vector (in the mathematical sense). Used to represent positions and directions on the map. 

## Class Attributes

 - x: x-component of the vector (float) 

 - y: y-component of the vector (float)

 - magnitude: the length of vector. That is, `sqrt( x^2 + y^2 ) ` (float)

 - angle: the angle the vector makes with respect to the x-axis (float, radians)

The last two are only calculated once. 
Multiple calls to these attributes do not require additional computation time. 

## Class Methods

There are no class methods. These don't do anything.

## Class Operators

 - `+`: performs vector addition on two Points

 - `-`: performs vector subtraction

 - `*`: for two Points, returns their dot product (float). If evaluating `<Point>*<number_like>`, returns the Point scaled by the number-like object passed (Point).

 - `==`: for two Points with components within a small amount of each other, returns True. Otherwise returns False (bool). 

 - `/`: same as `*`, but only works for number-like objects. 

 - `**`: inner-product-like, accepts `<Point>**<number_like>`. Returns the sum of the components to the power of the specified number-like object (float). 