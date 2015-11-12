# OmniOS API

## How do I interact with OmniOS?

### Methods:

* launch
* message
* setSideBarColor
* setSidebarTextColor  
* getName  
* getRunning  
* getMessages
* broadcast  
* switch  

### Variables

* tag  
* version  

------------------------------------------------

## launch

This function allows you to start a new thread.

Usage:

`OmniOS.launch(name,parent,...)`

1. name: the name of the program you want to launch. The file `OmniOS/Programs/<name>/Main.lua` will be run. All programs are stored in the directory `OmniOS/Programs/`.

2. parent: the place the program is drawn to. Usually `term`, but can also be `monitor`. Note that using `term.current()` is not necessary since the OmniOS API will do that itself.

3. ...: the arguments you pass to the program.

Example:
`OmniOS.launch("Compress",term,"OmniOS","OmniOS_15w45a")`

--------------------------------

## message

This functions allows you to use the inter-process communication system. The function send messages to another thread. The messages can be retrieved in two ways. The first one is through the function 


***
