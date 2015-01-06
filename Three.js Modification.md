# Three.js Modification

**three.js R:69** library included with this download is modified to work with PixelBox. You can use this modified version as is, or if your version of **three.js** is different, you can make the following change to make it work with PixelBox:

In `renderBufferDirect` function add an if/else case for PixelBox rendering:
			
	/* begin PixelBox */ 
	else if ( object instanceof THREE.PixelBox ) {

		if ( updateBuffers ) {
			
			setupVertexAttributes( material, program, geometry, 0 );
		
		}
		
		var position = geometry.attributes.position;
		_gl.drawArrays( _gl.POINTS, object.vertexBufferStart, object.vertexBufferLength );
		_this.info.render.points += object.vertexBufferLength;
					
		_this.info.render.calls ++;			
	
	} /* end PixelBox */

This code is nearly identical to THREE.PointCloud drawing code, but adds offsets for WebGL particle drawing call. PixelBox sprites store multiple animation frames in a single buffer and require setting buffer offsets for  current frame.