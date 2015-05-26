Specifies the system library search paths.

```lua
syslibdirs { "paths" }
```

For Visual Studio, these paths are placed in the "VC++ Directories" properties panel. For all other tools they are treated as a normal library search path.

### Applies To ###

Solutions, projects, and configurations.

### Availability ###

Premake 5.0 or later.

### Parameters ###

*paths* specifies a list of library search directories. Paths should be specified relative to the currently running script file.

### Examples ###

Define two system include file search paths.

```lua
sysincludedirs { "../lua/include", "../zlib" }
```

You can also use wildcards to match multiple directories. The * will match against a single directory, ** will recurse into subdirectories as well.

```lua
sysincludedirs { "../includes/**" }
```

### See Also ###

* [includedirs](includedirs)
* [syslibdirs](syslibdirs)
