# Simple controller tutorial
**WIP**  
In this tutorial, I will be going through how to program a controller using the abstraction layer we've made. I will be re-creating the controller found in the repository at `/player_controllers/ExamplePlayerControllerWithAbstraction.py`

## Simple movement and avoidance
First, we'll set up the code by importing the abstraction layer module, and the webots robot controller module for python so we can interact with webots in the controller.
```python
from abstractionLayer import *
from controller import Robot
```

Let's create our robot object so we can control the robot within the Erebus simulation and set up a few extra variables.
```python
myRobot = Robot()
robotMaxSpeed = 10

timeStep = 32

#get distance sensors
sensors = get_distance_sensors(myRobot, timeStep)
```
We'll set `robotMaxSpeed` to 10 to use later in making our robot move.  
We set the time step used by the controller for physics simulation times, we'll set this to 32 as that is the default webots value.  
We'll get the sensors on the robot using the abstraction API function `get_distance_sensors` and store them in a list called sensors to use later.  

The robot is pretty stationary for the moment, so lets make it move forwards by adding this piece of code.
```python
while myRobot.step(timeStep) != -1:
    move_forward(myRobot, robotMaxSpeed)   
```
`myRobot.step(timeStep)` is a function called to step through the simulation and tell webots to simulate the controller. If this isn't called somewhere in your code the code will not run.  
`myRobot.step(timeStep) != -1` will check if the simulation is running.  
Then we'll call the pre-made function `move_foward`, passing in our robot object and the max speed we set our robot (10).  

Brilliant, our robot moves forward! The code so far:  
```python
from abstractionLayer import *
from controller import Robot

myRobot = Robot()
robotMaxSpeed = 10

timeStep = 32

#get distance sensors
sensors = get_distance_sensors(myRobot, timeStep)

while myRobot.step(timeStep) != -1:
    move_forward(myRobot, robotMaxSpeed)   
```
---
Its no good if our robot will continuously drive into a wall, so let's make it avoid some basic obstacles as best we can.  
First, we must identify the sensors on the robot. As we used the `get_distance_sensors` function, we how have a list of length 7. Lets visualise the sensors to have a better idea of where they are on the robot.  
```
        3   4  	
        ______
     2 /      \ 5
    1 /        \ 6
    0 |        | 7
      |        |
      |        |
      ----------
```
From this diagram, we can dedicate index 0,1 and 2 to the robot's 'left' sensors. 3 and 4 to 'front' sensors and 5, 6 and 7 to 'right' sensors. Let's implement this in code and use 3 and 4 to avoid obstacles in front of the robot.
```python
#front sensors
while myRobot.step(timeStep) != -1:
    if sensors[3].getValue() > 400 or sensors[4].getValue() > 400 :
        set_wheels(myRobot, -0.5 * robotMaxSpeed, -1 * robotMaxSpeed)
    else:
        move_forward(myRobot, robotMaxSpeed)  
```
Here, we check that both sensors 3 and 4 values are greater than 400, this being our distance threshold of how close we want our robot to be to a wall before the robot turns.  
We'll set the wheels to some factor of the max speed, so `-0.5 * robotMaxSpeed, -1 * robotMaxSpeed` will make the robot move backwards, turning slightly to the left.  
Lets do the same for the rest of the sensors.  
```python
while myRobot.step(timeStep) != -1:
        
    if sensors[3].getValue() > 400 or sensors[4].getValue() > 400 :
        #front sensors
        set_wheels(myRobot, -0.5 * robotMaxSpeed, -1 * robotMaxSpeed)
    elif sensors[0].getValue() > 900 or sensors[1].getValue() > 900 or sensors[2].getValue() > 900 :
        #left sensors
        set_wheels(myRobot, 0.6 * robotMaxSpeed, -0.2 * robotMaxSpeed)
    elif sensors[5].getValue() > 900 or sensors[6].getValue() > 900 or sensors[7].getValue() > 900:
        #right sensors
        set_wheels(myRobot, -0.2 * robotMaxSpeed, 0.6 * robotMaxSpeed)
    else:
        #move forward
        move_forward(myRobot, robotMaxSpeed)   

```
And that's it! The basic movement of your robot has been created. Next, we'll look into how to we can pick up humans to gain some points! Here is the final code:  
```python
from abstractionLayer import *
from controller import Robot

myRobot = Robot()
robotMaxSpeed = 10

timeStep = 32

#get distance sensors
sensors = get_distance_sensors(myRobot, timeStep)

while myRobot.step(timeStep) != -1:
        
    if sensors[3].getValue() > 400 or sensors[4].getValue() > 400 :
        #front sensors
        set_wheels(myRobot, -0.5 * robotMaxSpeed, -1 * robotMaxSpeed)
    elif sensors[0].getValue() > 900 or sensors[1].getValue() > 900 or sensors[2].getValue() > 900 :
        #left sensors
        set_wheels(myRobot, 0.6 * robotMaxSpeed, -0.2 * robotMaxSpeed)
    elif sensors[5].getValue() > 900 or sensors[6].getValue() > 900 or sensors[7].getValue() > 900:
        #right sensors
        set_wheels(myRobot, -0.2 * robotMaxSpeed, 0.6 * robotMaxSpeed)
    else:
        #move forward
        move_forward(myRobot, robotMaxSpeed)   
```
## Human pickup mechanics
The best way to go about picking up human would be to use the camera to find and move towards them.