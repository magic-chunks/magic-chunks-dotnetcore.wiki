![Magic Chunks](https://raw.githubusercontent.com/wiki/sergeyzwezdin/magic-chunks/images/title.png)

In some cases you may want to transform configuration files during the build process. The most famous tool in this area is [XDT](https://msdn.microsoft.com/en-us/library/dd465326.aspx). It allow to to make transformations for XML-based configuration.

The problem here is modern frameworks now using not only XML, but also JSON and other types of configuration files. In these cases you can't use XDT and config transformations could be a pain.

**Magic Chunks** is a library that wants to fill this gap. It allows you to transform different types of configuration files including XML, JSON and YAML.

- [[How it works|How-it-works]]
- [[Getting started|Getting-started]]
- [[Document types|Document-types]]
  - [[XML|Xml]]
  - [[JSON|Json]]
  - [[YAML|Yaml]]
- [[Integration into your build system|Integration-into-your-build-system]]
  - [[MSBuild|MSBuild]]
  - [[Cake|Cake]]
  - [[Powershell|Powershell]]
  - [[PSake|PSake]]
  - [[Visual Studio Team System extension|Visual-Studio-Team-System-extension]]
  - [[.NET projects|.NET-projects]]
- [[Contribution guidelines|Contribution-guidelines]]
