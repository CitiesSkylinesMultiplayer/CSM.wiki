To be able to synchronize the game, all actions a player performs need to be tracked.

Two major types of listeners are used for that: The Extensions provided by the Cities API and our own Injections into the game code.

### Extensions
Extensions are APIs provided by the ColossalOrder modding framework.
Our extension implementations are placed in the `src/Extensions` folder. An overview of available extensions can be found here: [Extensions](https://github.com/CitiesSkylinesMultiplayer/CSM/wiki/Development-Notes:-Extensions). Every extension provides certain functions that are called by the game when some properties change. E.g. `OnUnlockArea` for the `AreaExtension` that is called when an area is unlocked.

### Injections
For most of the features we need to synchronize, no extension exists. For this reason we patch the Cities code with the Harmony library. The library adds our code into the normal execution flow of the game. This is realized by adding prefix or postfix methods before or after a Cities method is called. Further explanations can be found here: [Injections](https://github.com/CitiesSkylinesMultiplayer/CSM/wiki/Development-Notes:-Injections)

### Techniques
We use different techniques for synchronization of the game's features. The following paragraphs will provide an overview:

#### The [IgnoreHelper](https://github.com/CitiesSkylinesMultiplayer/CSM/blob/master/src/Helpers/IgnoreHelper.cs)
The IgnoreHelper serves multiple purposes. 