###What is a _Pattern_?

A _pattern_ is simply a tiled image that can be drawn repeatedly (similar to textures).

###Creating a new Pattern

To create a pattern, do something similar to the following:

```
var tileImage = new GameImage( "image1.png" );

var pattern1 = new Pattern( tileImage, "repeat" );
```

The first parameter is the actual GameImage that will be used as the pattern. The second parameter is the repeat-type, and can be one of the following strings: "repeat", "repeat-x", "repeat-y", and "no-repeat". "repeat" is default and repeats it in both directions. "repeat-x" repeats it along the x-axis, and "repeat-y" repeats it along the y-axis. "no-repeat" makes it not repeat.

That's it! Now you can set it to any object that has a "color" property, like this:

`block1.color = pattern1;`