Asset loaders are classes that tell Deli how to load specific types of content. When you register an asset loader under a given name, Deli will call your loader for each asset using that loader name.

This allows for a couple things:
* Implicit support for other mods to add custom content and let your loader load it.
* Modularized code; it is much cleaner

### Example of an asset loader
```CS
// This is the quick way of adding an asset loader.
// It requires you to have an parameterless constructor, but is very simple.
[QuickNamedBind("level")]
public class LevelModuleLoader : IAssetLoader
{
    public void LoadAsset(IServiceKernel kernel, Mod mod, string path)
    {
        // 'kernel' is the internal services collection of Deli.
        // It's basically a big box of objects that anyone can use.

        // 'mod' is the Deli mod that the asset originates from.
        // You can use it to access resources, information, or perform actions on behalf of the mod.

        // 'path' is the path to the asset within the mod's resources.
        // This will be identical across directories, zips, or any other source.
        // Note that this is delimited by forward slashes.
    }
}
```