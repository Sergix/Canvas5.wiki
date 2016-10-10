###Creating a new Polygon

To create a new polygon, do something similar to the following:

```
var vectors = [ new Canvas5.Vector( 0, 0 ), new Canvas5.Vector( 0, 10 ), new Canvas5.Vector( 10, 10 ), new Canvas5.Vector( 10, 0 ) ];
var square  = new Canvas5.Polygon( vectors );
```

Here we have an array of Vectors called _vectors_. These objects define the vertices of the polygon. Then we create the actual polygon in the _square_ variable. The only parameter when calling the Polygon constructor is the array of vectors to draw the shape.

###Changing the Polygon's Appearance

We can change the color of the polygon by changing the color attribute to one of the Canvas5 [color sets](https://github.com/Sergix7440/Canvas5/wiki/Colors-and-Images):

`square.color = new Canvas5.HSLSet( 255, 255, 100 );`

This makes the shape red.

If we want the polygon to be filled after it is drawn, change the _fill_ property to true:

`square.fill = true;`

The fill color will be the same as the line color. If you want to change the line width, simply change the _lineWidth_ property:

`square.lineWidth = 3;`

This makes the lines 3 pixels wide. You can also change the line _cap_, which is what the end of the line looks like. It can be either _round_, _square_, or _butt_:

`square.lineCap = "round";`