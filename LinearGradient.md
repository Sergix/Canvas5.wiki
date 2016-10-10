###What is a _Linear_ Gradient?

A _linear_ gradient is a gradient that blends its colors in a straight line.

###Creating a Linear Gradient

To create a linear gradient, do something similar to the following:

```
var gradientLine1 = new Line( new Canvas5.Vector( 0, 0 ), new Canvas5.Vector( 3, 3 ) );
var colorStops1 = [ new Canvas5.ColorStop( 0, new Canvas5.RGBSet( 0, 0, 255 ) ), new Canvas5.ColorStop( 1, new Canvas5.RGBSet( 255, 0, 0 ) ) ];

var gradient1 = new Canvas5.LinearGradient( gradientLine1, colorStops1 );
```

The first parameter in the call to _LinearGradient_ is the line that defines the gradient. __Note:__ this line isn't the actual _position_ of the gradient, it just defines how it _looks_. The second parameter is the array of [color stops](https://github.com/Sergix7440/Canvas5/wiki/ColorStop) that defines the gradient's colors. This constructor call has an optional third parameter, which is the context of the scene. However, if you have already defined _currentScene_ in the Canvas5 object, this parameter is not needed.

That's all there is to it! You can use the LinearGradient object as a normal color. For example:

`player.color = gradient1;`