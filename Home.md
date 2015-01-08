# PixelBox

First, I'd like to extend my thanks to **[mrdoob](https://twitter.com/mrdoob)** and all other contributors to [three.js](http://threejs.org) for making WebGL accessible to non-wizards.

PixelBox is my contribution back to three.js community, and I hope others will build upon my work. If you make something interesting using PixelBox, please [let me know](mailto:kirill.edelman@gmail.com) - I'd be delighted to hear about it.

### Important note

**three.js R:70dev** library included with this download is from the development branch. You can can use the version included in this download, or download the latest development build from [https://github.com/mrdoob/three.js/tree/dev/build](https://github.com/mrdoob/three.js/tree/dev/build).

Once a new master version becomes available, this notice will be removed.

## Structure

`THREE.PixelBox` is a class that represents a voxel sprite. PixelBox sprites are children of `THREE.PixelBoxScene`, which is managed by `THREE.PixelBoxRenderer`.

PixelBoxScenes are populated with scene definitions (*.scene* files) that are created using supplied [Scene Editor](Scene-Editor) (also written in Javascript, open source). Scene definitions describe scene structure, lighting, and initial state of all objects in the scene. Each scene definition is intended to be a "level" in a game.

Scene definition can have embedded PixelBox sprite assets (*.b64* files), which define the look and animations of the sprite and can be used to construct PixelBox instances on the fly. Sprite assets themselves are edited inside [Sprite Editor](Sprite-Editor). Sprites assets can be loaded separately from scene definitions, if they have to persist between "levels".

Scene definitions and sprite assets can be preloaded using `THREE.PixelBoxAssets` class.

## Getting started

The simplest way to get started is to start modifying one of the examples supplied with this project: [1](https://github.com/kirilledelman/pixelbox/blob/master/example1.html), [2](https://github.com/kirilledelman/pixelbox/blob/master/example2.html), [3](https://github.com/kirilledelman/pixelbox/blob/master/example3.html), [4](https://github.com/kirilledelman/pixelbox/blob/master/example4.html), [5](https://github.com/kirilledelman/pixelbox/blob/master/example5.html), [6](https://github.com/kirilledelman/pixelbox/blob/master/example6.html). If you wish to start from scratch, continue below.

Download the source and add `js/lib` folder to your project. PixelBox uses several third party libraries, which are required for it to function. In the future updates some of these dependencies may be removed. At this time, the following includes are required:

    <script src="js/lib/three.js"></script>
		
    <script src="js/lib/jquery-2.1.1.min.js"></script>
    <script src="js/lib/lz-string.js"></script>
    <script src="js/lib/underscore.js"></script>
		
    <script src="js/lib/pixelBox.js"></script>
    <script src="js/lib/render.js"></script>
    <script src="js/lib/assets.js"></script>
    <script src="js/lib/scene.js"></script>

The first step is to initialize PixelBoxRenderer instance `renderer`, which was already created by including *render.js*.

In your page initialization code (inside `$(document).ready(function(){ ... });`, if using jQuery) add

	if ( !renderer.init() ) {

		alert( "Your browser doesn't support WebGL" );
		return;

	}

Typically, you will want to load one or more PixelBox scenes, PixelBox sprites, images to be used as textures, or other JSON files as part of the initialization process.

PixelBoxAssets class instance `assets`, which is created with the inclusion of its source file, has a method `loadAssets` that does just that, before calling supplied `done` function.

All loaded assets get cached and are accessible via `assets.cache.get( assetName )`, where `assetName` is scene name, or asset name e.g. `get( 'example1' )`. For JSON and textures the URLs supplied to `loadAssets` are used as keys e.g. `get( 'images/potato.jpg' )`.

	assets.loadAssets( { 
		scenes : [ 'assets/example1.scene' ], // paths to scenes to load  (optional)
		assets : [], // add paths to .b64 files to load as assets (optional)
		json : [], // add paths to JSON files to load and parse (optional)
		textures : [], // add paths to images to load as THREE.Texture (optional)

		// when done loading, display scene
		
		progress: function( percent ) { /* called after each file loads (optional) */ },
	
		// when done loading, display scene
		
		done: function() {
	
			// instantiate a scene
			
			var scene = new THREE.PixelBoxScene();
			
			// populate it with the loaded scene
	
			scene.populateWith( assets.cache.get( 'example1' ) );
	
			// set it as current for renderer
		
			renderer.setScene( scene );
			
		}// end done:function
	
	} );// end assets.loadAssets

In the above example we have `assets.loadAssets` load *assets/example1.scene* file, then call `done` function supplied as parameter. Inside it, we make an instance of **THREE.PixelBoxScene** class and populate it with the scene definition we just loaded, then tell `renderer` to set this scene as current.

### Subclassing

This is fine for starters, but typically you'll want to create your own **THREE.PixelBoxScene** subclass and instantiate that subclass instead. Doing so will help you encapsulate game logic into the scene subclass, instead of the outer page code.

Here's an example of **ExampleScene** subclassing **THREE.PixelBoxScene** 

	function ExampleScene() {
	
	 	// call superclass constructor
	 	
		THREE.PixelBoxScene.call( this );
		
		// populate this scene with the definition
		
		this.populateWith( assets.cache.get( 'example1' ) );
		
	}
	
	// ExampleScene subclasses THREE.PixelBoxScene
	
	ExampleScene.prototype = Object.create( THREE.PixelBoxScene.prototype );
	ExampleScene.prototype.constructor = ExampleScene;

And then make this change in `done` callback of `assets.loadAssets`

	done: function() {
	
		// instantiate ExampleScene
			
		var scene = new ExampleScene();
			
		// set it as current for renderer
		
		renderer.setScene( scene );
			
	} // end done

## More information

* [PixelBox Reference](PixelBox-Reference)
* [PixelBoxScene Reference](PixelBoxScene-Reference)
* [PixelBoxAssets Reference](PixelBoxAssets-Reference)
* [PixelBoxRenderer Reference](PixelBoxRenderer-Reference)
* [Object3D Additions](Object3D-Additions)
* [Scene Editor](Scene-Editor)
* [Sprite Editor](Sprite-Editor)