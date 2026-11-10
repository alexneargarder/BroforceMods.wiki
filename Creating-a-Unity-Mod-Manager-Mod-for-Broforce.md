This page walks through setting up a mod project by hand. If you'd rather skip the manual setup, `bt create -t mod` from [broforce-tools](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script) creates the project for you and sets up the build system so you don't have to copy your `.dll` to the mods folder on every build. [`bt init-repo`](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script#bt-init-repo) writes `LocalBroforcePath.props` with your `BroforcePath`, asking for the folder if it can't find one, and `bt create` in a repo that isn't set up yet writes it too when it finds one. For the reference DLLs, have a BroforceMods or Broforce-Templates clone next to your repo (or set `LibPath`), as [LibPath](https://github.com/alexneargarder/BroforceMods/wiki/The-Build-System#libpath) on The Build System page describes.

# Creating a Visual Studio Project
In Visual Studio 2022, click Create a new project.
![tutorial1](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/vs-create-new-project.png)

Choose the Class Library (.NET Framework) template
![tutorial2](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/vs-class-library-template.png)

Name your mod whatever you want. Choose .NET Framework 3.5. If you don't see it listed, make sure you [download and install it.](https://github.com/alexneargarder/BroforceMods/wiki/Setting-Up-a-Development-Environment#installing-visual-studio)
![tutorial3](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/vs-framework-version-mod.png)

# Adding Required References
Now you should have your project open in Visual Studio.

Next you'll need to add the required references needed to compile the mod. To do this, first you should create a folder. It can be anywhere but I would place it in the same directory your Visual Studio Project is in.

Download the DLLs in [this folder on my repo](https://github.com/alexneargarder/BroforceMods/tree/master/libs) and place them in that folder. You'll need these specific files:

* `0Harmony.dll`
* `Assembly-CSharp.dll`
* `UnityEngine.dll`
* `UnityEngine.CoreModule.dll`
* `UnityEngine.IMGUIModule.dll`
* `UnityEngine.TextRenderingModule.dll`
* `UnityEngine.UI.dll`
* `UnityModManager.dll`

The other DLLs in `libs/` (such as the extra `UnityEngine.*` modules, `Assembly-CSharp-firstpass.dll`, `Rewired_Core.dll`, `BitCode.dll`, `BitCode.AssetManagement.dll`, `mcs.dll`, `Newtonsoft.Json.dll`) are for mods that need them. Add `Newtonsoft.Json.dll` if your mod does JSON work or depends on BroMakerLib or RocketLib. Otherwise, ignore them unless you find you need one. The `.xml` files with the same names as the DLLs give Visual Studio its [descriptions of methods and fields](https://github.com/alexneargarder/BroforceMods/wiki/Setting-Up-a-Development-Environment#intellisense-descriptions), so download those into the same folder too.

Next you'll need to right-click on References, Click Add Reference..., click Browse..., navigate to the folder you created, select the DLLs listed above to add them, and then click Ok.

# Creating a Basic Mod
The code for a basic mod looks like this. You can copy and paste it into your project. The class doesn't need to match its file's name, so you can keep it named `Main` (the code and the `Info.json` below refer to it by that name). If you'd like to copy the code without all the comments, you can find the same code, with `Mod_Template` as its namespace, [here](https://github.com/alexneargarder/Broforce-Templates/blob/master/Mod%20Template/Mod%20Template/Main.cs)
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using HarmonyLib;
using UnityEngine;
using UnityModManagerNet;
using System.Reflection;

// The namespace is important when it comes to loading the mod
// If you change this make sure you update the EntryMethod field in the Info.json file,
// or else your mod will not load.
namespace EXAMPLE_MOD
{
    // If you change the name of your class you'll need to update the Info.json file
    static class Main
    {
        // ModEntry is mainly used to print to the log
        public static UnityModManager.ModEntry mod;
        
        // Enabled indicates whether the mod is enabled, this controls
        // whether harmony patches should be modifying behavior or not
        public static bool enabled;

        
        public static Settings settings;

        static bool Load(UnityModManager.ModEntry modEntry)
        {
            // These lines are telling Unity Mod Manager the functions it needs to call
            // to display the GUI, save the Mod Settings, and Enable/Disable the mod
            modEntry.OnGUI = OnGUI;
            modEntry.OnSaveGUI = OnSaveGUI;
            modEntry.OnToggle = OnToggle;

            // This line loads the settings from the Settings.xml file
            settings = Settings.Load<Settings>(modEntry);

            // These lines are for executing the harmony patches
            // Harmony patches are what actually change the behavior of the game
            var harmony = new Harmony(modEntry.Info.Id);
            var assembly = Assembly.GetExecutingAssembly();
            harmony.PatchAll(assembly);

            // We save a reference to modEntry for displaying messages to the log
            mod = modEntry;

            return true;
        }

        // This method handles displaying the mod settings
        static void OnGUI(UnityModManager.ModEntry modEntry)
        {
            if (GUILayout.Button("Button 1", GUILayout.Width(100)))
            {
                Main.Log("Button 1 Pressed");
                settings.count++;
            }

            GUILayout.Label("Button 1 Pressed: " + settings.count + " times");
        }

        static void OnSaveGUI(UnityModManager.ModEntry modEntry)
        {
            settings.Save(modEntry);
        }

        // This method is called whenever the mod is enabled / disabled
        static bool OnToggle(UnityModManager.ModEntry modEntry, bool value)
        {
            enabled = value;
            return true;
        }

        // This function makes printing stuff to the log easier
        // Normally you would do
        // Main.mod.Logger.Log("Hello World");
        // With this function you can do
        // Main.Log("Hello World");
        // If you want to use this function in classes in other namespaces, include this line:
        // using EXAMPLE_MOD;
        public static void Log(String str)
        {
            mod.Logger.Log(str);
        }

    }

    // If you have any mod settings that you want to have persist between game sessions you can store them here
    // All you need to do is add a new public variable to the Settings class below and it will automatically be saved and loaded
    // It has to be a type XmlSerializer can save, a Dictionary for example makes saving fail
    // To save a Dictionary, store it as an array instead. RocketLib's ToSerializableArray() and ToDictionary() convert it both ways
    // UMM saves the Settings.xml file when you click Save in its window or close the game normally
    public class Settings : UnityModManager.ModSettings
    {
        public int count = 0;

        public override void Save(UnityModManager.ModEntry modEntry)
        {
            Save(this, modEntry);
        }

    }


    // Here is an example of a Harmony Patch
    // Player is the class that contains the method you're patching
    // GetInput is the method you're patchhing
    [HarmonyPatch(typeof(Player), "GetInput")]
    // Player_GetInput_Patch is simply a name for the class that contains the patch
    // You can use any name here but I would recommend using a consistent naming scheme
    static class Player_GetInput_Patch
    {
        // Prefix patches run before the method, Postfix patches run after

        // Player __instance provides a reference to the current object 
        // that is running the method

        // You can access the original arguments of the method by including
        // arguments with the same name and type with the ref keyword added
        public static void Prefix(Player __instance, ref bool buttonGesture)
        {
            // I would recommend including this in all of your patches
            // If the mod is toggled off, enabled will be set to false,
            // so we can simply return to avoid modifying the game behavior at all
            if (!Main.enabled)
            {
                return;
            }
            if (buttonGesture)
            {
                // This message will display multiple times because the GetInput method is called many times per second
                Main.Log("Player taunted");
            }
        }
    }

    // For more details about how Harmony Patches work, see the documentation:
    // https://harmony.pardeike.net/v2/articles/patching-prefix.html

}
```

After you have copied that code, or written your own based off of it, you should click on Build > Build Solution to compile your project. 

# Loading Your Mod
Next you should attempt to load your mod in-game. Find your [Broforce mods folder](https://github.com/alexneargarder/BroforceMods/wiki/Finding-the-Mods-Folder).

Create a folder inside it for your mod. If you don't see a mods folder at all, make sure you've installed [Unity Mod Manager](https://thunderstore.io/c/broforce/p/UMM/UMM/) through r2modman and started the game with r2modman's Start modded button at least once after installing.

Copy the DLL for your compiled mod into the folder you just created. The DLL is in your project's `bin\Debug\` folder after building.

Then create a file called Info.json. The Info.json file tells UnityModManager how to load your mod and other details about it. It should look something like this:
```json
{
	"Id": "Example Mod",
	"DisplayName": "Example",
	"Author": "YourName",
	"Version": "1.0.0",
	"AssemblyName": "ExampleMod.dll",
	"EntryMethod": "EXAMPLE_MOD.Main.Load"
}
```
The Id can be anything, as long as no other mod uses the same Id. It doesn't need to match the name of the folder you created.

The AssemblyName should match the name of the dll for your mod.

The EntryMethod should be "the namespace of your mod.the main class of your mod.the function UMM calls to load your mod", like `EXAMPLE_MOD.Main.Load` here.

The other Info.json fields are listed on the [Unity Mod Manager Reference](https://github.com/alexneargarder/BroforceMods/wiki/Unity-Mod-Manager-Reference) page.

After you've copied the DLL and created the Info.json file, you can start Broforce with r2modman's Start modded button and see if your mod loads. By default the Unity Mod Manager window opens when the game starts (Ctrl+F10 opens and closes it), and your mod should be listed on its Mods tab.

# Automating the Build and Install Step

Copying the DLL every time you make a change is tedious. [The Build System](https://github.com/alexneargarder/BroforceMods/wiki/The-Build-System) page covers the `BroforceModBuild.targets` build system, which compiles your project and installs it into the mods folder every time you build, so you don't have to do it by hand.