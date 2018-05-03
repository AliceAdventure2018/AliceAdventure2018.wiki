# Overview

JSON file is the standard format for AliceAdventure to save/load project data. It also serves as a bridge between front-end and backend: the Compiler will parse these object data and project settings into a JS file, the functionality of which depends on AliceAdventure Engine API. Each object, interaction, reaction, condition and event has an unique ID, so the Compiler will use this ID to access these data.

## SceneList
SceneList is a list of scenes that are added to the game.
* **ID**: [number] 

the unique id of this scene.


* **name**: [string] 

the name that user give to it.


## ObjectList
ObjectList is a list of object properties.
### Object
In AliceAdventure, each object must have following properties:
* **ID**:     [number] 

the unique id of this object.
* **name**:   [string]

 the name of this object.
* **src**:    [path] 

the path of the texture this object is using.
* **pos**:    [{number, number}] 

the position of this object on the canvas. The default setting is the center of the canvas.
* **anchor**: [{number, number}] 

The anchor sets the origin point of the texture. The default setting is {0.5,0.5} means the texture's origin is centered. Setting the anchor to 1,1 would mean the texture's origin point will be the bottom right corner.
* **scale**:   [{number, number}] The scale factor of this object. The default setting is {0.5, 0.5}.
* **clickable**： [boolean] True if this object can react to mouse-click.
* **draggable**: [boolean] True if this object can react to mouse dragging from one position on the screen to another.
* **bindScene**: [number] The id of the scene that this object belongs to.  