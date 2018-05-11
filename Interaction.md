Interactions compose the game logic in the game and make it alive.

## Interaction System

Based our the design of interactions in the adventure game, an interaction consists of three major things: 
* An event: to trigger the interaction
* Conditions: the condition limitation for the reactions.
* Reactions: a list of reactions that happen if the conditions are satisfied after the event is triggered.

And they are respectively controlled by event system, state manager and reaction system.


## Event System
In Alice event system, each event is registered with a unique message and a callback function which contains the conditions checking and reactions inside.

The event system now supports 5 kinds of different events.

**(1) when clicking on an object**

Emitter: click event is registered on the object(PIXI Sprite). When the sprite is clicked it will directly call the handler function 

Handler: handler is the DIY_CLICK function of an object instance.

**(2) when using object A on object B**

Emitter: when an object is dropped, the system will test if the object collides with the objects in current scene or inventory. And emit a ‘using A on B' message to the event system.

Handler: When receiving a registered event message, the system will call the callback function of it.

**(3) when combining object A and object B**

Emitter: when an object is dropped, the system will test if the object collides with the objects in current scene or inventory. And emit a ‘combine A with B’ and ‘combine B with A' message to the event system.

Handler: When receiving a registered event message, the system will call the callback function of it.

**(4) when state changes**

Emitter: when a state is changed by a set state reaction, the state manager will set up the new value and also check if the new value is different with the old value. If so, the state manager will emit ’state S changes to V’ message.

Handler: When receiving a registered event message, the system will call the callback function of it.

**(5) when entering a scene**

Emitter: when a scene transition happens, the scene manager will emit a ’transit to scene S’ message to the event system

Handler: When receiving a registered event message, the system will call the callback function of it.


## State Manager
State manager has a dictionary to store key value pairs of states and values defined by the user. And there are get and set function to read and write the state value. 

In the condition part of an interaction, users will need to compare the value in state dictionary with the desired value.
When setting a new value to the state, the manager will also emit a state change message to the event system.


## Reaction System
The reaction system provides reaction APIs to build interactions. It contains x different reaction APIs that cover most basic logic in the adventure game.

1. set state
2. go to scene
3. add into inventory
4. remove object
5. show object
6. hide object
7. show dialog
8. play sound
9. stop sound
10. show inventory
11. hide inventory
12. move object to scene
13. move object to position
14. make object clickable
15. make object draggable
