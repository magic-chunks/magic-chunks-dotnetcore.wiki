In some cases you may want to transform configuration files during the build process. The most famous tool in this area is [XDT](https://msdn.microsoft.com/en-us/library/dd465326.aspx). It allow to to make transformations for XML-based configuration.

The problem here is modern frameworks now using not only XML, but also JSON and other types of configuration files. In these cases you can't use XDT and config transformations could be a pain.

**Magic Chunks** is a library that wants to fill this gap. It allows you to transform different types of configuration files including XML, JSON and YAML.

- [[How it works|how-it-works]]
- [[Getting started|getting-started]]
- Document types
  - XML
  - JSON
  - YAML
- Integration into your build system
  - MSBuild
  - Cake
  - Powershell
  - PSake
  - Visual Studio Team System extension
- Contribution guidelines
