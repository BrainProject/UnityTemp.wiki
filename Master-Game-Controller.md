# Master Game Controller - MGC
It is Game object with several components designed to control main flow of application (scenes loading, logging, etc.). Design is based on 'Singleton' design pattern: there is always only one instance of the the objcet (zero at the start of application). MGC have `DontDestroy` property, so it is persistent across all scenes. 

MGC replaces older `GameController` object - it takes all his responsibilities and add some new one. And mainly - it should quite simplify things...

## Accessing MGC
MGC has static member `Instance` returning pointer to itself. Therefore, you can get pointer to MGC from any script simply by calling `MGC.Instance`. No special Game Object or initialization is required at your scenes/scripts. 

During the first call of `Instance`, MGC instance is created and initialized and valid pointer is returned. All subsequent calls just returns valid pointer to MGC instance. 


## Using MGC
### Global properties
MGC can store global properties. This can be use to "handle" variables across the scenes. 
Nevertheless, this feature should be used for "truly" global variables, not something related to only one mini-games.

### Global components
MGC is derived from GameObject. Therefore, it can have the same set of components. Some components are already defined, more will probably follow...

#### Logger (script)
Used for logging in-game events. To use it, call:
`MGC.Instance.logger.AddEntry("text of log-entry");`
See [Logger](https://github.com/BrainProject/UnityTemp/wiki/Logger) page for more details.

#### LevelLoader (script)
Used for transition between Unity scenes, usually with "fade-through-white" effect.
To load level with fade, use:
`MGC.Instance.sceneLoader.LoadLevel("MyScene");`

You can also use direct call of `Application.LoadLevel("MySuperScene");` - it will have no negative effect on LevelLoader or MGC

### Debug GUI (part of MGC script)
