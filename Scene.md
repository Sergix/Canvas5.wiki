## Canvas5 Scene Constructor

### What is a _Scene_?

A _scene_ is where all the objects to be drawn are to be placed so that they can be called at rendering time. _Technically_, you could draw them without using scenes, but we recommend using them as they provide a fast and efficient way to handle drawing and updating objects.

### Creating a new Scene
To create a new `Scene` object, use the following code:

`var myScene = new Canvas5.Scene( document.getElementId("myCanvasId") );`

where _myCanvasID_ is the DOM element's id of the `<canvas>` tag in your HTML.

`<canvas id="myCanvasId"></canvas>`

Once you have your scene created, set the current scene to the one you just made:

`Canvas5.currentScene = myScene;`

### Rendering a Scene
To render a scene simply call:

`Canvas5.render();`

Make sure that if you call this function, you have set the _currentScene_ property of the Canvas5 object (as shown in the section "Creating a new Scene"). If your game is a platformer, sidescroller, or any game that involves "gravity", render it this way:

`Canvas5.renderAsPlatformer();`

That's all you need to create a Scene and render it! Put the call to `Canvas5.render` at the end of your game's code. If you want to make a custom rendering function, then put something similar to this in your code:

```
function render() {   
     myScene.update();  
     requestAnimationFrame(render);  
 }  
 render();
```

If your game is a platformer, sidescroller, or any game that involves "gravity", change the update call to this:

`myScene.updateAsPlatformer();`

Let's say you don't want to update any physics or collision and just draw the scene as-is without changing anything (however, any sprites or objects with set velocity/acceleration will still update, but again, without real physics or collision). Change the update call to this:

`myScene.render();`

That's all there is to it!