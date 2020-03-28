# Programming a controller
## Basics
Controllers, at the time of this being written, can only be coded in python, however can be written in C, C++, Java and ROS.

An API has been written to allow for simpler programming of the robot, the wiki page can be found [here](https://github.com/Shadow149/Erebus/wiki/Abstraction-layer) but it is recommended that you read this quick guide before looking at the API, so you understand how webots controllers work.

In python, an example controller for the robots in the simulation looks like the following:
```python
from controller import *

robot = Robot()

#get time step to run the simulation of the robot, default is 32
timestep = int(robot.getBasicTimeStep())

#get front distance sensor 
distanceSensor = robot.getDistanceSensor('so4')
#sensors must be enabled before use
distanceSensor.enable(timestep)

#until simulation is stopped
#robot.step(a_value) MUST BE CALLED OTHERWISE THE SIMULATION WILL NOT RUN.
while (robot.step(timestep) != -1):
  # Read the sensors, like:
  val = distanceSensor.getValue()

```
In this example, the robot's sensor 'so4' is read for an infinitely long amount of time, until the simulation is stopped, and assigned to variable ``val``.  
For more details of the sensor names, go to the [Robot details](https://github.com/Shadow149/Erebus/wiki/Robot-details) page.  

## Movement

In this example, the robot will move forwards for 2 meters before stopping:
```python
from controller import *

robot = Robot()

timestep = int(robot.getBasicTimeStep())

#get motors
leftWheel = robot.getMotor('left wheel')
rightWheel = robot.getMotor('right wheel')

#set position to 2 meters so the wheels will move until the robot has moved 2 meters
leftWheel.setPosition(2.0)
rightWheel.setPosition(2.0)
```


Differently, this robot will move forwards forever:
```python
from controller import *

robot = Robot()

timestep = int(robot.getBasicTimeStep())

#get motors
leftWheel = robot.getMotor('left wheel')
rightWheel = robot.getMotor('right wheel')

#set position to infinity so the wheels will move forever
leftWheel.setPosition(float("inf"))
rightWheel.setPosition(float("inf"))
```
## Tutorials
For a tutorial running through how to create a very simple controller using the abstraction layer, visit [here](https://github.com/Shadow149/Erebus/wiki/Simple-controller-tutorial-using-abstraction-layer)
## Extra info
For more examples and full documentation, visit https://cyberbotics.com/doc/guide/cpp-java-python and https://cyberbotics.com/doc/guide/

For an advanced example programmed specifically for the Erebus simulation, run ```.\player_controllers\ExamplePlayerControllerWithoutAbstraction.py```
