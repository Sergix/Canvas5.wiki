###What are _Actions_?

_Actions_ are simply functions that are called whenever the scene is rendered and performs the code in those functions. Actions are part of the foundation of creating Canvas5 games. You can use actions to make objects interact, custom physics, AI, and more!    

###Creating Actions

To add an action to a scene, do the following in your code:

`myScene.newAction( condition, action );`

The first parameter is the _conditional_ function, which is a function that you write that returns either __true__ or __false__. This function contains your code that checks if you want to perform this action or not. For example, you don't want your player to die _unless_ he is touching a hazardous spike.    

If the conditional function returns true, then the _action_ function in the second parameter is called. The action function contains all your "actual" code. For example, continuing on the spike example, if your player _is_ touching a spike (condition), then the player _will_ die (action).

Here is an example of these two functions:

```
function isTouchingSpike () {
    if ( player.near( spike, spike.width ) ) {
        return true;
    } else {
        return false;
    }
}

function killPlayer () {
    deathMenu.active();
}

myScene.newAction( isTouchingSpike, killPlayer );
```

If you want to pack everything into one function, you can:
```
function killPlayerIfTouchingSpike () {
    if ( player.near( spike, spike.width ) ) {
        deathMenu.active();
    } else {
        // do nothing
    }
}

myScene.newAction( killPlayerIfTouchingSpike );
```

We recommend using two functions though, as it makes your code more readable and clearly defined.