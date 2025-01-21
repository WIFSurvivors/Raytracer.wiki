# UML Diagrams 
## General Overview

![component_diagram](https://github.com/user-attachments/assets/5ad87572-8d19-417c-97e3-55b5c4a6d7bd)

Our Application is separated more or less in 4 components. 
- C# GUI
- C++ TCP-Server & C# TCP-Client
- C++ ECS
- GLSL Raytracer


### ECS - Entity Component System 

Starting point of the application is the Engine class. There you can start by loading a scene, either a pre-generated test scene or a .json file. Afterwards, you can start the main-loop. You can change the scene at run time using the `change_scene()`-method.

Everything regarding logic is processed via the Scene. Scene saves various systems and managers. For example, you can add a entity, which is then forwarded into the EntityStorage. What to add logic? Try adding a RenderComponent via the RenderSystem (which can be accessed via Scene).

It's important to note here, that every created entity, component and asset is stored in the UUIDManager. This UUIDManager is mapping the created UUID to a Storage container (LightSystem, CameraSystem, RenderSystem, AssetManager, EntityStorage). Using this mapping, the TCP server can access existing data.

#### Class Diagram
![VLPBRziu4BxhLypc4kTXRrkWby0rwcRT8eksMKJAOKy2BOrjeXAf9QcqHjh_tk534cKxwuir3yxZcsyelTU6ATFMLV97ezYsPb2nlMmDw1eD4omvrz-uQ9XYDLHSeDat25APdOmjMoNRvaxiK74wL22yYQr2bgYnWTTlNoNd5MuC60cARtS6IgwmC5oA93b_Pty07vRf2juT_PAag](https://github.com/user-attachments/assets/67a4c16a-0f31-4834-a727-c159844c5db4)

#### Sequence Diagram
![hLJ1Ze8m5Bpp5Uy81lm0eyR4zR39xibuSZUcqhVI2A-cBPluzriiO2shCTcz8DAPwRoPma8RfanTbP4-2ZennIhGvboYlIgHNrPcCrZdI0XBXSm8IJ2RHTjixfvEO3hDcmMSp-CL7GJXA0LY5IOHoutujYiE6JcLp38tczUNTqRiW0f68r_20wt827DU6waiBe35daBYSTx4eJ3hi](https://github.com/user-attachments/assets/66fd9d1f-7ca0-4a7b-87cb-c6570d75737a)

#### Scene data in a JSON
![pLPTRy8W57tlhp0yQsrhSNPF9kvboPwM-RGi2wMeTGeDq6MRyRyFg9hr0pJPJCPJwJdb7hZdNZeL4d6v5enwEw-d1Y1Kvl8JtFQUpLoFtUd9C2ZQ4eK3NAO4zEjOMUQPniRnE0Xnl1Zulj_aF754nGR9d555hIzk20KJkHKrZ0y53Q0VzBjXBJ-mebyALT-sm7sR3pYJTg4dAVPOM-1](https://github.com/user-attachments/assets/f22663c3-6fa2-432a-a8ef-142deee101a1)

### TCP 
#### TCP Server C++ 

![image](https://github.com/user-attachments/assets/e42ff244-5a79-4adc-af1e-12c889edcc4e)


The TCP-Server is created using the Command-Pattern so that commands can be encapsulated. The main focus is to make the commands undoable. For that, commands are stored in a queue in the CommandManager. Therefore a stack holds the last commands, so that them can be undone. For that a hierarchy on commands is defined. 
TcpCommand <|- UndoableCommand (extending with undo method) <|-- CommandImplementation

To visualize what happens if a TcpCommand is sent from the TcpClient, see following sequence diagram: 
![sequence_tcp](https://github.com/user-attachments/assets/525b4920-17ed-434b-aa8a-f9e9fd1dc6c3)

##### Note: If the command that is executed is an Undoable command, the command is pushed into a stack holding the undoable commands. Later when an undo command is executed, the top Command of the undo_stack is accessed and the undo function is executed.
Furthermore, if something is removed, or the scene is changed, for consistency purposes, the undo_stack is cleared. 
#### TCP Client C#
On the GUI side there is a tcp client needed. The GUI cannot directly access the tcpClient, the tcpClient is wrapped via a Class named EcsApi. 
The EcsApi holds all commands implemented to access the ecsApi and aggregates the commands to the tcpServer.
### Render System

![TL9DRzim3BthLt0vPMbJODjjfwxT1lHGR6Y6xcWeCkq8aqL3f9DcnVxxA4S6yh41GQn7lYUHZxnbiKc6BfWtii4EeG_MHnEm4H22vDkDGEqJEl4KZN71CiDF7slQFTfeMqol1hRetaFLqS3udNZ2x19YNFdVQA19jiFrq3IOAjP8vMm8Q-j-pNVZNTUWlyrR0skY0BoX8TJtWHZd6k](https://github.com/user-attachments/assets/e84c6d3f-ae4b-4130-b989-6f7c272e9427)



### GUI Architecture

![GUI_Architecture](https://github.com/user-attachments/assets/35984e07-8279-4dd2-84df-dd4f57e17ed6)

`MainWindow` is the main class which manages various attributes and components necessary for the graphical user interface and its interactions with an Entity Component System (ECS).
It also contains a `GLFWLoader`, responsible for handling resources related to the GLFW library, such as the GLFWWindow, which shows the Raytracer in Realtime. Additionally, there are `TreeBuilder` instances used for constructing and managing entities and components as well as their options.

The `TreeBuilder` class is designed to construct and manage trees, with each node uniquely identified by a UUID. It incorporates with different node & data class to represent individual tree elements, including parent and child relationships. It integrates a JSON parser to deserialize the information received from the `EcsApi`.

The control is mainly realized via the `Slider` for the position, rotation and scaling in all three dimensions. Only the corresponding slider executes the `EcsApi` call in `SliderEcsApiUpdate()` . The textboxes (tree) and buttons are mapped directly to the slider, which simulate a `SliderPreviewMouseUp()`. This approach avoids inconsistencies. 




