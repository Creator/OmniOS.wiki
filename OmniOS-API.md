# System API

## How do I interact with the OS?

###Methods:

* launch
* message
* setSideBarColor
* 

------------------------------------------------

## launch

Usage:

`OmniOS.newTask(Name,Title,Arguments)` 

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
