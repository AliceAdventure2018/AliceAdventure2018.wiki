# Overview
The `Model` refers to the data structure behind the editor UI, relevant to operations recording, project representing, file saving, etc. Ideally, the `Model` is designed to be updated by `Controller` and maintained by `Model` itself, not recommended to control the UI directly. All `Model` scripts are under `app/Editor/Scripts/EditorScripts/` named `<class_name>.js`. 

# Classes
## `GameProperties` class 
An instance stores all data related to a project. Only one instance is allowed to be used at once. 
### Static properties
* `GameProperties.instance` reference to the only instance of `GameProperties`. `null` if no project is loaded. 
* `GameProperties.ProjectLoaded()` return if project is loaded.
* `GameProperties.SetViewSize(width, height)` store the data of scene view size which will be used to calculate canvas scalar when compiling. 
### Methods
## `Scene` class
## `SceneObject` class
## `Interaction` class
## `IEvent` class
## `State` class
## `IReaction` class
## `Sound` class
## `File` class
## `Menu` class (obsolete)