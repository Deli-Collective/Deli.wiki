Asset readers are the fundamental components of Deli. They create instances of types, like `string`, from byte arrays. In other words, they're deserializers.

### Example
```cs
// This is the quick way of adding an asset reader.
// The only requirement is to have a parameterless constructor.
[QuickUnnamedBind]
public class CsvAssetReader : IAssetReader<string[,]>
{
    public string[,] ReadAsset(byte[] raw)
    {
        // 'raw' is the raw data of the file that is being read.
    }
}
```

## JSON
Because JSON deserialization is used for loading the mod manifest, there's a lot of boilerplate done. Deli already has objects in its kernel to read and parse the JSON (`JObject`s), all that's needed is to convert it to a type.

### Example
```cs
// This is the data that you are going to use. You can use all of your usual Newtonsoft.Json goodness.
public class MyJson
{
    // Serialized as "myText"
    public string MyText;

    // Serialized as "myInteger"
    [JsonProperty("myInteger")]
    public int MyMisnomerInteger;
}

// A quickbind is too simple for what we need to do, but don't worry! It's still very easy!
internal class MyJsonAssetReaderEntry : IEntryModule<MyJsonAssetReaderEntry>
{
    // This gets called by Deli via ADepIn when the assembly is being loaded.
    public void Load(IServiceKernel kernel)
    {
        // Adds an 'IAssetReader<Option<MyJson>>' to the kernel.
        kernel.BindJson<MyJson>();

        // The type of asset reader is 'Option<...>' for erroring purposes.
        // The reader will return None if the JSON or type fails to parse.
        // Both failures are logged as warnings, so there is no need to implement error reporting.
        // You still need to handle the errors, or throw them via an 'Unwrap' or 'Expect' call.
    }
}
```