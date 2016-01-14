
## Configuration of mini-game

1. Open the scene: "MinigamesConfiguration".
1. Select "Confiurator" object in scene hierarchy
1. Fill all fields in the inspector. Check comments inside `MinigamesProperties.cs` for detailed description.
1. Hit the "Add mini-game" button. New object should appear under `Mini-games-configurations` game-object.
1. Save the scene.
1. Add necessary calls into codes of your mini-game...

* If You are editing configuration of existing mini-game, remember to hit 'Save all changes' button in 'Configurator' game object inspector script.

## Changes in codes of your mini-game
* you can acess Master Game Controller (see [MGC page](https://github.com/BrainProject/UnityTemp/wiki/Master-Game-Controller)) anywhere it is necessary. MGC is the singleton, therefore there is no need for instancing it or what-ever... just call it...
* To get selected difficulty (if applicable), call: `MGC.Instance.selectedMiniGameDiff`. Difficulty is in range: {0, MaxDiff} (MaxDiff is part of mini-game configuration...)
* When the mini-game starts, you should call: `MGC.Instance.minigameStates.SetPlayed([name], [diff]);`
* When the mini-game successfully ends (when player wins), you should call: `MGC.Instance.FinishMinigame();`
* At any time: if you want to load another scene, please, use following: `MGC.Instance.sceneLoader.LoadScene([name-of-scene]);` [fading can be configure somehow... add description]
* At any time: you can log interesting game events into log file, using: `MGC.Instance.logger.addEntry("something interesting just happened");`. See [Logger page](https://github.com/BrainProject/UnityTemp/wiki/Logger) for more information about logging.