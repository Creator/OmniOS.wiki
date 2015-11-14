# OmniOS API

## How do I interact with OmniOS?

### Methods:

* [`launch`](https://github.com/Creator/OmniOS/wiki/OmniOS-API#launch)
* [`message`](https://github.com/Creator/OmniOS/wiki/OmniOS-API#message)
* [`setSidebarColor`](https://github.com/Creator/OmniOS/wiki/OmniOS-API#setSidebarColor)
* [`setSidebarTextColor`](https://github.com/Creator/OmniOS/wiki/OmniOS-API#setSidebarTextColor)
* [`getName`](https://github.com/Creator/OmniOS/wiki/OmniOS-API#getName)  
* [`getRunning`](https://github.com/Creator/OmniOS/wiki/OmniOS-API#getRunning)  
* [`getMessages`](https://github.com/Creator/OmniOS/wiki/OmniOS-API#getMessages)
* [`broadcast`](https://github.com/Creator/OmniOS/wiki/OmniOS-API#broadcast)  
* [`switch`](https://github.com/Creator/OmniOS/wiki/OmniOS-API#switch)  
* [`list`](https://github.com/Creator/OmniOS/wiki/OmniOS-API#list)

### Variables:

* [`tag`](https://github.com/Creator/OmniOS/wiki/OmniOS-API#tag)  
* [`version`](https://github.com/Creator/OmniOS/wiki/OmniOS-API#version)  

------------------------------------------------

# Methods

----------------------

## launch

`launch` allows you to start a new thread.

Usage:

`OmniOS.launch(name,parent,...)`

1. `name`: the name of the program you want to launch. The file `OmniOS/Programs/<name>/Main.lua` will be run. All programs are stored in the directory `OmniOS/Programs/`.

2. `parent`: the place the program is drawn to. Usually `term`, but can also be `monitor`. Note that using `term.current()` is not necessary since the OmniOS API will do that itself.

3. `...`: the arguments you pass to the program.

Example:
`OmniOS.launch("Compress",term,"OmniOS","OmniOS_15w45a")`

--------------------------------

## message

`message` allows you to use the inter-process communication system. The function sends messages to another thread. The messages can then be retrieved in two ways. The first one is through the function [`getMessages`](https://github.com/Creator/OmniOS/wiki/OmniOS-API#getMessages) or by putting `Kernel_messages` as the first argument to `coroutine.yield`.

Usage:  

`OmniOS.message(thread,message)`  

1. `thread`: the thread the message should be sent to. It has to be a number. If you don't know the number of the thread, you can retrieve all the information about the thread through [`list`](https://github.com/Creator/OmniOS/wiki/OmniOS-API#list).

2. `message`: this can be any variable type. Even a thread. Don't believe me? Try for yourself.

Example:  
`OmniOS.message(3,{aFunc = function() print("wow") end, aThread = coroutine.wrap( function() while true do print("mor wow")  coroutine.yield() end end)})`

--------------------------------------------------

## setSidebarColor

`setSidebarColor` allows you to change the color of the sidebar. Pretty nice, isn't it?  

Usage:  

`OmniOS.setSidebarColor(color)`

1. `color`: the color the sidebar will be set to.

Example:  
`OmniOS.setSidebarColor(colors.cyan)`  

-------------------------------------------

## setSidebarTextColor

`setSidebarTextColor` allows you to change the text color of the sidebar. Pretty nice too, isn't it?  

Usage:  

`OmniOS.setSidebarTextColor(color)`

1. `color`: the color the text in the sidebar will be set to. The text is always `<`.

Example:  
`OmniOS.setSidebarTextColor(colors.orange)`  

------------------------------------------------

## getName  

`getName` allows you to get the name of a thread by passing the number as an argument.  

Usage:  

`OmniOS.getName(id)`  

1. `id`: the id of the process you want to get the name of.

Example:  
`OmniOS.getName(2)`

------

## getRunning  

`getRunning` returns the id of the currently running process.

Usage:  

`OmniOS.getRunning()`  

-----------

## getMessages  

`getMessages` returns the messages sent to the process the function is called from.  

Usage:  

`OmniOS.getMessages()`  

------------------------

## broadcast  

`broadcast` is similar to [`message`](https://github.com/Creator/OmniOS/wiki/OmniOS-API#message), but it sends the message to all the processes.  

Usage:  

`OmniOS.broadcast(message)`  

1. `message`: the variable of any type sent to the other routines, including itself. That will change when I get time.  

Example:  

`OmniOS.broadcast("Hello, world!")`

------------

## switch

`switch` allows you to put another process in the foreground, that is to make it directly draw to the screen and catch be the only process catching the following events: `key`, `mouse_click`, `paste`, `char`, `terminate`, `mouse_scroll`, `mouse_drag`, `key_up`, `mouse_up`.

Usage:  

`OmniOS.switch(id)`

1. `id`: the id of the process you are switching to.  

Example:

`OmniOS.switch(1)`

---------------------

## list  

`list` allows you to get a list of all the processes and some other useful information about them.

Usage:  

`OmniOS.list()`

---------

# Variables

---------------

## tag

The build number of OmniOS. They always follow this pattern: `yy`.."w"..`ww`..`letter`.

--------------------

## version

The version the project is in, like `alpha`, `beta`, or `1.0`.
