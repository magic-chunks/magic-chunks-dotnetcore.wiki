**Magic Chunks** have integrated build task for [MSBuild](https://msdn.microsoft.com/en-us/library/dd393574.aspx) projects. To use it download [latest release](https://github.com/sergeyzwezdin/magic-chunks/releases) manually or get it directly from [Nuget](https://www.nuget.org/packages/MagicChunks/).

Steps to setup config transformations at MSBuild project:

**Step 1:** Import `MagicChunks.targets` into your msbuild file.
```xml
<Import Project="tools\MagicChunks.targets" />
```

**Step 2:** Define transformation collection. For this purpose you have to use `ItemGroup` element. For instance, to define collection named `TransformsXml` you need to write such piece of code:
```xml
<ItemGroup>
    <TransformsXml Include="configuration/system.web/authentication/@mode">
        <Value>Forms</Value>
    </TransformsXml>
    <TransformsXml Include="configuration/system.web/httpRuntime">
        <Value>125</Value>
    </TransformsXml>
    ...
  </ItemGroup>
```

**Step 3:** Run `TransformConfig` task:
```xml
<TransformConfig Path="Web.config" Trasformations="@(TransformsXml)" />
```

## TransformConfig task

`TransformConfig` task have following parameters:

- `Path` − path to source file.
- `Target` − path to target file (default value: same as `Path` parameter).
- `Type` − type of document: `Xml`, `Json`, `Yaml` and so on (default value: `auto` - library will detect document type automatically).
- `Trasformations` − key-valued collection of transformations.

You can find complete sample msbuild script [here](https://github.com/sergeyzwezdin/magic-chunks/tree/master/samples/msbuild).
