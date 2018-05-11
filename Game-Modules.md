## Scene Manager
Scene manager is a module to handle all scene transitions in the game, which means it controls which group of objects to show on the screen.

The scene manager has a parent container which contains all the scene containers in the game. The property, current scene, stores the reference of a scene, and it will be always visible.

To transit the scene, user can use reaction `transit to scene S`. Whenever a scene transition is requested, the scene manager will update the current scene and make other scenes invisible and also send a scene transition event to the event system.

## Inventory
Inventory is an important component in typical point & click adventure games. It is a space where players can collect, store, and use objects through different scenes. In the game, players can click and drag items in the inventory and they can click the up and down buttons or scroll the mouse wheel to turn pages.

In the engine, we provide an grid user interface like a shelf on the right side of the main game view. 

There are two reactions in the API related to inventory, `add an object into inventory` and `remove an object from inventory`.

The essence of the inventory is actually the same as a scene, but it has its default background and several special rules for displaying and interacting with the objects. 

As for the background, the inventory is constructed by square image units, so the inventory view size is dynamic to the game canvas height and the grids number of the inventory. The inventory has a parent container which contains all the objects in the inventory.

As for the rules, once an object is added into the inventory, it will be placed on the next available grid, be scaled down to fit in the grid and be set to be draggable by default. Whenever an object is added or remove from the inventory, or the visibility of objects in the inventory is changed, the inventory update method will be called to relocate visible objects in the inventory.


## Message Box
Message box is where to show dialog or text information in the game.  

In the game view, there will be a small window at the bottom of the game view and it's size is dynamically responding to the resolution of the game.

To show text information on message box, users can use the reaction `show dialog`. The massage box holds a buffer of messages(dialogs) the user wants to show. The messages will be shown one by one in the dialog window and when user click on everywhere, it will move on to the next message until the whole conversation is end, just like power point.

In an interaction, the reactions are placed and executed sequentially in order. Base on research and play-tests, it is more intuitive to execute next reactions after the dialog reaction when the player ends the message box by clicking. To achieve this effect, we put all reactions after the dialog reaction into the call back function of the dialog reaction. When the dialog is end, the call back function will be called so that the reactions will be continued.


## Sound Manager
The sound manager wraps up the PIXI sound lib, and manages a dictionary of sounds. It provides playing sound function and stoping sound function.