###What is a _Sprite Sheet_?

A _sprite sheet_ is an image that is used for animation, and it might look something like this:

![Sprite Sheet Example](https://github.com/Sergix7440/Canvas5/blob/master/img/playersheet.png?raw=true)

Here, each sub-image is 64 by 64 pixels, and each one is lined up in a horizontal row. When creating an image for a sprite sheet, make sure each sub-image is the same size and is lined up horizontally.

###Creating a new Sprite Sheet

To create a new _SpriteSheet_, do the following:    
`var playerSpriteSheet = new Canvas5.SpriteSheet( image, 64, 64 );`

The first parameter is a [GameImage](https://github.com/Sergix7440/Canvas5/wiki) object, and the second and third parameters define each sub-image's size.

If you don't want to play the animation, simply change the _changeFrame_ property to __false__:    
`playerSpriteSheet.changeFrame = false;`    
You can also set the frame of the animation directly:    
`playerSpriteSheet.frame = 3;`