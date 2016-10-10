###What is a _Color Stop_?

A _color stop_ defines a color that is used in gradients.

###Creating a new Color Stop

To create a new color stop, call the following constructor:

`var colorStop1 = new Canvas5.ColorStop( 0, new Canvas5.RGBSet( 255, 0, 0 ) );`

The first parameter is a value between 0 and 1 that defines the color's position along the gradient's line. The second parameter is the color of the gradient that is a [color set](https://github.com/Sergix7440/Canvas5/wiki/Colors-and-Images).