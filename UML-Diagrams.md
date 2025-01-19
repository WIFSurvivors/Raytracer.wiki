# UML Diagrams 
## General Overview

![component_diagram](https://github.com/user-attachments/assets/5ad87572-8d19-417c-97e3-55b5c4a6d7bd)

Our Application is separated more or less in 4 components. 
- C# GUI
- C++ TCP-Server & C# TCP-Client
- C++ ECS
- GLSL Raytracer


### ECS - Entity Component System 

#### Class Diagram
![bLLHRjim3FtNAOZkeqbR1nZs5tH53x0x69hD9W9ioPCKhqMRdNrK9DfIrGreVsezFZy-agRowBoq_ZGEOi0d3zw0LOUZXrvPxBmoMeXkaCu1weFI-2e0PgDwK5hvpPPF5v4VnamhDA9pye04d8LGsgDzaXs2Ut4UHvAvxInAZvlJIVLREbeSPnFeq0GelCM9lV8lRNmnOPqSqSeI6uBl](https://github.com/user-attachments/assets/8fe5e409-588c-4bc0-83b5-2011bfb6261f)

#### Sequence Diagram

![image](https://github.com/user-attachments/assets/d6674b82-5f36-43af-b81a-f1abc44f3b2c)

### TCP Server 

![image](https://github.com/user-attachments/assets/e42ff244-5a79-4adc-af1e-12c889edcc4e)


The TCP-Server is created using the Command-Pattern so that commands can be encapsulated. The main focus is to make the commands undoable. For that, commands are stored in a queue in the CommandManager. Therefore a stack holds the last commands, so that them can be undone. For that a hierarchy on commands is defined. 
TcpCommand <|- UndoableCommand (extending with undo method) <|-- CommandImplementation

To visualize what happens if a TcpCommand is sent from the TcpClient, see following sequence diagram: 
![sequence_tcp](https://github.com/user-attachments/assets/525b4920-17ed-434b-aa8a-f9e9fd1dc6c3)

### Render System

![TL9DRzim3BthLt0vPMbJODjjfwxT1lHGR6Y6xcWeCkq8aqL3f9DcnVxxA4S6yh41GQn7lYUHZxnbiKc6BfWtii4EeG_MHnEm4H22vDkDGEqJEl4KZN71CiDF7slQFTfeMqol1hRetaFLqS3udNZ2x19YNFdVQA19jiFrq3IOAjP8vMm8Q-j-pNVZNTUWlyrR0skY0BoX8TJtWHZd6k](https://github.com/user-attachments/assets/e84c6d3f-ae4b-4130-b989-6f7c272e9427)



### GUI Architecture

![GUI_Architecture](https://github.com/user-attachments/assets/e5954e94-80fd-4d73-ab88-57fa86555015)


