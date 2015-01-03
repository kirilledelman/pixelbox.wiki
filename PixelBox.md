# PixelBox

PixelBox is an extension for [three.js](http://threejs.org), for rendering voxel sprites.

It includes base classes, a sprite and scene editor, and some examples.

PixelBox was originally developed to create [Santa Drop game for iOS](https://itunes.apple.com/us/app/santa-drop-free/id948393987), and then expanded with extra tools and released as open source.

## More information

* PixelBox reference
* PixelBoxScene reference
* PixelBoxAssets reference
* PixelBoxRenderer reference
* Scene editor
* Sprite editor

## Getting started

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

### Important note

**three.js R:69** library included with this download is modified to work with PixelBox. You can use this modified version as is, or, if your version of **three.js** is different, you can make the following change to make it work with PixelBox:

In `renderBufferDirect` function add an if/else case for PixelBox rendering:
			
				/* begin PixelBox */ 
				
				else if ( object instanceof THREE.PixelBox ) {
	
					if ( updateBuffers ) {
		
						setupVertexAttributes( material, program, geometry, 0 );
		
					}
		
					var position = geometry.attributes.position;
		
					_gl.drawArrays( _gl.POINTS, object.vertexBufferStart, object.vertexBufferLength);
					_this.info.render.points += object.vertexBufferLength;
					
					_this.info.render.calls ++;			
		
				} /* end PixelBox */

