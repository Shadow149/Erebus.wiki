# API reference
_Please note that the abstraction layer is a WIP and is subject to change_  
The abstraction layer is an API which can be used to help beginners to programming a webots controller to code with simple functions.  
An example of code written with the API can be seen at ```.\player_controllers\ExamplePlayerControllerWithAbstraction.py```
## Contents
* [move_forward()](#move_forward)
* [set_wheels()](#set_wheels)
* [get_distance_sensors()](#get_distance_sensors)
* [get_wheels()](#get_wheels)
* [get_camera()](#get_camera)
* [action()](#action)
***

## <a name="move_forward"></a>move_forward()
### Example
```python
from controller import Robot
from abstractionLayer import *

myRobot = Robot()
robotMaxSpeed = 10

move_forward(myRobot, robotMaxSpeed)
```
### Description
Moves robot forwards at a constant velocity.  
**NOTE**: Wheel velocities must be less than or equal to the max (or greater than the negative max) velocity set by robot (10 by default).
### Syntax
```python
move_forward(robot, speed: float = 10.0)
```
### Parameters
| Parameter       | Description                                             |
|:--------------  |:--------------                                          |
|**robot**        |Robot class being used. Created with controller.Robot()  |
|**speed (float)**|Wheel speed specified. (Default = 10)                    |

### Returns
Null

## <a name="set_wheels"></a>set_wheels()
### Example
```python
from controller import Robot
from abstractionLayer import *

myRobot = Robot()
robotMaxSpeed = 10

set_wheels(myRobot, -0.5 * robotMaxSpeed, -1 * robotMaxSpeed)
```
### Description
Moves robot using input velocities which will move each wheel accordingly.  
**NOTE**: Wheel velocities must be less than or equal to the max (or greater than the negative max) velocity set by robot (10 by default)
### Syntax
```python
set_wheels(robot, leftWheelVelocity: float, rightWheelVelocity: float)
```
### Parameters
| Parameter                    | Description                                             |
|:--------------               |:--------------                                          |
|**robot**                     |Robot class being used. Created with controller.Robot()  |
|**leftWheelVelocity (float)** |Left wheel speed specified.                              |
|**rightWheelVelocity (float)**|Right wheel speed specified.                             |

### Returns
Null

## <a name="get_distance_sensors"></a>get_distance_sensors()
### Example
```python
from controller import Robot
from abstractionLayer import *

myRobot = Robot()
timeStep = int(myRobot.getBasicTimeStep())

sensors = get_distance_sensors(myRobot, timeStep)
```
### Description
Gets all the distance sensors to use in the rest of your code.  
**NOTE**: This only gets the front 8 sensors
### Syntax
```python
get_distance_sensors(robot, timeStep : int = 32)
```
### Parameters
| Parameter                    | Description                                             |
|:--------------               |:--------------                                          |
|**robot**                     |Robot class being used. Created with controller.Robot()  |
|**timeStep (int)**            |time step being used for the robot simulation steps (Default = 32)  |

### Returns
List of sensor objects.

## <a name="get_wheels"></a>get_wheels()
### Example
```python
from controller import Robot
from abstractionLayer import *

myRobot = Robot()

wheels = get_wheels(myRobot)
```
### Description
Gets wheel motors from input robot node.
### Syntax
```python
get_wheels(robot)
```
### Parameters
| Parameter                    | Description                                             |
|:--------------               |:--------------                                          |
|**robot**                     |Robot class being used. Created with controller.Robot()  |

### Returns
List of wheel objects.

## <a name="get_camera"></a>get_camera()
### Example
```python
from controller import Robot
from abstractionLayer import *

myRobot = Robot()
timeStep = int(myRobot.getBasicTimeStep())

camera = get_camera(myRobot, timeStep)
```
### Description
Get camera object/node, enable it and return to allow for use.
### Syntax
```python
get_camera(robot, timeStep : int = 32)
```
### Parameters
| Parameter                    | Description                                             |
|:--------------               |:--------------                                          |
|**robot**                     |Robot class being used. Created with controller.Robot()  |
|**timeStep (int)**            |time step being used for the robot simulation steps (Default = 32)  |

### Returns
Camera object (refer to webots documentation for use).

## <a name="action"></a>action()
### Example
```python
from controller import Robot
from abstractionLayer import *

def foo(message: str):
    print(message)

myRobot = Robot()
timeStep = int(myRobot.getBasicTimeStep())

startTime = myRobot.getTime()

while myRobot.step(timeStep) != -1:
    if action(myRobot, startTime, 3, foo, "not finished...."):
        print("finished")

wheels = get_camera(myRobot, timeStep)
```
### Description
Will call an inputted function for the specified duration, assuming the start time was equated when the function was first called.
### Syntax
```python
action(robot, startTime: float, duration: float = 3.0, function = None, *args, **kwargs)
```
### Parameters
| Parameter                    | Description                                             |
|:--------------               |:--------------                                          |
|**robot**                     |Robot class being used. Created with controller.Robot()  |
|**startTime (float)**         |The time the function was FIRST CALLED, **NOTE**: Use Robot.getTime() as using Time.time() will not give an accurate simulation time|
|**duration (float)**         |Specify the duration to perform the action.|
|**function (float)**         |Function that will be called during the specified duration.|
|**&ast;args &ast;&ast;kwargs**         |Arguments to pass into function that will be called |

### Returns
Whether the specified time has passed (bool)