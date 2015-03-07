
## Configuration of mini-game

1. Open the scene: "MinigamesConfiguration".
1. Find prefab "New Mini-game" add new instance to the scene - as a child of "Mini-games" group.
1. Name new instance.
1. Configure mini-game - add names of scenes, difficulty, etc. For detailed description of parameters, check comments inside "MinigamesProperties.cs".
1. Delete 'Newron.sav' file. Shloud be in `users\[your account name]\AppData\LocalLow\MUNI\Newron\`

## Changes in codes of your mini-game
* you can acess Master Game Controller (see [MGC page](https://github.com/BrainProject/UnityTemp/wiki/Master-Game-Controller)) anywhere it is necessary. MGC is the singleton, therefore there is no need for instancing it or what-ever... just call it...
* When the mini-game starts, you should call: `MGC.Instance.minigameStates.SetPlayed([name], [diff]);`
* When the mini-game end, you should call: `MGC.Instance.FinishMinigame();`
* At any time, you can log interesting game events into log file, using: `MGC.Instance.logger.addEntry("something interesting just happened");`. See [Logger page](https://github.com/BrainProject/UnityTemp/wiki/Logger) for more information about logging.