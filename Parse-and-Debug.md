## Overview
`SimpleParser.js` parses the `JSON `file, report the syntax error, semantic errors, and invalid-path error. After successfully parsing the JSON, `SimpleParser.js` will generate `JS `code and a `HTML` file.

### The General Order of Parsing
1. Use `fs-extra.readJsonSync` to parse the `JSON` file

2. When going through the project data, if any syntax, semantic, and invalid-path error occurs, `Compiler` will stop parsing immediately and report the error to front-end. Errors include:

* Setting error: the number of grim in the inventory must be larger than or equal to 5.

* Invalid-path error: 
    1. File path does not exist.
    2. The file extension does not match jpg/jpeg/png for images or wav/mp3 for audio.

* Syntax error: Since the front-end uses block-based coding, we generally don't need to worry about syntax error. However, there still is the null error we need to take care. When the user leaves the any interaction box empty, the JSON file will write null for that value. For example, the reported error  will be

     `ERROR: for reaction[Change state] of Interaction Box: " + title + ", you must fill the blank before running it. If you don't need this interaction box, please delete it.`

* Semantic error:
   1. Type checking: For example, "Error: x and y of the position[x,y] must be defined as numbers".
   2. Scope checking: It will report an error if an interaction references ID of a nonexistent object, state, or scenes.
             

### The General Order of Code Generation
1. Check if the project file is successfully parsed and contains all the required structure.
2. Check if everything in the setting is right.
3. Generate code to set up the game.
4. Generate code to set up the SoundList, SceneList, and StatesList for later reference.
5. Generate code for the properties of each object.
6. Generate Interactions.
7. Find the start scene, and generate code to start the game.

If any step encounters an error, `Compiler` will stop immediately and report the error message to the front-end.