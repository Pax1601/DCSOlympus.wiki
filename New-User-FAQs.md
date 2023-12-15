## What are robots?
Robots are units in the mission from the Mission Editor (ME). Their instructions come from DCS. Any unit from the ME will be a robot by default: their behavior will be the same as it would have been if Olympus was not installed. See below to learn how to take control of robots. NOTE: any ME unit that contains the word "Olympus" in its name will NOT be a robot and will be under Olympus control from the start. 

## Why can't I control robots?
Robots are protected by default.  Robots (DCS-controlled units) often have mission-critical triggers on them as deleting them could break the mission logic or potentially crash the mission.  In order to avoid this as much as possible, you need to remove the protection by toggling the lock at the top of the screen, next to the Robot visibility control.

## Why can't I spawn anything? I see the icon but it disappears.
1. Ensure you have a connection to the server (check connection panel)
2. Ensure that the server isn't paused

## Why are units not doing what I told them?
In some situation, the unit AI overrides all the commands given by Olympus. This usually happens in the following cases:
1. the unit has been damaged and is returning to base
2. the unit is out of fuel
3. the unit is defending itself from an active threat
4. the unit is unable to perform the task (e.g. bombing without bombs)
5. the unit is engaging a target

The last option can catch you off guard if you set ROE to "free", because the unit will attack any enemy it can detect and engage. If you want full control over a unit, set it to ROE "hold" and to no reaction to threat.

## Why is my unit not performing "Fire at point"?
Fire at point requires that the target is in range ant that the unit has direct line of sight to it. Make sure this is true. If you want the unit to shoot even if these conditions are not met, use the "Simulated fire fight" options. This will override any check and the unit will try and shoot at the target.

## What are scenic functions and how do they work?
Scenic functions (Scenic AAA and Dynamic accuracy AAA) are two options for Anti Aircraft Artillery that are intended for increasing user immersion. Because of their internal mechanics, these functions work correctly only if performed by **neutral** units. To choose the "coalition" of a neutral unit when performing scenic functions, use the "Operate as" toggle from the Unit Control Panel.
### Scenic AAA
If selected, the unit will shoot in the air randomly whenever an enemy unit is nearby.
### Dynamic accuracy AAA
If selected, the unit will shoot at any nearby enemy unit. However, the precision of the shots can be controlled by the user from the Unit Control Panel: use the Shots scatter to decide how precise the unit is and the Shots intensity to choose how often the unit will adjust its aim.