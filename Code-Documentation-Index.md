# Creating the API

API calls are controlled through the WKLibAPI class, creating a new API instance is done through `WKLibAPI.Create(PLUGIN_NAME, PLUGIN_GUID)`, It is recommended to use 1 instance per plugin.

```c#
using WKLib.API;

[BepInPlugin(PLUGIN_GUID, PLUGIN_NAME, PLUGIN_VERSION)]
[BepInDependency(WKLibPlugin.GUID, BepInDependency.DependencyFlags.HardDependency)]
public sealed class Plugin : BaseUnityPlugin
{    
    public const string PLUGIN_GUID = "com.someone.something";
    public const string PLUGIN_NAME = "Something";
    public const string PLUGIN_VERSION = "1.0.0";

    public static WKLibAPI WKLibAPI = WKLibAPI.Create(PLUGIN_NAME, PLUGIN_GUID);

    private void Awake()
    {
        WKLibAPI.AddToModList(new ModListTab());
        WKLibAPI.AddWindow(WindowsDeclarations.MainWin);
    }
}
```

Example Window
```c#
using Imui.Controls;
using Imui.Core;
using WKLib.API.UI;

public class MainWindow : WKLibWindow
{
    public bool TestBool = false;
    public float TestValue = 20f;
    public Keybind TestKeybind = new Keybind(KeyCode.P);
    
    public MainWindow()
    {
        isOpen = false;
    }
    
    public override void Draw(ImGui gui, bool isRootPanelOpen)
    {
        if (!isRootPanelOpen)
            return;
        
        if (!gui.BeginWindow("My window name", ref isOpen, new ImSize(400, 400), ImWindowFlag.None))
            return;

        gui.Separator("My separator");
        gui.Text("Hello");
        if (gui.Checkbox(ref TestBool, "Test bool"))
        {
            // On change do something
            Debug.Log("Changed bool!!");
        }

        if (TestBool)
        {
            gui.NumericEdit(ref TestValue, min: 0f, max: float.MaxValue, format: "0.0", flags: ImNumericEditFlag.Slider);
        }
        
        gui.SimpleKeybind("My keybind key", ref TestKeybind);
        
        gui.EndWindow();
    }
    
    // Gets called before Draw, useful for extra input
    public override void HandleInput(ImGui gui)
    {
        var pressedKey = InputUtility.GetKeyDown(KeyCode.LeftControl); // Also works on draw
        if (pressedKey)
            Debug.Log("Left control is pressed!");
    }
}
```

Declaring the example window
```c#
public static class WindowsDeclarations
{
    public static MainWindow MainWin = new MainWindow();
}
```

Adding the example window to the Mod list
```c#
public class ModListTab : WKLib.API.UI.ModTab
{
    public override string DisplayName => "My mod tab name";
    
    public override void DrawSubMenu(ImGui gui)
    {
        if (gui.Button("My main window"))
        {
            MainWin.isOpen = !MainWin.isOpen;
        } 
        
    }
}
```

[More examples](https://github.com/one-nora/ImuiBepInEx/tree/main/ImuiBepInEx/Examples)

