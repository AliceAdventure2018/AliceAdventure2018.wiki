## 1.Introduction
Alice Adventure Engine is a 2D adventure game engine based on PIXIjs, a WebGL game engine. 
[TODO]

system overview
[TODO]

## 2.Framework
**0) game manager**
the game manager is the highest level of a game. It creates all the components needed in a 2D point & click game. 

**1)stage and renderer**

#### Scene and Objects:
**2)scene manager**
Scene manager is a class to handle scene transitions in the game.
The scene manager has a parent container which contains all the scene containers in the game. Each scene container contains and manages the game objects within the scene.
Whenever a scene transition requested, the scene manager will update the current scene, make it visible and make other scenes invisible.

#### Plug-ins:
**3)inventory**
Inventory is an important concept in point and clicks adventure games. It is a space where players can collect, carry, and use objects through different scenes.
In Alice adventure engine, we provide a grid user interface like a shelf on the right side of the main game view. There are two reactions to interact with it, add an object into the inventory and remove an object from the inventory.
An inventory is actually similar to a scene but it has several special rules for displaying and interacting the objects. 
The inventory has a parent container which contains all the objects in the inventory. And it will display the properly scaled objects inside and aligned with the grid's view. And it will also make the object in inventory draggable by default.
Whenever an object is added or removed from the inventory, or the visibility of objects in the inventory is changed, the inventory update method will be called to relocate objects visible in the inventory.
The inventory also supports pagination. The user can scroll the mouse or click on the up and down arrow to turn pages.

**4)message box**
The message box is used to show text information. 
In Alice adventure engine, we provide a dialog window at the bottom of the game view and its size is dynamically responding the resolution of the game. The little window is listening to mouse click events.
The message box has a buffer of messages or dialogs the user wants to show. The messages will be shown one by one in the dialog window and when user click on the window it will move to the next message until the whole conversation ends, like ppt.


#### Interactions:
An interaction consists of three major things: the trigger event, the reactions after the event and the conditions under which the reactions will happen. These three components are managed respectively by event system, state manager, and reaction system.
**5)event system**


**6)state manager**


**7)reaction system**
