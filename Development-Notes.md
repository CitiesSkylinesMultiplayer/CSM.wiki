*Copied from my OneDrive*


# Cities: Skylines Multiplayer Game Notes
## Introduction
This document contains notes I have taken when deconstructing the game.

I’ll be using the tool "`JetBrains dotPeek`" to decompile and view the source code.

Game code can be found in the "`Assembly-CSharp.dll`" file.

# Level Loading
When clicking in Load Game on the main menu, the game calls: 

```
UIView.library.ShowModal("LoadPanel")
```

 This loads the `LoadPanel.cs` class. Under the quick load method (and others) we have the following code:

```
if (SavePanel.isSaving || !Singleton<LoadingManager>.exists || Singleton<LoadingManager>.instance.m_currentlyLoading)
      return;
    Package.Asset latestSaveGame = SaveHelper.GetLatestSaveGame();
    SaveGameMetaData saveGameMetaData = !(latestSaveGame != (Package.Asset) null) ? (SaveGameMetaData) null : latestSaveGame.Instantiate<SaveGameMetaData>();
    if (saveGameMetaData == null)
      return;
    SimulationMetaData ngs = new SimulationMetaData()
    {
      m_CityName = saveGameMetaData.cityName,
      m_updateMode = SimulationManager.UpdateMode.LoadGame
    };
    if (latestSaveGame.package != (Package) null && latestSaveGame.package.GetPublishedFileID() != PublishedFileId.invalid)
      ngs.m_disableAchievements = SimulationMetaData.MetaBool.True;
    Singleton<LoadingManager>.instance.LoadLevel(saveGameMetaData.assetRef, "Game", "InGame", ngs, false);
```

which can be split into a few key parts

1. Looks like this contains a lot of metadata, which can be serialized and deserialized.

```
SimulationMetaData ngs = new SimulationMetaData()
{
      m_CityName = saveGameMetaData.cityName,
      m_updateMode = SimulationManager.UpdateMode.LoadGame
};
```

2. This is the method of the most intrest.

```
Singleton<LoadingManager>.instance.LoadLevel(saveGameMetaData.assetRef, "Game", "InGame", ngs, false);
```

Appears to take in 5 parameters, is called under `QuickLoad()` and `LoadRoutine()`.

```
Coroutine LoadLevel(Package.Asset asset, string playerScene, string uiScene, SimulationMetaData ngs, bool forceEnvironmentReload = false)
```
These values should be the default.

```
forceEnvironmentReload = false
uiScene = "InGame"
playerScene = "Game"
```

At this point we need to figure out how the game loads the level (so it can be sent across), it seems like both the `Package.Asset??` and `SimulationMetaData` will be sent (which will do stuff like set the city name, time etc.)

LoadPanel seems to load the levels in with 

```
this.GetListingData(this.m_SaveList.selectedIndex);
```

Quick load uses a method called 

```
SaveHelper.GetLatestSaveGame()
```

to get the latest saved game, then loads it using

```
SaveGameMetaData saveGameMetaData = !(latestSaveGame != (Package.Asset) null) ? (SaveGameMetaData) null : latestSaveGame.Instantiate<SaveGameMetaData>();
```

This save helper has a few other methods which look useful.

```
GetMapsOnDisk()
GetSavesOnDisk()
FileInfo[] GetFileInfo(string location)
```

These also look useful

```
private static readonly string m_SaveExtension = ".ccs";
 private static readonly string m_MapExtension = ".cct";
```

But the maps appear to be saved as `.crp` files?
It's a bit weird, I see the .crp files and it loads them from there?

```
 public static List<Package.Asset> GetSavesOnDisk()
  {
    List<Package.Asset> assetList = new List<Package.Asset>();
    FileInfo[] fileInfo1 = SaveHelper.GetFileInfo(DataLocation.saveLocation);
    if (fileInfo1 != null)
    {
      foreach (FileInfo fileInfo2 in fileInfo1)
      {
        if (string.Compare(Path.GetExtension(fileInfo2.Name), SaveHelper.m_SaveExtension, StringComparison.OrdinalIgnoreCase) == 0)
        {
          Package.Asset asset = new Package.Asset(Path.GetFileNameWithoutExtension(fileInfo2.Name), fileInfo2.FullName);
          assetList.Add(asset);
        }
      }
    }
    return assetList;
  }
```

Need to figure out how to get the file for the current level that's open.

```
PauseMenu.SaveGame() -> 
SavePanel.
```
Actually `GetLatestSavedGame()` may actually work, gotta figure out a way to force the game to save first.