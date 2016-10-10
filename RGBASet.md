###Creating a new RGBASet

To create a RGBASet object, do the following:

`var color = new Canvas5.RGBASet( 255, 0, 0, 1 );`

The first parameter is the amount of red, the second is the amount of green, the third is the amount of green, and the fourth is the transparency. This  code creates a bright red color.    

###Getting as a CSS Color
If you want to get the color as a CSS string, just call _getAsString_ on the object:

`var cssColor = color.getAsString();`

In this case, the string will look like this:
`rgba(255,0,0,1)`