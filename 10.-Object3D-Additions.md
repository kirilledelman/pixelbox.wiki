# Object3D Additions

Following are extras added to all descendants of `THREE.Object3D` for convenience.

## Tweening

Tweening is animating of an object's property over time. Tweens are implemented using `setTimeout`, and are automatically paused/resumed when `renderer.pause()` is called. Tweening is done at `.tweenFps` rate (if object lacks this property, the default is 30 frames per second). If you wish to stop tweens, keep a reference to the object you passed to `tween(obj)` function, and call `stopTween(obj)` later.

The following methods provide a simple generic way to tween object properties.

---

`tween( tweenObjects )` - start one or more tweens.

* Returns the passed argument, `tweenObjects`.

Parameter `tweenObject` is an Object, or an array of Objects with the following properties.

* `.target` - (Object) (optional) target of the tween. Defaults to the object being tweened. If you pass an instance of `THREE.Vector3`, or `THREE.Euler`, or `THREE.Color` as `target`, the passed parameter will be tweened as a whole.

* `.prop` - (String) (optional) property of `.target` to tween. If you passed a Vector3, Euler or Color to `.target`, this property is ignored. 

* `.from` - (*) (optional) initial value to start the tween from. Defaults to current value of the tweened property.

* `.to` - (*) final value to tween to.

* `.duration` - (Number) duration of the tween in seconds.

* `.easing` - (Function) (optional) an easing function to use. Some simple easing functions are already available: `Math.easeInOutSine`, `Math.easeInSine`, `Math.easeOutSine`, and `Math.linearTween` (default if not specified). If specifying a custom function, the format is `function (t, b, c, d){...}`, where t = current time, b = start value, c = change in value, d = duration. See http://gizma.com/easing for more examples.

* `.done( tweenObj )` - (Function) (optional) callback to invoke upon tween's completion.

* `.numLoops` - (Integer) (optional) number of times to repeat this tween. Use constant `Infinity` to loop  tween forever. Default is 0.

* `.autoReverse` - (Boolean) (optional) will cause the `.from` and `.to` to be swapped each time looping occurs.

* `.loop( tweenObj )` - (Function) (optional) callback to invoke when looping occurs.

---

`stopTween( tweenObj [, snapToFinish [, callDone ] ] )` - stop specific tween.

* `tweenObj` - (Object) stops specified tween.

* `snapToFinish` - (Boolean) (optional) snap the tweened property to its final value. Default is false.

* `callDone` - (Boolean) (optional) call `.done` callback function after tween was stopped. Default is false.

---

`stopTweens( [ snapToFinish [, callDone ] ] )` - stop all running tweens.

* `snapToFinish` - (Boolean) (optional) snap the tweened properties to their final values. Default is false.

* `callDone` - (Boolean) (optional) call `.done` callback functions after tweens were stopped. Default is false.

### Examples

Tween object's position to a specific value:

	var potato = new THREE.Object3D();
	
	potato.tween( { 	
				target : potato.position,
				to : new THREE.Vector3( 100, 0, 0 ),
				duration : 5,
				done : function( tweenObj ) {
					console.log("Potato arrived to its destination.");
				}
		     } );

Tween light's intensity:

	var pointLight = new THREE.PointLight( 0xffffff, 100 );

	pointLight.tween( {
				prop : "intensity",
				from : 0,
				to : 5,
				easing : Math.easeOutSine
			}
		} );

## Miscellaneous

`isVisibleRecursive()` - returns true if this object and all of its ascendants are visible.

---

`isDescendantOf( anotherOrArray )` - returns true if this object is a descendant of the argument.

* `anotherOrArray` - (Object3D or Array of Object3D) - objects to test for descendancy.

---

`parentInstance()` - if the object is a descendant of an instance of PixelBoxScene template (in other words, was created using `THREE.PixelBoxScene.prototype.instantiate()` ), the function will return the parent instance.

---

`recursiveRemoveChildren( omit )` - removes all descendants of this object recursively. Also, breaks name references. This function is used by `THREE.PixelBoxScene` for object recycling. Does not remove anchor objects from `THREE.PixelBox` instances.

* Returns a flat array of all removed children.

* `omit` - (Array of Object3D) objects to skip.

---

`nearestParentWithProperty( propName [, propVal ])` - finds closest ancestor with specified property.

* Returns closest ancestor whose `propName` is not `undefined`, and is optionally equal to `propVal`.

* `propName` - (String) property to find.

* `propVal` - (*) (optional) if specified, ancestor's property value must be equal to this parameter.

---

`lookAtObject( other )` - rotate this object to face other object, regardless of hierarchy.

* `other` - (Object3D) target to rotate to.

---

`transplant( newParent )` - reparent this object to `newParent` while maintaining original transform relative to world.

* `newParent` - (Object3D) to parent this object to.  