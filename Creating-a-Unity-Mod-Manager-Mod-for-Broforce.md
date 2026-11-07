This page walks through setting up a mod project by hand. If you'd rather skip the manual setup, [[Using the broforce-tools Script]] creates a working project for you and sets up the build system so you don't have to copy your `.dll` to the mods folder on every build.

# Creating a Visual Studio Project
### If you don't want to bother with all of these steps, you can [download my ExampleMod](https://github.com/alexneargarder/BroforceMods/tree/master/ExampleMod) from my repo and use it as a starting off point.

In Visual Studio 2022, click Create a new project.
![tutorial1](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/vs-create-new-project.png)

Choose the Class Library (.NET Framework) template
![tutorial2](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/vs-class-library-template.png)

Name your mod whatever you want. Choose .NET Framework 3.5. If you don't see it listed, make sure you [download and install it.](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks)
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

The rest of the files in `libs/` (the extra `UnityEngine.*` modules, `Rewired_Core.dll`, `BitCode.dll`, `mcs.dll`, `Newtonsoft.Json.dll`) are for mods that need them. Add `Newtonsoft.Json.dll` if your mod does JSON work or depends on BroMakerLib or RocketLib. Otherwise, ignore them unless you find you need one.

Next you'll need to right-click on References, Click Add Reference..., click Browse..., navigate to the folder you created, select the DLLs listed above, click Add, and then click Ok.

# Creating a Basic Mod
The code for a basic mod looks like this. You can copy and paste it into your project, but make sure you change the class name to match the name of your class file, or rename the file to match the class name. If you'd like to copy the code without all the comments, you can find the same code [here](https://github.com/alexneargarder/BroforceMods/blob/master/ExampleMod/MainNoComments.cs)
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
    // All you need to do is add a new variable to the Settings class below and it will automatically be saved and loaded
    // The settings.xml file will automatically be updated as well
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
    // https://harmony.pardeike.net/articles/patching-prefix.html

}
```

After you have copied that code, or written your own based off of it, you should click on Build > Build Solution to compile your project. 

# Loading Your Mod
Next you should attempt to load your mod in-game. Find your [[Broforce mods folder|Finding-the-Mods-Folder]].

Create a folder inside it for your mod. If you don't see a mods folder at all, make sure you've installed [Unity Mod Manager](https://thunderstore.io/c/broforce/p/UMM/UMM/) to Broforce and run the game at least once after installing.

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
The Id should match the name of the folder you created

The AssemblyName should match the name of the dll for your mod.

The EntryMethod should be "the namespace of your mod.the main class of your mod.the function which loads UnityModManager"

After you've copied the DLL and created the Info.json file, you can open Broforce and see if your mod loads.

# Automating the Build and Install Step

Copying the DLL every time you make a change is tedious. [The Build System](https://github.com/alexneargarder/BroforceMods/wiki/The-Build-System) page covers the `BroforceModBuild.targets` build system, which compiles your project, copies the DLL into the mods folder, and removes the files an earlier build installed that your project no longer has, plus any `.cache` files in the mod's folder, every time you build, so you don't have to do it by hand.