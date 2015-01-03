First, I'd like to extend my thanks to mrdoob and all other contributors to [three.js](http://threejs.org) for making WebGL accessible to non-wizards.

PixelBox is my contribution back to three.js community, and I hope others will build upon my work.

If you make something interesting using PixelBox, please let me know - I'd be delighted to hear about it.

### Important note

**three.js R:69** library included with this download is modified to work with PixelBox. You can use this modified version as is, or [make this change yourself](Three.js-modification). 

## Getting started

The simplest way to get started is to start modifying one of the examples supplied with this project. If you wish to start from scratch, continue below.

Download the source and add `js/lib` folder to your project. PixelBox uses several third party libraries, which are required for it to function. In the future updates some of these dependencies may be removed. At this time, the following includes are required:

    <script src="js/lib/three.js"></script>
    <script src="js/lib/stats.min.js"></script>
		
    <script src="js/lib/jquery-2.1.1.min.js"></script>
    <script src="js/lib/lz-string.js"></script>
    <script src="js/lib/underscore.js"></script>
		
    <script src="js/lib/pixelBox.js"></script>
    <script src="js/lib/render.js"></script>
    <script src="js/lib/assets.js"></script>
    <script src="js/lib/scene.js"></script>

The first step is to initialize PixelBoxRenderer instance `renderer`, which was already created by including *render.js*.

In your page initialization code (inside `$(document).ready(function(){ ... });`, if using jQuery) add

	if( !renderer.init() ){
		alert("Your browser doesn't support WebGL");
		return;
	}

Typically, you will want to load one or more PixelBox scenes, PixelBox sprites, images to be used as textures, or other JSON files as part of the initialization process.

PixelBoxAssets class instance `assets`, which is created with the inclusion of its source file, has a method `loadAssets` that does just that, before calling supplied `done` method.

All loaded assets get cached and are accessible via `assets.cache.get(assetName)`, where `assetName` is scene name, or asset name. For JSON and textures the URL supplied to `loadAssets` is used as a key.

assets.loadAssets( { 
	scenes: [ 'assets/example1.scene' ], // paths to scenes to load  (optional)
	assets: [], // add paths to .b64 files to load as assets (optional)
	json: [], // add paths to JSON files to load and parse (optional)
	textures: [], // add paths to images to load as THREE.Texture (optional)

	// when done loading, display scene
	
	progress: function( percent ){ /* called after each file loads (optional) */ },

	// when done loading, display scene
	
	done: function(){
	
		// instantiate a scene
		
		var scene = new THREE.PixelBoxScene();
		
		// populate it with the loaded scene

		scene.populateWith( assets.cache.get( 'example1' ) );

		// set it as current for renderer
		
		renderer.setScene( scene );
		
	}// end done:function

});// end assets.loadAssets




## More information

* PixelBox reference
* PixelBoxScene reference
* PixelBoxAssets reference
* PixelBoxRenderer reference
* Scene editor
* Sprite editor
