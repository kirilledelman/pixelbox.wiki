# Scene Editor

PixelBox Scene Editor is designed to edit and output *.scene* files. These files contain scene definitions, used to construct / populate instances of `THREE.PixelBoxScene` using `populateWith` method.

## Installation

Scene Editor can [run in a browser](http://gogoat.com/pixelbox/editor) (Google Chrome strongly recommended). The preferred method, however is to run as Google Chrome extension.

Open Google Chrome, click **Window / Extensions**, or click the options button and choose **More Tools / Extensions**.

Drag *PixelBox Editor.crx* supplied with the project to this window. Chrome will prompt you to add PixelBox Editor to extensions. After it's added, you should be able to find PixelBox Editor in [Google Apps Shortcut](https://support.google.com/chrome_webstore/answer/1054233?hl=en). The source code for the editor is in */editor* folder of this project.

![Scene Editor screenshot](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/editor-screen-1.png)

## Scene Panel

Scene panel lists all the objects in the scene and their hierarchy.

**Click** on objects to select them, **Alt + Click** to deselect, and **Shift + Click** to select a range of objects.

Drag an object onto another to reparent it. If you hold **Shift** key when the object is dropped, the object's world transform will be converted to new parent during reparenting.

If an object has children, a `-/+` button to the left of the name will let you collapse / expand the tree. **Shift + Click** the collapse button to toggle collapse on all containers on the same level of the hierarchy.



![Scene Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/editor-screen-scene.png)

## Assets Panel

Assets panel

![Assets Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/editor-screen-assets.png)

## Properties Panel

![Properties Panel](https://raw.githubusercontent.com/kirilledelman/pixelbox/master/images/editor-screen-properties.png)

## File

## Edit

## View