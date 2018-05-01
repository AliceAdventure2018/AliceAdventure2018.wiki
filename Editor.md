# Overview
The Alice's Adventure application's editor is developed under MVC(`Model`, `View`, `Controller`) structure. By design, the `View` refers to the `html` pages with some UI-level scripts; the `Model` refers to the data structure behind the UI; the `Controller` refers to the UI manager who binds the data from `Model` to `View` and handles the user operation from `View` to update the data in `Model`. Look into each page for detailed information: 

[Model](https://github.com/AliceAdventure2018/AliceAdventure2018/wiki/Editor-Model)

[View](https://github.com/AliceAdventure2018/AliceAdventure2018/wiki/Editor-View)

[Controller](https://github.com/AliceAdventure2018/AliceAdventure2018/wiki/Editor-Controller)

# Scripts structure: 
## * `main.js`
The editor relies on `node.js` and `electron`, which starts a main thread defined in `main.js` under `app/`. 
The main thread controls several rendering threads for different pages. 

## * `index.js`
The pages are linked to `index.js` in `app/Editor/`, which overall controls the pages. 

## * `AliceEditor.js`
This is the wrapped up API of the editor scripts (`Model` and `Controller`). All the exposed classes should be accessed here. 