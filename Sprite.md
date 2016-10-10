###What is a _Sprite_?

A _sprite_ is simply a term that means an object that is updated and manipulated in real time. Sprites can be anything in your game from the player to a bullet fired from a gun!

###Creating a new Sprite

To create a sprite, do something similar to the following code:

```
var playerSpriteImage = new Canvas5.GameImage( "player-image.png" );
var playerSpriteSheet = new Canvas5.SpriteSheet( playerSpriteImage, 64, 64, 500 );    

var playerSprite = new Canvas5.Sprite( playerSpriteImage );
```

To create a sprite, we use a [GameImage](https://github.com/Sergix7440/Canvas5/wiki/GameImage) and a [SpriteSheet](https://github.com/Sergix7440/Canvas5/wiki/Sprite-Sheet) to define what it will look like when it is rendered.    

Once you have created it, [add it to the scene](https://github.com/Sergix7440/Canvas5/wiki/Adding-Sprites-and-Menus), and then it will be rendered automatically with the scene!

###Making the Sprite Move

We can use velocity and acceleration to move the Sprite around the scene. All you have to do is call either `setVelocity( velocityX, velocityY );` or `setAccel( accelX, accelY );` on the sprite, like this:

```
mySprite.setVelocity( 2, 2 );
mySprite.setAccel( 3, 1 );
```

If you want to directly change the position, just call `setPosition( x, y )`:
`mySprite.setPosition( 100, 250 );`

__Note:__ velocity and acceleration changes are done in terms of _pixels_.

Let's say you want your sprite to _jump_. Then just call `jump`!
`mySprite.jump( 4, 6, true );`

The first parameter is the jump velocity, the second is the amount of gravity, and the last parameter is whether the player has to be on the ground or not.