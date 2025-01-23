# User Guide

## Installation
Installation is currently only supported on Windows. For other operating systems, the program must be built from source.  

### Install with Installer (recommended)
1. Download the latest release from the [Releases Page](https://github.com/WIFSurvivors/Raytracer/releases).
2. Locate the file **Engine-Version-win64.exe** in the release package.
3. Run the installer as administrator and follow the on-screen instructions.
4. After installation, you can find the Raytracer shortcut at:  
   `$User/Desktop/Raytracer.lnk`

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

The Raytracer is based on the concept of an ECS (Entity-Component-System). 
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


## Menu
### File 
* Import Scene
   - Opens a file dialog to import a scene file
* Export Scene
   - Opens a file dialog to select the folder and filename for exporting 
   - Exports the current scene to a json file 
* Help
   - displays a helpmenu containing shortcuts
* Exit
   - shuts down the raytracer
### Add 
* Add Entity
   - displays a textfield to name the new Entity
   - adds then a new Entity inside the currenty selected TreeItem with the name
* Add Render
   - Adds a new RenderComponent with default parameters
* Add Light
   - Adds a new LightComponent with default parameters
* Add Camera
   - Adds a new CameraComponent with default parameters
### Settings
* Bounces
   - The number of bounces can be configured to reflect hardware capabilities
* FPS
   - The FPS at which the Raytracer Engine tries to render the image
* Print ECS Table 
   - Outputs te current state of the ECS to the Engine.exe Console Window


## Functions
### Showing Controls and Log Output

![grafik](https://github.com/user-attachments/assets/8a10dd3f-6046-4748-89b4-893682c37fb6)

There are three buttons available to show additional information
1. Log: shows the Log output and engine output 
2. Buttons: Provides Buttons for coarse control and positioning 
3. Sliders: Shows sliders for the different entityoptions available

---
### Show Button Control Panel
![grafik](https://github.com/user-attachments/assets/df50b0fb-b13d-497a-b8cc-2e3e4d5e9c4c)

1. Switches between the GUI Log and the Engine Log
2. Switches between the different rotation options

---
### Show Slider Control Panel
Multiple clicks on the slider button switch between the scaling slider and the transform sliders:

| Zoom Slider| Scaling Slider|
| -------- | -------    |
| ![grafik](https://github.com/user-attachments/assets/a2011f0d-24ce-49c0-ad97-cfd3357e9175) |![grafik](https://github.com/user-attachments/assets/00e9e181-2d20-42f3-8e09-85245e54e832) |


### Shortcuts
* ctrl+z = undo last undoable command
* del = remove selected entity/component
* click on \"obj_path\" or \"mat_path\" to select an new .obj/.mtl-file


## Known Limitations

The Raytracer is WIP, as such, some features are not implemented yet or not working correctly:

* When a new object file is loaded, the entity must be moved 1x to display the new loaded Entity
* Switching to a different main camera is not supported
* When the main camera Entity has multiple components, the main camera Entity can be deleted and the Engine crashes









