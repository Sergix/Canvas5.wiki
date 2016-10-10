###What does _Rect_ mean?

_Rect_ simply is a shorthand term for _rectangle_.

###Creating a new Rect

To create a new rectangle object, use the following constructor call:

`var rect1 = new Canvas5.Rect( point1, 50, 50 );`

The first parameter is a vector object that describes the rectangles position, the second is its width, and the third is its height.

###Changing the Rect's Appearance

We can change the color of our rectangle by changing the color property and passing it a color set:

`rect1.color = new Canvas5.RGBASet( 0, 0, 255, 1 );`

This makes it an opaque blue square.

We can also give it a border by changing the border property to a color set:

`rect1.border = new Canvas5.RGBSet( 255, 0, 0 );`

This gives the rectangle a bright red border. Now we can edit the width of the border:

`rect1.borderWidth = 3;`

The width is defined in pixels, so this makes the border 3 pixels wide.

If we want, we can make it collidable in the update physics by changing the _collide_ property to true:

`rect1.collide = true;`