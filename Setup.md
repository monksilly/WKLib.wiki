## Setup

1. Add references to `WKLib.dll` (found [here](https://thunderstore.io/c/white-knuckle/p/MonkSilly/WKLib/)) and `ImuiBepInEx.dll` (found [here](https://thunderstore.io/c/white-knuckle/p/prideunique/ImuiBepInEx/)).
2. Make sure your plugin imports the WKLib namespace (`using WKLib.API;`)
3. Add WKLib as a hard dependency, like so

```c#
using BepInEx;
using WKLib.API;

[BepInDependency(WKLibPlugin.GUID, BepInDependency.DependencyFlags.HardDependency)]
public sealed class Plugin : BaseUnityPlugin
{    
	// your plugin
}
```

## DLL reference guide

- For Visual Studio: use **Add Reference** in the Reference Manager, then **Browse** if the DLL is on disk. [Reference Link](https://learn.microsoft.com/en-us/visualstudio/ide/how-to-add-or-remove-references-by-using-the-reference-manager?view=visualstudio)
- For Rider: right-click the project, choose **Add Reference**, then use **Add From...** to select the assembly file. [Reference Link](https://www.jetbrains.com/help/rider/Extending_Your_Solution.html#project_assembly_references)