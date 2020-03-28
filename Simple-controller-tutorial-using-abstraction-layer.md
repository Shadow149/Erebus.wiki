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
And that's it! The basic movement of your robot has been created. Next, we'll look into how to we can pick up humans to gain some points!
### Here is the final code:  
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
We need to wait next to a human for 2 seconds completely still to pick up a human. We'll use the camera so the robot knows where a human is.  
First, let's get the camera sensor in a similar way we did with the distance sensors outside and before of the while loop.  
```python
#get camera node
camera = get_camera(myRobot)

collecting = False
startTime = 99999999999
```
We'll also add some extra variables but I'll explain them a little bit more when we need them.
Underneath that code we'll create a function to use when the robot is picking up the human.
```python
def collectingHuman(message: str):
    set_wheels(myRobot, 0, 0)
    print(message)
```
This will make sure the robot is stopped and we'll also print out a message into the console when this is happening.  
Now we need to modify the code within the while loop to make sure we can find the human.
```python
while myRobot.step(timeStep) != -1:
    
    objects = camera.getRecognitionObjects()
    
    #---------------------------------------------------
    #WALL DETECTION CODE FROM PREVIOUS PART OF TUTORIAL
    #---------------------------------------------------    
    
    #for all found objects detected
    for item in objects:
        #if item is color of human
        if item.get_colors() == [0,0,0]:
            #get relative object position from robot
            position = item.get_position()
            
            #if objects within 0.5 meters
            if abs(position[0]) < 0.5 and abs(position[2]) < 0.5:
                #get start time for action
                startTime = myRobot.getTime()
                collecting = True 
```
Here, we set the variable `objects = camera.getRecognitionObjects()` to get a list of all detectable objects found by the camera.  
We'll iterate through all these elements in the list and check if the detection colour of the object is the same as humans, which is `[0,0,0]`.  
If it is, we'll get the humans position (x and z components, y isn't needed as the map is a level plain) and check if it's within half a meter away from the robot. Within this distance, the robot can pick up the human.  
Here we can set the `startTime = myRobot.getTime()` so we know the exact time we were able to pick up the human, so we can time 2 seconds for pick up.  
Now, this code doesn't do anything for the moment, so we need to add some if statements so the robot will stop what it's doing while it's collecting the human.
```python
while myRobot.step(timeStep) != -1:
    
    objects = camera.getRecognitionObjects()
    
    if not collecting:
        if sensors[4].getValue() > 400 or sensors[5].getValue() > 400 :
            #left sensors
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
            
        
        #for all found objects detected
        for item in objects:
            #if item is color of human
            if item.get_colors() == [0,0,0]:
                #get relative object position from robot
                position = item.get_position()
                
                #if objects within 0.5 meters
                if abs(position[0]) < 0.5 and abs(position[2]) < 0.5:
                    #get start time for action
                    startTime = myRobot.getTime()
                    collecting = True 
    
    else:
        if action(myRobot, startTime, 3, collectingHuman, "collecting..."):
            collecting = False
```
We'll wrap all the detection code in an if statement testing if we aren't collecting. If we are, we can time how long we wait.
```python
if action(myRobot, startTime, 3, collectingHuman, "collecting..."):
    collecting = False
```
Here, we use the abstraction layer function `action` to time 3 second to stop and collect the human (3 seconds to account for the robot having to slow down to 0 velocity for pick up). We'll pass in the `startTime` so we can time 3 seconds, and pass in the function `collectingHuman` we created to be called while the robot is waiting for 3 seconds. We pass in `"collecting..."` as this is then passed into our `collectingHuman` function to print out the message!  
We are now done! The robot moves around the map avoiding walls, and if it comes into contact with a human, it will wait and pick it up.  
What is left to do is to deposit the human for even more points. We could look into activity collection and how we could make the robot move towards a human or activity if it sees one.  
### Final code:  
```python
from abstractionLayer import *
from controller import Robot

myRobot = Robot()
robotMaxSpeed = 10

timeStep = 32

#get distance sensors
sensors = get_distance_sensors(myRobot, timeStep)
#get camera node
camera = get_camera(myRobot)

collecting = False
startTime = 99999999999

def collectingHuman(message: str):
    set_wheels(myRobot, 0, 0)
    print(message)

while myRobot.step(timeStep) != -1:
    
    objects = camera.getRecognitionObjects()
    
    if sensors[4].getValue() > 400 or sensors[5].getValue() > 400 :
        #left sensors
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
        
    
    #for all found objects detected
    for item in objects:
        #if item is color of human
        if item.get_colors() == [0,0,0]:
            #get relative object position from robot
            position = item.get_position()
            
            #if objects within 0.5 meters
            if abs(position[0]) < 0.5 and abs(position[2]) < 0.5:
                #get start time for action
                startTime = myRobot.getTime()
                collecting = True 
    
    else:
        if action(myRobot, startTime, 3, collectingHuman, "collecting..."):
            collecting = False

```
