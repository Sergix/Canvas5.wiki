###Creating a new Line

Use the following constructor call to create a new Line object:

`var line1 = new Canvas5.Line( vector1, vector2 );`

The first and second parameter are the beginning and ending points of the line, defined as [Vectors](https://github.com/Sergix7440/Canvas5/wiki/Vector).

###Changing the Line's Appearance

One of the ways you can change the line is by its color. Simply edit the _color_ property of the Line by passing it a [color set](https://github.com/Sergix7440/Canvas5/wiki/Colors-and-Images):

`line1.color = new Canvas5.HSLSet( 255, 255, 125 );`

This creates a bright red color.

We can also change the line's width, which is a value defined in pixels:

`line1.width = 2;`

The line is now 2 pixels wide.