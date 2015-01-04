# Object3D Additions

The following are extras added to all descendants of `THREE.Object3D` for convenience.

## Tweening

Tweening is animating of an object's property over time. Tweens are implemented using `setTimeout`, and are automatically paused/resumed when `renderer.pause()` is called. Tweening is done at `.tweenFps` rate (if object lacks this property, the default is 30 frames per second). If you wish to stop tweens, keep a reference to the object you passed to `tween(obj)` function, and call `stopTween(obj)` later.

The following methods provide a simple generic way to tween object properties.

`tween( tweenObject )` - start a tween.

* Returns `tweenObject`.

Parameter `tweenObject` is a Object with the following properties.

* `.target` - (Object) (optional) target of the tween. Defaults to the object being tweened. If you pass an instance of `THREE.Vector3`, or `THREE.Euler`, or `THREE.Color` as `target`, the passed parameter will be tweened as a whole.

* `.prop` - (String) (optional) property of `.target` to tween. If you passed a Vector3, Euler or Color to `.target`, this property is ignored. 

* `.from` - (*) (optional) initial value to start the tween from. Defaults to current value of the tweened property.

* `.to` - (*) final value to tween to.

* `.duration` - (Number) duration of the tween in seconds.

* `.fps` - (Number) (optional) override object's `.tweenFps` property for this tween.

* `.done( tweenObj )` - (Function) (optional) callback to invoke upon tween's completion.

---

`stopTween( tweenObj [, snapToFinish [, callDone ] ] )` - stop specific tween.

* `tweenObj` - (Object) stops specified tween.

* `snapToFinish` - (Boolean) (optional) snap the tweened property to its final value. Default is false.

* `callDone` - (Boolean) (optional) call `.done` callback function after tween was stopped. Default is false.

---

`stopTweens( [ snapToFinish [, callDone ] ] )` - stop all running tweens.

* `snapToFinish` - (Boolean) (optional) snap the tweened properties to their final values. Default is false.

* `callDone` - (Boolean) (optional) call `.done` callback functions after tweens were stopped. Default is false.



