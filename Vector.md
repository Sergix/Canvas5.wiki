###What is a _Vector_?

A _vector_, in these terms, is simply a point on the canvas's coordinate plane. Vectors are used in the Canvas5 API to define lines, polygons, and other shapes and points. Refer to the documentation or other parts of the wiki for more information on when and when not to use Vector objects.

###Creating a new Vector

To define a vector, simply do the following:

`var point = new Canvas5.Vector( 0, 10 );`

The first parameter is the coordinate along the X-axis, and the second parameter is the coordinate along the Y-axis.

###_Why_ should I use Vectors?

By using Vectors, it is now much easier to define points and you don't have to worry about remembering each time where you put a certain thing at what position. For instance, say you want to repeatedly use a coordinate (10, 13) for defining multiple shapes. You can create the vector like this:

`var shapeVertex1 = new Vector( 10, 13 );`

Now when we create shapes, we already have a point setup, and we can reuse the _shapeVertex1_ variable as many times as we like!