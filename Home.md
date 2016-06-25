# What is TWF?

TWF stands for "Turtles with Fuel", and it does exactly that - it is one approach to programming turtles in [ComputerCraft](http://www.computercraft.info/) (CC) (CC is itself a mod for [Minecraft](minecraft.net)), without disabling the fuel requirement in CC's configuration. This is the default setting for CC, however for my and many other CC programmers, it is much easier to get acquainted with the [CC API](www.computercraft.info/wiki/Category:APIs) without having to worry about fuel usage. 

After fuel usage, turtles (the name for CC robots) face another interesting challenge - random rebooting. Since Minecraft is a sandbox with a theoretically infinite world, not all of the world is loaded at once. Normally this is hidden from the user since in vanilla (unmodified) Minecraft it would require an elaborate setup with [redstone](http://minecraft.gamepedia.com/Redstone) in order to detect the discontinuity. However, since turtles are often given long-running tasks with an obvious starting and stopping point, it becomes readily apparent. When programming the turtle, this unloading and loading is no different from the turtle rebooting.

# Methodology

The first piece to recovering from these restarts seamlessly involves running a program again immediately after restarting. Luckily, CC will detect any files with the name "startup" and run it automatically when the turtle boots up. 

For TWFs part, it remembers the position and orientation of the turtle caused by movements the turtle makes, persists this through restarts, and provides a behavior tree that will naturally hide these implementation details away. The combination of these allow the programmer to create complex programs without worrying about recovery.

In order to calculate the state of the turtle after moving, TWF provides both direction and position class. Perhaps contrary to common sense, the word direction is often used in several distinct ways interchangeably; it is used to mean an absolute direction, a direction relative to another direction, and a location relative to another location. Absolute directions are what immediately comes to mind for most people - west, east, north, south. A direction relative to another direction is usually referred to with clocks - west is 90° counterclockwise of north. The final usage, relative to another location, can be divided into two parts - locations relative to an absolute direction, and locations relative to a relative direction. 

An example of locations relative to an absolute direction is "west of the mall", whereas locations relative to a relative direction are "to your left"; as one would expect, using something relative to compare to something relative is very ambiguous, but also the most common use-case. TWF does not attempt to force the programmer to think in only one of these methods, and supports all of above - however, some subtle mistakes can be avoided if the differences are kept in mind. As for position, due to the grid-based nature of Minecraft, it is almost never helpful to talk about position except in x-y-z offsets, so TWF uses a grid-system and follows the same axes as the base game.

Persisting the turtle's state through restarts is simply a matter of aggressive saving. Every object in TWF provides the necessary functionality to serialize it in two ways - directly to a string (using [textutils](www.computercraft.info/wiki/Textutils_(API))), and into a table. Serializing into a table allows for "nesting" the objects together, such as saving both position and direction in the same file with only one object to string serialization. Thus, TWF saves the state of the turtle, *including its fuel level*, immediately prior to performing any action. If the turtle then restarts before the action is completed, when that recovery file is loaded, the turtles fuel will match the saved fuel, and TWF knows that the action did not complete. If the fuel level is lower, then the action did complete and TWF can redo the calculations to figure out the new state of the turtle. If the turtle doesn't restart, TWF will save its state to a separate file and delete the recovery file. Thus, there is no point where the turtle might forget where it is!

The final piece of the puzzle is the behavior tree. If one were to use TWF with only the functionality already described, most of the programmer's code would involve preparing to move, moving, saving the turtles state, deleting the recover file, repeat. This would be incredibly tedious *and* wouldn't solve the original problem - while the programmer would know where the turtle is at all times, he would still have to write all the necessary code to figure out what the turtle was doing after restarts. Behavior trees allow for both saving where the turtle is *and* what the turtle is doing, all while providing a way to abstract away the saving/loading!

# API Overview

The API is *not* saved or loaded using the library pattern that CC provides. At the cost of going against the grain, this allows for TWF to avoid cluttering the global namespace excessively or accidentally, allows for better modularity, and makes in-line usage examples more immediately obvious. For the user's part, the only difference is where normally one would use `os.loadAPI`, they should instead use `dofile`. Due to defensive if statements, this will not cause objects to be regenerated if TWF has already been loaded.


## API Reference

### twf.movement

#### twf.movement.direction

A relative direction is FORWARD/LEFT/RIGHT/BACK/UP/DOWN, whereas an absolute direction is NORTH/EAST/SOUTH/WEST/UP/DOWN. Alas, this causes some ambiguity for UP/DOWN, however this is alleviated since altering UP/DOWN doesn't affect it (since the turtle can never be oriented up or down).

**Constants**

    NORTH - Cardinal north
    EAST  - Cardinal east
    SOUTH - Cardinal south
    WEST  - Cardinal west
    UP    - Against gravity
    DOWN  - With gravity
    
    NEGATIVE_Z - Synonym for NORTH
    POSITIVE_X - Synonym for EAST
    POSITIVE_Z - Synonym for SOUTH
    NEGATIVE_X - Synonym for WEST
    POSITIVE_Y - Synonym for UP
    NEGATIVE_Y - Synonym for DOWN
    
    FORWARD - Something forward (of something)
    RIGHT   - Something to the right (of something)
    BACK    - Something behind (something)
    LEFT    - Something left (of something)

    CLOCKWISE         - Synonym to RIGHT (looking down from above)
    COUNTER_CLOCKWISE - Synonym to LEFT (looking down from above)

Functions

---

changeInX(dir)

Returns the change in x by going in the specified absolute direction one unit.

Params:

1. dir - twf.movement.direction absolute direction

Return Value
  A number for the change in x when moving in the specified direction

Usage:

    dofile('twf_movement.lua')
    local direction = twf.movement.direction

    -- prints 1
    print(direction.changeInY(direction.UP)) 
