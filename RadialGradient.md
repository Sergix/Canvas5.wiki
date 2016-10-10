###What is a _Radial_ Gradient?

A _radial_ gradient is a gradient that draws its colors as circular bands expanding out from its center.

###Creating a new Radial Gradient

To create a new _RadialGradient_, do something similar to the following:

```
var colorStops2 = [ new Canvas5.ColorStop( 0, new Canvas5.RGBSet( 0, 255, 0 ) ), new Canvas5.ColorStop( 1, new Canvas5.RGBSet( 255, 0, 0 ) ) ];

var gradient2 = new Canvas5.RadialGradient( new Canvas5.Vector( 100, 100 ), 0, new Canvas5.Vector( 100, 130 ), 200, colorStops2 );
```

The first parameter is the center of the gradient (relative to the object it is being used on, and not the actual canvas). The second is the beginning radius. Larger values for this will result in the center color being emphasized more. The third parameter is the ending position. This will normally be the same as the starting position, but use different values for it to be stretched out differently. The third parameter is the end radius, which defines how the last color will be placed. Smaller values result in more tightly grouped colors, and larger values result in more spread out colors. The last parameter is an array of [color stops](https://github.com/Sergix7440/Canvas5/wiki/ColorStop), which defines the gradient's colors.

That's it! Now you can use it like any other color:

`object1.color = gradient2;`