# Scene Editor

PixelBox **Scene Editor** is designed to edit and output *.scene* files. These files contain scene definitions, used to construct / populate instances of `THREE.PixelBoxScene` using `populateWith` method.

### Quick Jump
* [Installation](#installation)
* [Navigation and Selection](#navigation-and-selection)
* [Scene Panel](#scene-panel)
* [Assets Panel](#assets-panel)
* [Properties Panel](#properties-panel)
* [Menus](#menus)
* [About Templates and Instances](#about-templates-and-instances)
* [About Anchors](#about-anchors)

## Installation

**Scene Editor** can [run in a browser](http://gogoat.com/pixelbox/editor) (Google Chrome strongly recommended). The preferred method, however is to run as Google Chrome extension.

Open Google Chrome, click **Window / Extensions**, or click the options button and choose **More Tools / Extensions**.

Drag *PixelBox Editor.crx* supplied with the project to this window. Chrome will prompt you to add PixelBox Editor to extensions. After it's added, you should be able to find PixelBox Editor in [Google Apps Shortcut](https://support.google.com/chrome_webstore/answer/1054233?hl=en). The source code for the editor is in */editor* folder of this project.

![Scene Editor screenshot](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-scene-editor.png)

## Navigation and Selection

Drag the view with **Left Mouse Button** to rotate, use **Right Mouse Button** to pan, and **Mouse Wheel** to zoom.

Click on any object in view to select it, **Shift + Click** to add to selection, and **Alt + Click** to deselect.

Click in empty space, or press **Escape** to deselect all objects.

Hold **Shift** and **Drag** to draw selection marquee box. All objects inside marquee box will be added to selection. If you hold **Alt** key after starting to drag, intersecting objects will be deselected. If you hold **Control** key after starting to drag, only objects fully enclosed by the marquee box will be considered for selection.

### Transform with Mouse

**Drag** a selected object in view to move selection in the plane perpendicular to the view. Hold **Shift** to constrain motion in planes aligned to the X, Y, Z axis.

**Alt + Drag** a selected object to rotate it relative to the view. Hold **Shift** to constrain rotation to Y and Z axis.

**Ctrl + Drag** a selected object to scale it.

### Transform with Keyboard

**Arrow Keys** will move selected objects along their local X, Y, Z axis.

**Alt + Arrow Keys** will rotate selected objects around X, Y axis.

**Ctrl + Arrow Keys** will scale selected objects uniformly.

Hold **Shift** for bigger increments during keyboard transforms.

## Scene Panel

Scene panel lists all the objects in the scene, their type, and their hierarchy.

**Click** on objects in the list to select them, **Alt + Click** to deselect, and **Shift + Click** to select a range of objects.

Drag an object onto another to reparent it. If you hold **Shift** key when the object is dropped, the object's world transform will be converted to new parent during reparenting.

If an object has children, a `-/+` button to the left of the name will let you collapse / expand the tree. **Shift + Click** the collapse button to toggle collapse on all containers on the same level of the hierarchy.

**Double Click** an object to center it in view.

![Scene Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-scene-panel.png)

Click **Delete** button or press **Delete** on keyboard to delete selected objects.

Click **Test Scene** button to test current scene in a new window, as it would appear if loaded by `THREE.PixelBoxScene` `populateWith()` method.

Click **Add Object** dropdown to pick a type of object to add to the scene from the menu. If you hold **Shift** when selecting an object, it will be added into the currently selected object, instead of next to it.

## Assets Panel

Assets are blueprints for PixelBox sprites. Modifying an asset updates all the PixelBox sprites in the scene.

Assets panel lists all PixelBox sprite assets in the scene, along with their use count. You can click the use count to select all PixelBox sprites that use that asset.

Click **Add to Scene** button to add PixelBox sprite with currently selected asset to the scene. If there's an object selected, the selected asset will be added as a sibling to selected. If you hold **Shift**, the asset will be added as a child of selected object.

You can also drag an asset onto an object in **Scene Panel**, or object label in the 3d view, to add PixelBox with selected asset.

Click **Rename** to rename the asset. Asset names must be unique to the scene.

Click **Delete** to delete the selected asset and all the PixelBox instances that use it (and their children).

![Assets Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-assets-panel.png)

Click **New** to create a new empty asset. **Scene Editor** will prompt you for asset name and size.

To edit an asset in [Sprite Editor](Sprite-Editor), **Double Click** on it in **Assets Panel**.

## Properties Panel

This panel lets you edit properties for selected objects.

All objects have common properties, such as name, position / rotation / scale, visibility, shadow flags. Objects also have properties specific to their type. These specialized properties are displayed when only one object is selected, or all objects selected are of the same type.

![Properties Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-properties-panel.png)

### Object3D Section

There some extra buttons in the **Object3D** section of Properties Panel. Store **XYZ**, **Rotation**, and **Scale** will store the corresponding values in memory, and **Restore** button will restore all stored values to selected object. This let you quickly copy exact position, or rotation, or scale from one object to another, without having to copy / paste values.

**Look At** lets you pick another object to rotate the selection to.

**From View** will move and orient selected object to match the editor's camera. Use this to position scene cameras by first position editor camera, then selecting the scene camera and clicking **From View**.

**To View** copies position and orientation from selected object to editor camera.

### Targeting Lights

Directional and Spot Lights require a target, an actual object to point at to work. Use **Look At** button in **Object3D** section, or click on the grey text box labeled "Target" in **Light** section of properties to pick target.

Note that if your Directional or Spot Light is child of a template, the target must be child of the same template.

### Custom Properties

Custom properties will become Javascript properties when the scene is populated with `populateWith` method of `THREE.PixelBoxScene`.

A property can be a generic _"JSON"_ type, or an reference to an object in the scene with _"Object3D"_ type.

_"JSON"_ means that the editor will attempt to JSON-encode the value you enter. If you enter valid JSON, the value can be an object, or an array. Numbers are valid as entered as well. If it's unable to `JSON.parse` the value, it will become a regular string.

_"Object3D"_ will let you pick an object in the scene (same as **Look At** button in **Object3D** section).

## Menus

![Menus](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-scene-menus.png)

### File / New Scene

**New Scene** will create a new scene. 

### File / Import

**Import** will display an import dialog. Import dialog expects you to **drag and drop files** into the window. You can only import previously saved *.scene* or *.b64* files. Importing a scene file will replace currently loaded scene for editing. Importing assets will add them to currently loaded scene. You can drag files into the **Scene Editor** without opening the dialog first - it will appear upon dragging the files over.

### File / Export

**Export** will open export dialog, letting you save your scene and assets.

**Faster Load** option causes the output JSON file to be uncompressed, and assets will be saved in raw format, which causes them to be loaded faster, but makes for a bigger file.

**LZString - compressed** option will compress the output using LZ compression algorithm in base64. The assets will be saved in string format which compresses better.

**Single File** packs all assets used in the scene into the *.scene* file. This is a convenient way to keep all things in one place.

**Separate Assets** will pack each asset into its own file. This is useful if you're reusing assets between scenes.

Click on each file to save it to disk.

### File / Hold, Fetch

**Hold** stores currently loaded scene and all PixelBox assets in application cache called *localStorage*. Note that if you're running **Scene Editor** from the web browser, *localStorage* is limited to about 5Mb, and storing scenes may result in lost data. Running the **Scene Editor** as Google Chrome extension gives you unlimited space.

**Fetch** restores the scene from *localStorage*, replacing currently loaded scene.

### File / Reset Editor

This command will clear storage, reset panel positions and any stored data in the **Scene Editor** and **Sprite Editor**.

### Edit / Copy, Cut

Copies currently selected objects, along with any children they have, and used assets, to the application buffer. This buffer will survive reload, or loading a new scene.

**Cut** will delete the selected object after copying.

### Edit / Paste, Paste Into

**Paste** will place currently copied objects into the scene. If there is an object selected, pasted objects will be pasted as siblings to selection.

**Paste Into** will place currently copied objects as a children of currently selected object.

### View / Show Options

**Show all labels** displays the names for all of scene objects in the 3D view.

**Selected objects only** displays only the names of selected objects in the scene.

**No labels** hides all object labels.

### View / Reset zoom

Resets the 3D view camera.

## About Templates and Instances

![Templates and Instances](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/docs-instances.png)

Checking **Template** box on an object makes that object and all its children part of a template. Templates don't appear in the scene, but can be instantiated in Javascript by calling `instantiate("templateName")` on `THREE.PixelBoxScene`, or by placing **Instances** of that template in the **Scene Editor**.

**Templates** and **Instances** let you quickly create an entire object hierarchy on demand (like spawning a plasma projectile with light already attached). It can also help design and maintain more complex levels in **Scene Editor**, because editing a template will immediately update all of the instances.

## About Anchors

Anchors are special containers that can exist on PixelBox sprites. They are part of the asset from which PixelBox sprite is created.

Anchors are intended to help, for example, to place a weapon in character's hand, and have that weapon move automatically as position of the hand changes with PixelBox sprite animation.

Anchors are to PixelBox sprites, what bone matrices are to an animated mesh model.

When you place an PixelBox sprite on the scene, anchors are generated and appear in the **Scene Panel** hierarchy under the sprite. Other objects can be attached to these anchors.

Anchors' names, positions, rotations, scale, and visibility are all defined in the asset itself, and are wholly dependent on the current animation state of the sprite.

Anchors can't be deleted in the **Scene Editor**, nor can they be moved, hidden, or reparented. If you wish to adjust the anchor itself, **Double Click** on the asset for that sprite in the **Asset Panel** and adjust anchor position in the [Sprite Editor](Sprite-Editor).

A special (optional) anchor with name *"PIVOT"* defines the origin / rotation point of a PixelBox sprite, and will not appear in scene hierarchy. 
