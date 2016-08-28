Using pixel manipulation, you can extract the raw color values from the canvas and modify them. To modify a section of the canvas, call your scene's `modifyColors` function, like this:

`myScene.modifyColors( new RGBASet( 100, 255, -50, -0.5 ), [ 0, 0, 100, 100 ] );`

The first parameter is an [RGBASet](https://github.com/Sergix7440/Canvas5/wiki), which contains the amount of which to change the colors by. The second parameter is a 4-indice array containing the area of where to modify the colors. The array is formatted like this: `[ x1, y1, x2, y2 ]`.    
    
__Note:__ the function ___adds___ the color values and does not ___set___ the values.

This one call is all you need!    

If you want, you can grab all the colors in an area on the canvas by doing this:

```
myScene.modifyColors( new RGBASet( 0, 0, 0, 0), [ 0, 0, 100, 100 ] );
var colors = myScene.getColors();
```

How this works is that every time you call _modifyColors_, it sets an array in the scene object that contains the values of all the colors in the area _before_ it was changed. By not changing the colors at all (hence why we set all the values in the RGBASet to 0), we can get an array of all the colors!     

####__Warning:__ Calling _modifyColors_ on a large area of the canvas repeatedly can greatly decrease performance.