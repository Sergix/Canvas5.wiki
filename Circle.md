###Creating a new Circle

To create a new circle object, simply type the following:

`var circle1 = new Canvas5.Circle( new Vector( 10, 10 ), 10 );`

The first parameter is of type Vector and is the position of the circle, and the second parameter is the radius of the circle.

###Changing the Circle's Appearance

You can change the color of the circle by doing the following (default is white):

`circle1.color = new Canvas5.RGBSet( 0, 255, 0 );`

This creates a bright green circle.

Like [rectangles](https://github.com/Sergix7440/Canvas5/wiki/Rect), we can give it a border:

`circle1.border = new Canvas5.RGBSet( 255, 0, 0 );`

This gives the circle a bright red border. We can set the border width as well:

`circle1.borderWidth = 3;`

This makes the border 3 pixels wide.