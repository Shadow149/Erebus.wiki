# Installation
Erebus simulation uses webots as a basis for running the simulation.
## Software Requirements
* Python 2.7 or 3.7 (64 bit)
* Webots robot simulator
## Full installation
1. Install python 2.7, 3.7 (and 3.8 if installing on macOS or linux) 64 bit from the official [website](https://www.python.org/downloads/). Check out this great [installation guide](https://realpython.com/installing-python/) if you need some help! Please make your python installation is referenced in your PATH.
2. Install the latest Webots version (2020a) from their official [website](https://cyberbotics.com/#download). [Official Webots Installation guide](https://cyberbotics.com/doc/guide/installation-procedure)
3. Download and extract the latest Erebus [Release Build](https://github.com/Shadow149/Erebus/releases/tag/v0.1.1-alpha). 
3. Run the world.wbt file from `\game\worlds\world.wbt`, opening it in Webots.
## System Requirements
 * OS-Linux: LTS version 18.04, Linux 64 (x86-64)
 * OS-Windows: Win 10, 8.1, 7 64 bit
 * OS-Mac: macOS 10.12 'Sierra' or newer (not tested on Catalina)
 * CPU: Dual Core 2 GHz
 * RAM: 2 GB
 * Nvidia 512MB or AMD OpenGL 512MB

_Taken from Webots [System Requirements](https://cyberbotics.com/doc/guide/system-requirements)_

## Word of warning:
If you delete any entities/elements within Webots or run any of the new worlds in Webots 2019b, Webots is known to either crash or not run the simulation. Please either download Erebus if you have deleted anything by accident or reopen the world without saving changes and make sure you're running Webots 2020a.