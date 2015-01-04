# THREE.PixelBoxAssets

PixelBoxAssets is a class / singleton instance that maintains references to all loaded assets for easy access and reuse.

Global instance stored in the variable `window.assets` is auto-created by including `js/lib/assets.js` file.

## Properties

* `.cache` - ([THREE.Cache](https://github.com/mrdoob/three.js/blob/master/src/loaders/Cache.js)) key / value store for all loaded assets. 

## Methods

`loadAssets( assetsToLoad )` - loads and parses assets specified by `assetsToLoad` parameter. The parameter (Object) can have the following fields:

* `.scenes` - (Array of Strings) array of relative paths to each *.scene* file to load. 

