# Master Game Controller - MGC
It is Game object with several components designed to control main flow of application (scenes loading, logging, etc.). Design is based on 'Singleton' design pattern: there is always only one instance of the the objcet (zero at the start of application). MGC have `DontDestroy` property, so it is persistent across all scenes. 

MGC replaces older `GameController` object - it takes all its responsibilities and add some new ones. And mainly - it should quite simplify things...


## Accessing MGC
MGC has static member `Instance` returning a pointer to itself. Therefore, you can get pointer to MGC from any script simply by calling: 

`MGC.Instance` 

No special Game Object or initialization is required at your scenes/scripts. 

During the first call of `Instance`, MGC creates an instance of itself (yes, this sound weird, but it is so), this instance is initialized and valid pointer is returned. All subsequent calls just returns valid pointer to MGC instance. 

Therefore, you can debug your scenes directly (without loading "Main" scene first) and still have direct access to MGC.

## Using MGC
### Global properties
MGC can store global properties. This can be use to "carry on" global variables across the scenes, e. g. `currentBrainPart` variable, that can be used for adjusting the color-schemes of mini-games...

Nevertheless, this feature of MGC should be used for "truly global" variables, not something that is related only to single mini-game with more scenes.

### Global components
MGC is derived from GameObject. Therefore, it can have the same set of components. Some components are already defined, more will probably follow...

#### Logger (script)
Used for logging in-game events. To use it, call:

`MGC.Instance.logger.AddEntry("text of log-entry");`

See [Logger](https://github.com/BrainProject/UnityTemp/wiki/Logger) page for more details.

#### SceneLoader (script)
Used for transition between Unity scenes, usually with "fade-through-white" effect.
To load new scene with fade, use:

`MGC.Instance.sceneLoader.LoadScene("MyScene");`

You can still use direct calls of `Application.LoadLevel("MySuperScene");` This will have no negative effect on LevelLoader or MGC.

#### Debug GUI (part of MGC script)
Just for debugging purposes. 

#### GUITexture component
Used for fading between scenes.
