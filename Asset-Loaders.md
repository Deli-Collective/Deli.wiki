Asset loaders are classes that tell Deli how to load specific types of content. When you register an asset loader under a given name the loader will send your class all the assets that should be loaded by it and let you do the rest.

This allows for a couple things:
* Implicit support for other mods to add custom content and let your loader load it.
* Modularized code; it is much cleaner

### Example of an asset loader
```CS
// This is the quick way of adding an asset loader. It requires you to have an parameterless constructor, but is very simple.
[QuickNamedBind("Level")]
public class LevelModuleLoader : IAssetLoader
{
    public void LoadAsset(IServiceKernel kernel, Mod mod, string path)
    {
        // kernel is the internal services collection of Deli. It's basically a big box of objects that anyone can use.
        // mod is the mod that the asset originates from. You can take action based on what it is, for example not loading any assets that aren't your own.
        // path is the path to the asset within the mod's resources. This is abstracted away from you, the real resource might be inside a zip file or just in a directory.
    }
}
```