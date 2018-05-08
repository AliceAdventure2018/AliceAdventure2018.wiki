# Overview
The `Model` refers to the data structure behind the editor UI, relevant to operations recording, project representing, file saving, etc. Ideally, the `Model` is designed to be updated by `Controller` and maintained by `Model` itself, not recommended to control the UI directly. All `Model` scripts are under `app/Editor/Scripts/EditorScripts/` named `<class_name>.js`. 

# Classes
## `GameProperties` class 
An instance stores all data related to a project. Only one instance is allowed to be used at once. 
### Static properties
* `GameProperties.instance` reference to the only instance of `GameProperties`. `null` if no project is loaded. 
* `GameProperties.ProjectLoaded()` return if project is loaded.
* `GameProperties.SetViewSize(width, height)` store the data of scene view size which will be used to calculate canvas scalar when compiling. 
* `GameProperties.GetSceneById(id)` return the scene in `sceneList` according to the id. Return `null` if no scene matches the id. 
* `GameProperties.GetSceneObjectById(id)` return the object in `objectList` according to the id. Return `null` if no object matches the id. 
### Variables
* `this.sceneList` = `[]` reference to all the instances for `Scene` class
* `this.objectList` = `[]` reference to all the instances for `SceneObject` class
* `this.interactionList` = `[]` reference to all the instances for `Interaction` class
* `this.stateList` = `[]` reference to all the instances for `State` class
* `this.soundList` = `[]` reference to all the instances for `Sound` class
* `this.imageList` = `[]` reference to all the instances for `Image` class
* `this.settings` = `{resWidth, resHeight, inventoryGridNum, startScene, projectName}` user settings related to the building of project

`resWidth`: `number` indicates the width of resolution of the built game. 

`resHeight`: `number` indicates the height of resolution of the built game. 

`inventoryGridNum`: `number` indicates the allowed number of inventory grids in game. 

`startScene`: `number` the id of the scene that will be the start scene. 

`projectName: `string` the name of the project. 
## `Scene` class
## `SceneObject` class
## `Interaction` class
## `IEvent` class
## `State` class
## `IReaction` class
## `Sound` class
## `File` class
## `Menu` class (obsolete)