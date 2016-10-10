###Creating a new RGBSet

To create a RGBSet object, do the following:

`var color = new Canvas5.RGBSet( 255, 0, 0 );`

The first parameter is the amount of red, the second is the amount of green, and the third is the amount of green. This  code creates a bright red color.    

###Getting as a CSS Color
If you want to get the color as a CSS string, just call _getAsString_ on the object:

`var cssColor = color.getAsString();`

In this case, the string will look like this:
`rgb(255,0,0)`