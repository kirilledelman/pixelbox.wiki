# Sprite Editor

PixelBox **Sprite Editor** is designed to edit *.b64* files. These files contain PixelBox sprite assets, used to instantiate `THREE.PixelBox` class.

**Sprite Editor** is part painting application, part animator.

### Quick Jump
* [Installation](#installation)
* [Navigation](#navigation)
* [Painting](#painting)
* [Paint Panel](#paint-panel)
* [Selection Panel](#selection-panel)
* [Anchors Panel](#anchors-panel)
* [Timeline](#timeline)
* [Frames Panel](#frames-panel)
* [Animations Panel](#animations-panel)
* [Lights Panel](#lights-panel)
* [Preview Panel](#preview-panel)
* [Menus](#menus)
* [Paste Panel](#paste-panel)
* [Keyboard shortcuts](#keyboard-shortcuts)

## Installation

**Sprite Editor** is part of **Scene Editor**. It's invoked by **Double Clicking** on an asset in **Asset Panel**.  See [Scene Editor / Installation](Scene-Editor#installation).

**Sprite Editor** can [run in a browser](http://gogoat.com/pixelbox/editor/editor.html), but you may run into `localStorage` limits and potentially lose data.

![Sprite Editor](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-editor.png)

## Navigation

Press down **Left Mouse Button** outside of white selection box and drag to rotate. Use **Right Mouse Button** to pan, and **Mouse Wheel** to zoom. If you hold **Control** key, you can press and rotate anywhere.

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

**Fill** toggles **Fill Mode**. In **Fill Mode**, clicking on an existing voxel flood-fills it and attached neighbors of the same color with current color. Note that filling with 0 opacity is equivalent to erasing voxels. Holding **Shift** while filling will clip filling operation to currently selected volume.

**Size** slider controls the brush size.

**Paint Alpha** slider affects how much of current color is added to voxels. When painting / adding voxels, **Paint Alpha** is multiplied by **Opacity** to determine the final alpha of added voxel. When holding **Shift** during painting, the existing voxel's color and alpha are affected by the current color proportionally to **Paint Alpha** value.

**Opacity** slider is the selected voxel opacity value.

Think of "opacity" as part of voxel's color - Red, Green, Blue, Opacity. "Paint alpha" affects application of this color as a whole during painting.

## Selection Panel

Selection is a rectangular volume used to limit the area affected by painting operations. Note that selection can also be adjusted quickly using [Keyboard shortcuts](#keyboard-shortcuts).

![Selection Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-selection.png)

**Box** tab lets you adjust selection box in two ways - **extents** and **size**. Extents lets you adjust min / max numbers for each axis, and size has coordinate and size in that axis. Note that while in **Box / extents** mode, you can adjust the size of the selection by holding **Shift + Ctrl** keys and dragging any side of the selection box. Doing the same in **Box / size** mode will move the entire selection around.

**X Plane** causes the selection to be a flat plane perpendicular to the X plane. The slider will move the selection along the X axis.

**Y Plane** causes the selection to be a flat plane perpendicular to the Y plane. The slider will move the selection along the Y axis.

**Z Plane** causes the selection to be a flat plane perpendicular to the Z plane. The slider will move the selection along the Z axis.

On **Box** tab, there are some shortcuts for affecting selection:

* **hug** - causes the selection to shrink-wrap all voxels in current frame.
* **grow** - expands selection by 1 unit in all three dimensions.
* **shrink** - shrinks selection by 1 unit in all three dimensions.
* **reset** - makes the selection fill the whole paintable volume.

## Anchors Panel

Anchors are placeholder object used to attach other objects to PixelBox sprites. Anchors' position and visibility can change from frame to frame during animation, moving attached objects with them.

![Anchors Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-anchors.png)

Anchors show up in the main view as 3 axis placeholders. Selected anchors look like colored cubes with axis protruding from their sides.

To select an anchor, click on it in the list. To deselect anchors, click in the empty space below the last anchor in the list.

When an anchor is selected, the **Arrow Keys** move it around (instead of moving selection box).

**Add** button creates a new anchor.

**Dupe** button duplicates currently selected anchor.

**Delete** button deletes currently selected anchor.

**Show** switch turns the anchor on and off in the current animation frame.

When any anchor is selected, a sub-panel will appear on the bottom of **Anchors Panel**.

On this sub-panel you can edit anchor's name, position, rotation, and scale. Meta is a field that can be used to pass data to event listeners when PixelBox sprite is animated. When an anchor has non-empty meta field on a frame, PixelBox sprite will dispatch `"anchor-meta"` event.

The checkbox next to anchor's name in the list controls the anchor's visibility in the current frame.

**copy anchor values to all frames** button will overwrite all animated values in other frames with current position, rotation, scale and visibility.

**copy, paste** will copy or paste current values for one frame only.

Note that an anchor with a special name `PIVOT`, if exists, will be used as sprite pivot point during transformations. In its absence the center of the object is used as a pivot. Pivot anchor can't be animated (only the first frame is used).

## Timeline

The timeline displays frames and animations in the currently edited PixelBox asset. 

![Timeline](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-timeline.png)

To change current frame, click on the desired frame thumbnail, or use the slider on the bottom. To select a range of frames (for multi-frame operations in **Frames Panel**), click on the first frame and then **Shift Click** on the last frame in range.

You can reorder single frames by dragging a frame thumbnail to its new place. To reorder groups of frames, use **Cut** and **Paste** commands from **Frames Panel / Frame Range** menu.

**3/4 view** and **cam angle** switches between default thumbnail angle and angle based on current 3D view camera angle.

## Frames Panel

This panel lets you preview animation and perform operations on frames or groups of frames. 

![Frames Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-frames.png)

**Add** button will add an empty frame after current.

**Dupe** button will duplicate current frame.

**Move Left** and **Move Right** moves current frame forward or back. You can also reorder frames by dragging them on the timeline.

**Delete** deletes current frame.

**Frame Range** menu applies to a range of frames. To select a range of frames, click on the first frame on the **Timeline**, then **Shift + Click** on the last one. Operations in **Frame Range** menu apply to this range.

* **Select All** selects all frames on the timeline.
* **Copy**, **Cut**, and **Paste** will cut, copy and paste a while range of frames. Pasting happens after currently selected frame.
* **Reverse Frames** will reverse the order of the frames in the selected range.
* **Delete** will delete frames in range.

## Animations Panel

**Animations Panel** lets you edit animations and their ranges.

![Animations Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-animations.png)

**Add** button creates a new animation.

**Dupe** button creates a duplicate of selected animation.

**Delete** button will delete selected animation.

Select animations by clicking on them in the list. Deselect animations by clicking in the empty space below the last one in the list. Selected animation's properties will appear on the bottom of the panel.

Animation name is used to identify animation to PixelBox's `playAnim`, `loopAnim`, and `gotoAndStop` methods, and in the **Scene Editor**. FPS is the base speed of the animation in frames per second. Start and length set animation range for looping. Meta is a field that can be used to pass data to event listeners when the animation starts playing. PixelBox sprite will dispatch `"anim-meta"` event when an animation with non-empty Meta field starts playing.

**assign from range** sets the current start and length from a range of frames selected on the **Timeline**.

**copy to range** copies current start and length range to the selected frame range on the **Timeline**.

## Lights Panel

Every supported light type has a tab on **Lights Panel**, allowing you to adjust lights' color, intensity, and direction. The lights only exist for previewing purposes and are not saved with the edited asset.

![Lights Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-lights.png)

## Preview Panel

**Preview Panel** contains settings that affect PixelBox sprite lighting and optimization.

These settings are saved with the asset, and determine how model's normals and occlusion values are calculated.

![Preview Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-preview.png)

**Smooth Normals** sets how much weight nearby voxels have when calculating each voxel's normal. Lower values cause the surface to look more boxy. Higher values makes the surface appear smoother.

**Occlusion** value controls overall strength of ambient occlusion. Ambient occlusion reduces the contribution of Ambient and HemisphereLight light types based on surface detail. This information is baked into model based on the surface structure. Higher values increase the visibility of small surface detail.

**Point Size** is the default size of voxels of the model.

**Optimize** switch turns on the carving out of voxels that can't be seen from the outside. If a voxel is surrounded by other voxels entirely, it's considered invisible and is removed during PixelBox asset processing.

**Floor** switch toggles voxel's initial normal direction being "up", instead of "out". With this turned on, a single layer of voxels painted on the "floor" (X/Z plane) will appear correctly facing upwards. With the switch turned off, the voxels' normals will face away from model's center, which may not always look correctly.

## Menus

![Menus](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-menus.png)

### File / Save Changes

Saves changes made to this asset back to **Scene Editor**.

### File / Import

Presents an import dialog for **Sprite Editor**. You can paste JSON or LZ-String encoded asset into the box and hit **Import**.

### File / Export

Presents an export dialog for **Sprite Editor**. This dialog lets you manually copy out the JSON or LZ-String compressed representation of the asset.

### File / Hold, Fetch

**Hold** stores currently loaded scene and all PixelBox assets in application cache called _localStorage_. Note that if you're running **Scene Editor** from the web browser, _localStorage_ is limited to about 5Mb, and storing scenes may result in lost data. Running the **Scene Editor** as Google Chrome extension gives you unlimited space.

**Fetch** restores the scene from _localStorage_, replacing currently loaded scene.

### Edit / Resize Asset

Displays **Resize Dialog**, which allows you pad or crop edited asset.

**Pre X, Y, Z **numbers add or delete space near origin on each axis. **Post X, Y, Z** numbers add or delete voxels on the outer side of the object.

Positive numbers add space, negative numbers crop space away. Zero makes no change.

For example, if you had an filled cube asset 8 x 8 x 8, and entered `+2` in **pre X**, `-2` in **Post Y**, you would get back 10 x 6 x 8 object back, with 2 units of empty space at X = 0 and X = 1.

When the dialog first appears, its values are pre-filled from current selection box. Clicking **Resize** would crop the asset to the selection.

Resizing an asset is not undo-able.

### Edit / Cut, Copy, Paste

Copies or cuts the area within current selection.

Pasting will enter **Paste Mode** and display [Paste Panel](#paste-panel).

### Edit / Fill Selection

Fills currently selected volume with current color.

### Edit / Clear Selection

Deletes voxels inside selection

### Edit / Add Sphere

Fills a sphere inside selection. For a perfect sphere make sure your selection's width, height, and depth are equal.

### View / Show Floor Plane

Toggles the display of floor below the edited model. Floor can be useful for previewing shadows. Default is on.

### View / Background Color

Lets you pick the background color for **Sprite Editor**.

### View / Reset Zoom

Resets the camera in the 3D view.

## Paste Panel

**Paste Panel** appears while in **Paste Mode**, after selection is copied and then pasted. While in **Paste Mode**, you can adjust the transform of the voxels before committing.

**Arrow Keys** will move floating pasted voxels along the axis.

**Mouse Drag** will move them in a plane perpendicular to the camera.

You can adjust the values manually in the **Paste Panel** for more precision.

![Paste Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-sprite-paste.png)

**Flip X, Y, Z** will mirror the pasted voxels along an axis.

**Store Transform** checkbox determines whether the accepted transform of the pasted voxels will be remembered when **Accept** is clicked. If checked, the next time you paste, the pasted voxels will begin in the same position as before. Unchecked, they'll start from where they were copied.

This is useful when duplication part of a model multiple times with a small offset.

**Store**, **Recall**, and **Reset** are for manually storing and recalling current floating paste position.

Click **Accept** or press **Enter** when ready to commit floating pasted voxels to their position, or click **Cancel** or press **Escape** to cancel pasting operation.

## Keyboard Shortcuts

### File

**Ctrl + N** create new

**Ctrl + S** hold

**Ctrl + E** export data

### Selection

**Arrow Keys** move selection

**(⌘ or Ctrl) + C** copy selection

**(⌘ or Ctrl) + X** cut selection

**(⌘ or Ctrl) + V** paste

**Enter** accept paste placement

**Escape** cancel paste

**F** fill selection

**Delete** clear selection

**+ -** inflate, deflate selection

**[ ]** move plane (Selection X,Y,Z mode)

**Shift + Ctrl** selection manipulation mode

### Frames

**< >** frame forward/reverse

**Space** play/stop

### Undo

**(⌘ or Ctrl) + Z** undo

**Shift + (⌘ or Ctrl) + Z** redo

### Timeline

**Left Mouse Button** drag frames to reorder

**Shift + Left Mouse Button** select frame range

**Shift + (⌘ or Ctrl) + C** copy frame range

**Shift + (⌘ or Ctrl) + X** cut frame range

**Shift + (⌘ or Ctrl) + V** paste frame range

### Painting Modifiers

**Shift** replace existing pixels only

**Alt** subtract pixels

**Shift + Alt** eyedropper mode

**Ctrl** rotate model, don't paint
