###Adding Keyboard Controls

We want to let our player move around, so let's add some controls! To add basic keyboard controls to a sprite, do the following:
`mySprite.addBasicControls( 3 );`

The parameter defines the movement speed in pixels. This function call binds the W, A, S, D, and the Up, Down, Left, and Right keys to up, down, left, and right, respectively.

If your game is a platformer or side-scroller type game, then call this function:    
`mySprite.addPlatformerControls( 3 );`

This adds the same keys, but with the addition of the SPACE key for jumping.

If you want to bind a key to a specific action/function, then you can do    
`mySprite.addKeybind( 69, inventory );`    
This binds the 'E' key to a function called _inventory_.

__Note:__ When adding a key bind, it takes the _key code_ of the key on the keyboard. If you don't know what the key code is for a specific key, you can use the _Canvas5_ object's _getKeyCode_ function, which takes the letter or name of the key and returns its code:
 `mySprite.addKeybind( Canvas5.getKeyCode( 'e' ), inventory );`

###Adding a Mouse Listener

Using a mouse listener, you check if the user is clicking the sprite or not. Just call the following function:
`mySprite.addMouseListener();`

Now the sprite's _clicked_ property will change depending on if it's being clicked or not.

To get the mouse position, you can use the _Canvas5_ object's _mouseX_ and _mouseY_ property.