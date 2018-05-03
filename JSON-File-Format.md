# Overview

JSON file is the standard format for AliceAdventure to save/load project data. It also serves as a bridge between front-end and backend: the Compiler will parse these object data and project settings into a JS file, the functionality of which depends on AliceAdventure Engine API. Each object, interaction, reaction, condition and event has an unique ID, so the Compiler will use this ID to access these data.

## SceneList
SceneList is a list of scenes that are added to the game.
* **ID**: `[number]` the unique id of this scene.


* **name**: `[string]` the name that user give to it.


## ObjectList
ObjectList is a list of object properties.In AliceAdventure, each object must have following properties:
* **ID**:     `[number]` the unique id of this object.

* **name**:   `[string]` the name of this object.

* **src**:    `[path]` the path of the texture this object is using.

* **pos**:    `[{number, number}]` the position of this object on the canvas. The default setting is the center of the canvas.

* **anchor**: `[{number, number}]` The anchor sets the origin point of the texture. The default setting is {0.5,0.5} means the texture's origin is centered. Setting the anchor to 1,1 would mean the texture's origin point will be the bottom right corner.

* **scale**:   `[{number, number}]` The scale factor of this object. The default setting is {0.5, 0.5}.

* **clickable**： `[boolean]` True if this object can react to mouse-click.

* **draggable**: `[boolean]` True if this object can react to mouse dragging from one position on the screen to another.

* **bindScene**: `[number]` The id of the scene that this object belongs to.  


## InteractionList
InteractionList is a list of interactions, which is composed of:
* **id**: `[number]` the unique id of this interaction

* **title**: `[string]` the name of this interaction.

* **event**: `[{type, args}]` the event that triggers this reaction. The details about event types, arguments and functionalities will be explained later this page.

* **conditionList**: `[{..}]` the list of conditions in this interaction. The relationship between each condition is `&&`. The details will be explained later this page.

* **reactionList**: `[{..}]` the list of reactions in this interaction. Those reactions will be executed in order.

* **max**: `[boolean]` whether this interaction box window is maximized.

The logic structure for an interaction is:

    When this action takes place:
         if satisfies condition && condition_1 && ...:
                  Do reaction.
                  Do reaction_1 ....


## Settings
Settings are the game settings which specifies the following properties:
* **resWidth**,  **resHeight**: `[number]` The resolution width and height for the game canvas. The available resolution choices are 1600 x 1200, 1280 x 960, 800 x 600, 640 x 480. The **default setting** is 1280 x 960.

* **inventoryGridNum**: `[number]` the size of the inventory.

* **startScene**: `[number]` the id of the initial scene of the game.

* **projectName**: `[string]` the name of this game.

## ProjectData
The project data for the front end.
* **idCounter**: `[number]` the current (last) id this project is using. The id is always accumulating even if the user deletes an object / scene / interaction.

* **viewWidth**, **viewHeight**: `[number]` the width and the height of the canvas in the editor. So the actual positionin the game.js file should be

        x = saved_x * resWidth / viewWdith;
        y = saved_y * resHeight / viewHeight;


## Event
Event is the trigger action for an interaction. It contains two parameters: **type** and **arg**, which is different for each type.


 	 type     name          args_num        template
	-----------------------------------------------------------
	 0     Click on A          1           # is clicked on
	 1     Use A on B          2           # is used on #
	 2(depreciated)Observe A   1           # is observed
	 3     Combine A with B    2           # is combined with # 
	 4     State A -> B        2           when state A is changed to B 
	 5     Scene -> #          1           when scene transit to #
	------------------------------------------------------------

## Condition
Condition specifies if-statements within the interaction. It contains two parameters:
* **id** `[number]` the id of the global states, which should be the left-hand side of the equation.

* **value** `[boolean]` the right-hand side of the equation


## Reaction
Reaction is the reponse action to the event and condition. It contains two parameters: **type** and **arg**, which is different for each type.

      type      name             args                template
     -----------------------------------------------------------------------------------
      0     set state         [stateID, bool]       change (state of this ID) to (bool)
      1   transit to scene    [sceneID]             transite to scene of this ID
      2   put into inventory  [objID]               put object of this ID INTO inventory
      3   remove out of inv   [objID]               remove object of this ID OUT OF inventory
      4   make visible        [objID]               make object visible
      5   make invisible      [objID]               make object invisible
      6   make interactive    [objID]               make object of this ID interactive
      7   make UNinteractive  [objID]               make object of this ID UNinteractive
      8   show message box    [string]              show message box 
      9   play music          [soundID, bool]       play music of this ID, and loop it if bool is true
     10   show inventory      []                    show inventory
     11   hide inventory      []                    show inventory
     12   moveObjToScene      [obj, sceneID]        move object # to scene # 
     13   setObjLocation      [obj, x, y]	    move object # to (x, y)
     14   stop music          [soundID]             stop playing sound of this ID