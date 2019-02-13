## Developing for IPA
This is quite similar to normal IPA (and supports standard IPA plugins, though not for long), however it is recommended that you inherit `IBeatSaberPlugin` instead of `IPlugin` and `IEnhancedBeatSaberPlugin` instead of `IEnhancedPlugin`. This variant sports a couple of changes.

1. Instead of referencing `IllusionPlugin`, you now reference `IPA.Loader`. Everything formerly in both `IllusionPlugin` and `IllusionInjector` is now in this one file. The root namespace is now `IPA`. The loader WILL fix references, but that is probably temporary until this is fully adopted as the standard for Beat Saber.
2. The old level change events were replaced with 
```csharp
public void OnActiveSceneChanged(Scene prevScene, Scene nextScene);
public void OnSceneLoaded(Scene scene, LoadSceneMode sceneMode);
public void OnSceneUnloaded(Scene scene);
```
3. The inclusion of `public ModsaberModInfo ModInfo { get; }`. This allows your mod to tell IPA what to look for on [Modsaber](https://www.modsaber.org/) when trying to update it. Here is an example property definition: 
```csharp
public ModsaberModInfo ModInfo => new ModsaberModInfo
{
    InternalName = "exampleplugin",
    CurrentVersion = "0.0.0"
};
```

As of 3.12, `ModsaberModInfo` is deprecated. In order for a plugin written for BSIPA to be loaded, it must have an embedded `manifest.json` in the same namespace as the main mod class. The manifest must follow the schema defined [here](https://github.com/nike4613/ModSaber-MetadataFileSchema). There is an example definition in this repo at `IPA.Loader/Loader/manifest.json`. The manifest allows you to control the load order of your plugin, as well as utilize some load time `Feature`s. 

Your plugin can also ask for a `Logger`, `IModPrefs`, or `IConfigProvider` object by using them as types in the argument list for an `Init()` method. Ordering and name doesn't matter, and `Init()` can be omitted.

For example, if you wanted a `Logger` and `IConfigProvider` you could define `Init()` as 
```csharp
public void Init(Logger logger, IConfigProvider prefs)
```
but if you only wanted a `Logger`, you could put this:
```csharp
public void Init(object thisWillBeNull, Logger logger)
```
Any unrecognized types will just be passed as their default value (given by `default(Type)`).

As of 3.12, you can annotate an `IConfigProvider` with a `PreferAttribute` to specify the type of config to prefer. You can use it like 
```cs
public void Init([Prefer("toml","json")]IConfigProvider config)
```
to prefer the config to be `toml`, but let it fall back to `json`. JSON is the default, so if none of the preferred types are registered, it will automatically fall back to JSON.

### Additional Libraries
This distro of IPA comes with [`Ionic.Zip`](https://www.nuget.org/packages/Ionic.Zip/), [`Newtonsoft.Json`](https://www.newtonsoft.com/json), [`Harmony`](https://github.com/pardeike/Harmony), [`SemVer`](https://github.com/adamreeve/semver.net), [`Mono.Cecil`](https://github.com/jbevain/cecil), as well as the Mono project's `I18N.dll` and `I18N.West.dll` to provide codepage 437, and `Microsoft.CSharp.dll`. 

All third party libraries exist in the `Libs` folder, with a naming scheme of `assemblyName.version.dll`. This should be used by any plugins that want their own third-party libraries. Libraries may be put in subdirectories, however this is only recommended for additional modules that are part of your plugin, and not 3rd party libraries. Names must be unique among all subdirectories and the root. By including the version in the filename, it allows multiple plugins to use different versions of the libraries without conflicts. 

Any native library should be placed in `Libs\Native` for it to be loaded correctly.

**THE VERSION MUST BE CORRECT OR THE LIBRARY WILL NOT LOAD!** 

Take a look at [this file](https://github.com/nike4613/BeatSaber-IPA-Reloaded/blob/master/MSBuildTasks/AssemblyRenameTask.cs) to see what kind of process works for this.

## Debugging

### Before 3.12

In `UserData/modprefs.ini`, after one run of BSIPA there will be an `[IPA]` section that looks something like this:
```ini
[IPA]
PrintDebug=0
DebugShowCallSource=0
```
When `PrintDebug` is `1`, all debug messages are printed to the console as well as logged. When `DebugShowCallSource` is `1`, any call to `Logger.Debug` (and NOT `Logger.Log(LogLevel.Debug, ...)`) will print and log the method that it was called from in addition to the message.

### After 3.12

BSIPA's config has moved to `UserData/Beat Saber IPA.json`. It should look something like this:
```json
{
  "Regenerate": false,
  "Debug": {
    "ShowCallSource": false,
    "ShowDebug": false
  }
}
```
When `ShowDebug` is enabled, all Debug messages will be printed to the console. When `ShowCallSource` is enabled, any call to `Logger.Debug` (and NOT `Logger.Log(LogLevel.Debug, ...)`) will print and log the method that it was called from in addition to the message.

In addition, if you provide the command line option `--mono-debug` you can enable the soft debugger, which you can attach to with MonoDevelop. With the addition of `--server` it acts as a ebigging server, instead of a client. `--debug` forces Mono to load debugging information, but not activate the debugger. For your code to be debuggable, it needs to have a PDB of the *same name*, just with `.dll` replaced with `.pdb`, and it needs to be in the portable PDB format.