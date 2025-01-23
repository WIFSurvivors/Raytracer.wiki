# The current iteration of the JSON ECS File 

The JSON File is used for intercompatibility of Scenes. 
Data is referenced with UUIDs.
Stored are entities such as primitive Objects, light sources etc.

Download
* [JSON-v2 annotated.json](https://github.com/user-attachments/files/17803427/JSON-v2.annotated.json)
* [JSON-v2.json](https://github.com/user-attachments/files/17803428/JSON-v2.json)

## v3 Current (updated 23.01.25)
The current json representation used can be found as an UML diagram in [UML_JSON](https://github.com/WIFSurvivors/Raytracer/wiki/UML-Diagrams#scene-data-in-a-json).
## v2 - (updated 15.11.24)
JSON contains 5 subsections: 3x Entities, 1x Resources and 1x Metadata (maybe Metadata comes in handy at a later time
Entities and Resources are now an array so that you can iterate.

    Changed: 
    Subsections: 3x Entities, 1x Resources and 1x Metadata
    Now entities are split in arrays
    Added Names
    Added Relative Paths
    Added Metadata
    Added dummy camera settings


```
{

  "renderentity": [
    {

      "name": "cube",
      "uuid": 1,
      "Translation": {
        "position": {
          "x": -5,
          "y": 0,
          "z": 20
        },
        "rotation": {
          "x": 0,
          "y": 90,
          "z": 25
        },
        "scale": {
          "x": 2.5,
          "y": 1,
          "z": 1
        }
      },
      "components": {
        "RenderComponent": {
          "objUUID": 101,
          "matUUID": 201
        }
      }
    },
    {
      "name": "sphere",
      "uuid": 2,
      "Translation": {
        "position": {
          "x": 5
        }
      },
      "components": {
        "RenderComponent": {
          "objUUID": 102,
          "matUUID": 201
        }
      }
    }
  ],
  "lightentity": [
    {
      "name": "sun",
      "uuid": 3,
      "Translation": {
        "position": {
          "y": 50
        }
      },
      "components": {
        "LightComponent": {
          "intensity": 0.15,
          "color": {
            "r": 255,
            "g": 255,
            "b": 0
          }
        }
      }
    }
  ],
  "cameraentity": [
    {
      "name": "main_camera",
      "uuid": 6,
      "Translation": {
        "position": {
          "x": 0,
          "y": 10,
          "z": 50
        },
        "rotation": {
          "x": 0,
          "y": 0,
          "z": 0
        }
      },
      "components": {
        "CameraComponent": {
          "fov": 60,
          "aspectRatio": 1.77,
          "nearClip": 0.1,
          "farClip": 1000
        }
      }
    }
  ],
  "resources": [
    {
      "uuid": 101,
      "type": "obj",
      "path": "~/assets/cube.obj"
    },
    {
      "uuid": 102,
      "type": "obj",
      "path": "~/assets/sphere.obj"
    },
    {
      "uuid": 201,
      "type": "mat",
      "path": "~/assets/wood.obj"
    }
  ],
  "metadata": {
    "backgroundColor": [0.1, 0.1, 0.1],
    "globalIllumination": true,
    "renderMode": "pathtracing",
    "maxDepth": 5,
    "samplesPerPixel": 100
  }
}

```
## v1 - OUTDATED

```
{
  "entities": {	  
    "cube": {
      "uuid": 1,
      "Translation": {
        "position": {
          "x": -5,
          "y": 0,
          "z": 20
        },
        "rotation": {
          "x": 0,
          "y": 90,
          "z": 25
        },
        "scale": {
          "x": 2.5,
          "y": 1,
          "z": 1
        }
      },
      "components": {
        "RenderComponent": {
          "objUUID": 4,
          "matUUID": 5
        }
      }
    },
    "sphere": {
      "uuid": 2,
      "Translation": {
        "position": {
          "x": 5
        }
      },
      "components": {
        "RenderComponent": {
          "objUUID": 4,
          "matUUID": 5
        }
      }
    },
    "sun": {
      "uuid": 3,
      "Translation": {
        "position": {
          "y": 50
        }
      },
      "components": {
        "LightComponent": {
          "intensity": 0.15,
          "color": {
            "r": 255,
            "g": 255,
            "b": 0
          }
        }
      }
    }
  },
  "resources": {
    "objects": {
      "4": {
        "type": "obj",
        "path": "some/relative/path/to/obj/file/cube"
      },
    "materials": {
      "5": {
        "type": "mat",
        "path": "some/relative/path/to/mat/file/wood"
        }
      }
    }
  }
}
```