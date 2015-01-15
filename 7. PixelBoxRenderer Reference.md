# THREE.PixelBoxRenderer

PixelBoxRenderer is a class / singleton instance that manages PixelBox scenes, and facilitates scene transitions.

Global instance stored in the variable `window.renderer` is auto-created by including `js/lib/render.js` file.

You must call `renderer.init()` method after document loads to begin displaying PixelBox scenes.

## Constructor

There's no public constructor for this class because its global instance is auto-created. The following method must be called after page load to initialize WebGLRenderer.

`init ( [ scale [, stats ] ] )` - initialize WebGLRenderer.

* `scale` - (Number) (optional) scale for canvas tag to generate. Use this value to increase pixellation. Value of 2.0 will cause a 200% downscale of the canvas size. Default is 1.0 (no downscale).

* `stats` - (Boolean) (optional) pass true to display framerate / stats widget on the bottom of the screen. Note that `js/lib/stats.min.js` script must be included for stats support.

## Properties

* `.webgl` - ([THREE.WebGLRenderer](http://threejs.org/docs/#Reference/Renderers/WebGLRenderer)) reference to THREE.WebGLRenderer instance.

* `.scale` - (Number) canvas scaling factor. Read-only.

* `.currentScene` - (THREE.PixelBoxScene) current scene being rendered. Read-only. Use `setScene()` method to change.

* `.paused` - (Boolean) indicates whether rendering has been paused. Read-only. Use `pause()` method to change.

## Methods

`setScene( newScene [, transType [, duration ] ] )` - changes currently displayed scene.
			
* `newScene` - (THREE.PixelBoxScene) new scene to make current
			
* `transType` - (*) (optional) transition type. Omit this parameter for instant scene switch. Specify (THREE.Texture) texture for image transition. Specify (BOOL) true for blend transition.
							
* `duration` - (Number) (optional) duration of the transition - default is 1 second.

See [PixelBoxScene Reference](PixelBoxScene-Reference) for information of callbacks that occur during scene transitions.

---

`pause ( paused )` - pauses or resumes rendering.

* `paused` - (Boolean) true to pause, false to resume.

Calling this method also pauses all animations and tweens in all running scenes.

