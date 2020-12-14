## 1. Create a mod directory
Simply create a directory within the `mods/` directory. The name does not matter, it has nothing to do with the mod itself.

## 2. Create a `manifest.json`
Create a `manifest.json` file within the new mod directory and populate it with at least the required properties.  
Below is an example of a manifest. The lines in green are required, and the lines in red are comments:
```diff
+    {
-      This must be unique. Recommended is reverse-domain notation or [author].[name]
+      "guid": "alice.example",
+      "version": "1.0.0",
-      Mods that you require in your assets
       "dependencies": {
         "charlie.exutils": "1.0.0"
       },
-      This is the name that is shown to users. Does not need to be unique.
       "name": "Alice's Example Mod",
       "authors": [
         "Alice",
         "Bob"
       ],
-      There MUST be at least 1 asset in either of the following tables. Failure to do so will cause the mod to fail to load.
       "patcher": {
         "Assembly-CSharp.mm.dll": "monomod"
       },
       "runtime": {
-        This loader was declared as 'exutils.writer' as a convention.
-        Not all loaders will be prefixed with the mod GUID, but it is recommended for loaders to do so.
         "example_content.json": "exutils.writer",
         "ExampleMod.dll": "assembly"
       }
+    }
```

If you're going to copy that example to your own JSON, remember to remove the `+`s and `-`s.

## 3. Populate your assets
As seen in the previous example, assets are split into `patcher` and `runtime`:

Patcher assets execute at the BepInEx patcher stage. This should be restricted to as few `assembly` assets as possible, as loading assemblies causes the references of those assemblies to be unpatchable.

Runtime assets execute at the BepInEx plugin stage. This stage is free reign; do whatever you want here. Patcher loaders carry over, but many of them likely do not function (after all, the assemblies have already been patched).

To add an asset, simply insert the path and loader into one of the tables describe above. Remember:
- Paths are relative to `manifest.json`
- Paths are split by `/` (not `\` [which is invalid JSON], or `\\`)
- Use trailing slashes for paths to directories
- Globs are supported!
  - `?` - Matches 1 character of a file name
  - `*` - Matches 1 or more characters of a file name
  - `**` - Matches 1 or more characters of a path

## 4. Archive the mod contents
To convert a directory mod to an archive mod, simply zip the contents of the directory. **Do not zip the directory itself**. If you zip the directory itself, the mod will fail to load.

An optional (but heavily recommended) step is to rename the file from `.zip` to `.deli`. This technically changes nothing, but users will understand where to put it and not to extract the archive.