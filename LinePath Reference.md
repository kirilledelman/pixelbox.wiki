#THREE.LinePath

THREE.LinePath class defines a path in space using THREE.CubicBezierCurve3 segments, and lets you move objects along this path using tweens.

THREE.LinePath instances can be defined in [Scene Editor](Scene-Editor), instantiated from a template (part of scene definition), or created manually (by adding curves to `.path` instance).

Typically, you would add LinePaths to scene to define object trajectories, then use `.tween()` method to animate objects along the paths. Each LinePath can animate any number of objects simultaneously.

When objects are animated along a LinePath, they will stick to the path in world space, regardless of the hierarchy. LinePath objects can be transformed, or parented, like any other object, affecting the path.

## Constructor

`LinePath()` - constructs a new instance of LinePath.

Constructor takes no arguments.

## Properties

* `.path` - (THREE.CurvePath) instance of THREE's class CurvePath used to interpolate between curves.

## Methods

* `reverse()` - reverses the path's direction.

## Tweening

LinePath overrides PixelBox's extended Object3D method `.tween()`, to allow for transforming objects along the path. See [Object3D.tween()](Object3D-Additions#tweening) for parameters.


