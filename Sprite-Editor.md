# Sprite Editor

PixelBox Sprite Editor is designed to edit *.b64* files. These files contain PixelBox sprite assets, used to instantiate `THREE.PixelBox` class.

Sprite Editor is part painting application, part animator.

### Quick Jump
* [Installation](#installation)
* [Navigation](#navigation)
* [Painting](#painting)
* [Paint Panel](#paint-panel)
* [Selection Panel](#selection-panel)
* [Anchors Panel](#anchors-panel)
* [Timeline and Frames Panel](#timeline-and-frames-panel)
* [Animations Panel](#animations-panel)
* [Lights Panel](#lights-panel)
* [Preview Panel](#preview-panel)
* [Menu](#menu)
* [Keyboard shortcuts](#keyboard-shortcuts)

## Installation

Sprite Editor is part of Scene Editor. It's invoked by **Double Clicking** on an asset in **Asset Panel**.  See [Scene Editor / Installation](Scene-Editor#installation).

Sprite Editor can [run in a browser](http://gogoat.com/pixelbox/editor/editor.html), but you may run into `localStorage` limits and potentially lose data.

![Sprite Editor](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-editor.png)

## Navigation

Press down **Left Mouse Button** outside of white selection box and drag to rotate. Use Right Mouse Button to pan, and Mouse Wheel to zoom. If you hold **Control** key, you can press and rotate anywhere.

## Painting

Painting always occurs inside the white selection box ([Selection Panel](#selection-panel)), using current color, opacity, glow and alpha settings ([Paint Panel](#paint-panel)).

Paint inside the white selection to add voxels to the sprite.

Hold **Alt** key to subtract voxels.

Hold **Shift** to replace voxels.

Hold **Shift + Alt** and click on voxels to pick up the color, glow and opacity and set them as current for painting. This is the eyedropper tool.

## Paint Panel

This panel contains settings that affect painting.

![Paint Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-paint.png)

**Cont** is a switch that toggles continuous mode (default is on). In continuous mode, each new added voxel is required to be next to a previously placed one. In other words, this switch prevents voxels flying off the surface you're painting, when you move the mouse off into empty space.

**Fill** toggles fill mode. In fill mode, clicking on an existing voxel flood-fills it and attached neighbors of the same color with current color. Note that filling with 0 opacity is equivalent to erasing voxels.

**Size** slider controls the brush size.

**Paint Alpha** slider affects how much of current color is added to voxels. When painting / adding voxels, **Paint Alpha** is multiplied by **Opacity** to determine the final alpha of added voxel. When holding **Shift** during painting, the existing voxel's color and alpha are affected by the current color proportionally to **Paint Alpha** value.

**Opacity** slider is the selected voxel opacity value.

Think of "opacity" as part of voxel's color - Red, Green, Blue, Opacity. "Paint alpha" affects application of this color as a whole during painting.

## Selection Panel

Selection is a rectangular volume used to limit the area affected by painting operations. Note that selection can also be adjusted quickly using [Keyboard shortcuts](#keyboard-shortcuts).

![Selection Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-selection.png)

**Box** tab lets you adjust selection box in two ways - **extents** and **size**. Extents lets you adjust min / max numbers for each axis, and size has coordinate and size in that axis.

**X Plane** causes the selection to be a flat plane perpendicular to the X plane. The slider will move the selection along the X axis.

**Y Plane** causes the selection to be a flat plane perpendicular to the Y plane. The slider will move the selection along the Y axis.

**Z Plane** causes the selection to be a flat plane perpendicular to the Z plane. The slider will move the selection along the Z axis.

On **Box** tab, there are some shortcuts for affecting selection:

* **hug** - causes the selection to shrink-wrap all voxels in current frame.
* **grow** - expands selection by 1 unit in all three dimensions.
* **shrink** - shrinks selection by 1 unit in all three dimensions.
* **reset** - makes the selection fill the whole paintable volume.

## Anchors Panel

![Anchors Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-anchors.png)

## Timeline and Frames Panel

![Timeline](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-timeline.png)

![Frames Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-frames.png)

## Animations Panel

![Animations Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-animations.png)


## Lights Panel

![Animations Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-lights.png)

## Preview Panel

![Animations Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-preview.png)

## Menu

![Animations Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-menus.png)

## Keyboard Shortcuts