#THREE.PixelBoxScene

Scene capable of displaying THREE.PixelBox sprites.

THREE.PixelBoxScene class can be instantiated and used as-is. Recommended practice, however, is to subclass it and override its callback methods. See [Getting Started / Subclassing](https://github.com/kirilledelman/pixelbox/wiki#subclassing) on how to subclass THREE.PixelBoxScene.

## Constructor

`PixelBoxScene()` - constructs a new instance of a scene.

Constructor takes no arguments.

## Properties

* `.camera` - (THREE.Camera) current camera used for rendering this scene.

* `.useComposer` - (Boolean) when subclassing, set this value to true before calling superclass constructor to use THREE.EffectComposer rendering pipeline. See [Example 2 / ExampleScene2 ](https://github.com/kirilledelman/pixelbox/blob/master/example2.html) for source. Using composer lets you easily add rendering passes. Default is false.

* `.composer` - (THREE.EffectComposer) composer instance used for multipass rendering. Only present if the scene was created with `.useComposer = true`

* `.raycaster` - (THREE.Raycaster) raycaster instance for convenience.

* `.updateLights` - (Boolean) set this to true to update PixelBox's shared lights shader uniforms next frame. Use this if you manually remove THREE.Lights from scene. You don't need to do that if you use `recycle()` method.

* `.updateMaterials` - (Boolean) set this to true to refresh / recompile all shaders in the scene next frame. Use this if you manually add THREE.Lights to scene. You don't need to do that if you use `populateObject()` or `instantiate()` methods.

# Methods






