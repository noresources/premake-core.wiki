The `toolset` function choose the compiler, linker, etc. which are used to build a project or configuration.

```lua
toolset ("identifier")
```

If no toolset is specified for a configuration, the system or IDE default will be used.

### Parameters ###

*identifier* is a string identifier for the toolset. Premake includes the following toolsets by default; others may be added by third-party modules:

  * `clang`: [Clang](http://clang.llvm.org)
  * `dotnet`: The system's default C# compiler
  * `gcc`: [GNU Compiler Collection](https://gcc.gnu.org)
  * `msc`: Microsoft C/C++ compiler

### Applies To ###

Solutions, projects, and project configurations.

### Availability ###

Premake 5.0 and later.
