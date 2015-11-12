# OmniOS API

## How do I interact with OmniOS?

###Methods:

* launch
* message
* setSideBarColor
* setSidebarTextColor  
* getName  
* getRunning  
* getMessages
* broadcast  
* switch  

------------------------------------------------

## launch

Usage:

`OmniOS.launch(name,parent)`

1. Name: The name of the program you want to launch. All programs are stored in the directory
 `TheOS/Programs/`.

2. Title: The title of the program you are running.

3. Arguments: I guess this pretty self explanatory.

Example:

`System.newTask("FileX","File Browser","copy","TheOS","TheOS.backup")`

This command loads the FileX programs, sets its title to File Browser and passes the arguments "copy","TheOS" and "TheOS.backup".

--------------------------------

##Reboot

Usage:

`System.reboot()`


***
