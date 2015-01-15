# THREE.PixelBoxAssets

PixelBoxAssets is a class / singleton instance that maintains references to all loaded assets for easy access and reuse.

Global instance stored in the variable `window.assets` is auto-created by including `js/lib/assets.js` file.

## Properties

* `.cache` - ([THREE.Cache](https://github.com/mrdoob/three.js/blob/master/src/loaders/Cache.js)) key / value store for all loaded assets. 

## Methods

`loadAssets( assetsToLoad )` - loads and parses assets specified by `assetsToLoad` parameter. The parameter (Object) can have the following fields:

* `.scenes` - (Array of Strings) (optional) array of relative paths to each scene definition (*.scene* file) to load.

* `.assets` - (Array of Strings) (optional) array of relative paths to each sprite definition (*.b64* file) to load.

* `.textures` - (Array of Strings) (optional) array of relative paths to each image file to load. Loaded images are replaced with THREE.Texture instances.

* `.json` - (Array of Strings) (optional) array of relative paths to each additional file in JSON format to load and parse.

* `.progress( percent )` - (Function) (optional) callback function to call after each file has been loaded and parsed. `percent` parameter will range from 0 to 100 as files are processed.

* `.done( )` - (Function) callback function that will be called after all assets have been loaded.

Loaded assets are accessible via `assets.cache.get( name )`, where `name` is scene name, or asset name e.g. `get( 'example1' )`.

For JSON and textures the URLs supplied to `loadAssets` are used as keys e.g. `assets.cache.get( 'images/potato.jpg' )`

---

`unload()` - unloads / disposes of all loaded assets and textures.