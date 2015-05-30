Creates a new solution, and make it the active configuration scope.

```lua
solution ("name")
```

Solutions are the top-level objects in a Premake build script, and are synonymous with a Visual Studio solution. Each solution contains one or more projects, which it turn contain the settings to generate a single binary target.

### Parameters ###

`name` is a unique name for the solution. If a solution with the given name already exists, it is made active and returned.

If no name is given, the current solution scope is returned, and also made active.

If "\*" is used, the "root" configuration scope, which applies to all solutions, is selected and nil is returned.

By default, the project name will be used as the file name of the generated project file; be careful with spaces and special characters. You can override this default with the [filename](filename) call.

### Availability ###

Premake 4.0 or later.

### Examples ###

Create a new solution named "MySolution", with debug and release build configurations.
```lua
solution "MySolution"
   configurations { "Debug", "Release" }
```

### See Also ###

* [project](project)
* [configuration](configuration)
* [location](location)
* [filename](filename)
