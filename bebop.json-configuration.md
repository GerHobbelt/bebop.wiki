You can create a JSON config file to define your project's compiler options. Run `bebopc --config` with an explicit path to a config, or `bebopc` by itself to automatically locate the nearest `bebop.json` by recursively searching up the directory tree, similar to `tsconfig.json`. Any other arguments passed will be used as overrides.
The [Visual Studio Code extension](https://marketplace.visualstudio.com/items?itemName=rainway.bebop) will automatically use `bebop.json` for compilation if it is present.
```json
{
  "inputFiles": [
    "input/schema1.bop",
    "input/schema2.bop"
  ],
  "inputDirectory": "input",
  "namespace": "Example",
  "generators": [
    {
      "alias": "cs",
      "outputFile": "csharp-output/models.cs"
    },
    {
      "alias": "ts",
      "outputFile": "typescript-output/models.ts"
    }
  ]
}
```
* `inputFiles` or `inputDirectory`: The location of your .bop schema files. Relative to the location of the config file itself.
* `namespace`: Optional namespace used for generated models.
* `generators`: A list of code generator config objects to specify your output targets, structured as follows:
    * `alias`: Defines the output language. Either `"ts"` for TypeScript, `"cs"` for C# or `"dart"` for Dart.
    * `outputFile`: Path to output file. Relative to the config file.