Asset loaders are classes that tell Deli how to load specific types of content. When you register an asset loader under a given name, Deli will call your loader for each asset using that loader name.

This allows for a couple things:
* Implicit support for other mods to add custom content and let your loader load it.
* Modularized code; it is much cleaner

### Example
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

### JSON Example
This is just a demonstration of using a [JSON asset reader](https://github.com/nrgill28/Deli/wiki/Asset-Readers#json), for those unfamiliar with the `Option<T>` type.

```cs
[QuickNamedBind("my_json")]
public class MyJsonModuleLoader : IAssetLoader
{
    public void LoadAsset(IServiceKernel kernel, Mod mod, string path)
    {
        // MyJson, wrapped in 2 layers of option.
        // outer: the success of the 'Get' (raw IO).
        // inner: the success of the 'JObject' and 'MyJson' parse.
        Option<Option<MyJson>> content = mod.Resources.Get<Option<MyJson>>(path);

        // Converts the nested option to a singular option.
        // It now represents the inner and outer layer combined.
        Option<MyJson> flattened = content.Flatten();

        // Throws an exception with generic message if there is no value.
        // Good for prototyping.
        MyJson unwrapValue = flattened.Unwrap();

        // Same as Unwrap, but it uses a provided message.
        // Good for releases and debugging, just use unique messages.
        MyJson expectValue = flattened.Expect("Failed to acquire some very important data");
    }
}