## Developing for IPA
This is quite similar to normal IPA (and supports standard IPA plugins), however it is recommended that you inherit `IBeatSaberPlugin` instead of `IPlugin` or `IEnhancedBeatSaberPlugin` instead of `IEnhancedPlugin`. The Beat Saber variants sport a couple of changes.

1. The old level change events were replaced with 
```csharp
public void OnActiveSceneChanged(Scene prevScene, Scene nextScene);
public void OnSceneLoaded(Scene scene, LoadSceneMode sceneMode);
public void OnSceneUnloaded(Scene scene);
```
2. The inclusion of `public ModsaberModInfo ModInfo {get;}`. This allows your mod to tell IPA what to look for on [Modsaber.ML](https://www.modsaber.ml/) when trying to update it. Here is an example property definition: 
```csharp
public ModsaberModInfo ModInfo => new ModsaberModInfo
{
    InternalName = "exampleplugin",
    CurrentVersion = new Version(0,0,0)
};
```

Your plugin can also ask for a `Logger` or `IModPrefs` object by using them as types in the argument list for an `Init()` method. Ordering and name doesn't matter, and `Init()` can be omitted.

For example, if you wanted a `Logger` and `IModPrefs` you could define `Init()` as 
```csharp
public void Init(Logger logger, IModPrefs prefs)
```
but if you only wanted a `Logger`, you could put this:
```csharp
public void Init(object thisWillBeNull, Logger logger)
```
Any unrecognized types will just be passed as their default value (given by `default(Type)`).

### Additional Libraries
This distro of IPA comes with [`Ionic.Zip`](https://www.nuget.org/packages/Ionic.Zip/), [`Newtonsoft.Json`](https://www.newtonsoft.com/json), [`Harmony`](https://github.com/pardeike/Harmony), as well as the Mono project's `I18N.dll` and `I18N.West.dll` to provide codepage 437.