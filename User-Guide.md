# User Guide

## Installation
Installation is currently only supported on Windows.
Every other OS must be built from source.
### Install with Installer
* In the Engine folder of the github repository is a file called **Engine-Version-win64.exe**
* Start it as administrator and follow the instructions on screen.
* The Raytracer can be found unter `{InstallDirectory}/Raytracer.lnk`
### Install and build from source

| Software | Version     |
| -------- | -------    |
| GnuWin32 | 3.81        |
| MSYS2 (for installing GnuWin32) | 20241208 or higher  |
| CMake | 3.31.1 |
| VS Code | 2022 Community        |

After Installation:
* add cmake and GnuWin to the Path variables if not present
* Open Terminal
* Clone Github repository with `git clone https://github.com/WIFSurvivors/Raytracer.git`
* Go to `./Engine` 
* Create Unix Makefiles: `cmake -B build -G "Unix Makefiles"`
* Build with `cmake --build build -j5` where 5 is the number of multithreading cores
* Start the program with the .sln file located in `./GUI/RaytracerGUI`

## Start and Layout
### First Start
At first start the Raytracer is empty.
When the Connect button is clicked the Engine is started and a connection is established.
### Layout 

The Raytracer is based on the concept of an ECS (Entity-Component-System) 
This allows logical independence of files and represented Raytracer Entities. 
Each entity has options that are always the same (Translation, Rotation, Scale).
It also can have components. Each component has individual options as well.


A Light e.g. is represented in an Entity that can be called anything. 
The Position is determined by the EntityOptions.
The LightComponent is included in the Light entity and displayed below. 
The Intensity and color of the light is set in the ComponentOptions

![grafik](https://github.com/user-attachments/assets/77fb5194-190e-4c82-99f4-9e2da3d80e5d)

1. **Menu**  
   Provides access to different actions and options (→ see Options).

2. **Entity and Component display with options**
   - **Top-left:** Entities
   - **Top-right:** Entity Options
   - **Bottom-left:** Components
   - **Bottom-right:** Component Options

3. **Realtime Raytracer**

4. **Interaction and Manipulation**


## Options

## Functions