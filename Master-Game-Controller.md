# Master Game Controller - MGC
It is Game object with several components designed to control main flow of application (scenes loading, logging, etc.). Design is based on 'Singleton' design pattern: there is always only one instance of the the objcet (zero at the start of application). MGC have `DontDestroy` property, so it is persistent across all scenes. 

MGC replaces older `GameController` object.

## Accessing MGC
MGC has static member `Instance` returning pointer to itself. Therefore, you can get pointer to MGC from any script simply by calling `MGC.Instance`. No special Game Object or initialization is required at your scenes/scripts. 

During the first call of `Instance`, MGC instance is created and initialized and valid pointer is returned. All subsequent calls just returns valid pointer to MGC instance. 


## Using MGC
### Global properties
MGC can store global properties. 