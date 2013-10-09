*Lots of information missing here; see the [old 4.x documentation](http://industriousone.com/configurations-0) for some of the missing details.*

## Build Configurations ##

(Coming soon.)

## Platforms ##

"Platforms" is a bit of a misnomer here; once again I am following the Visual Studio nomenclature. Really, platforms are just another set of build configuration names, providing another axis on which to configure your project.

```
#!lua
configurations { "Debug", "Release" }
platforms { "Win32", "Win64", "Xbox360" }
```

Once set, your listed platforms will appear in the Platforms list of your IDE. So you can choose a "Debug Win32" build, or a "Release Xbox360" build, or any combination of the two lists.

Just like the build configurations, the platform names have no meaning on their own. You provide meaning by applying settings using the [configuration](configuration) function.

```
#!lua
configurations { "Debug", "Release" }
platforms { "Win32", "Win64", "Xbox360" }

configuration { "Win32" }
    system "Windows"
    architecture "x32"

configuration { "Win64" }
    system "Windows"
    architecture "x64"

configuration { "Xbox360" }
    system "Xbox360"
```

Unlike build configurations, platforms are completely optional. If you don't need them, just don't call the platforms function at all and the toolset's default behavior will be used.

Platforms are just another form of build configuration. You can use all of the same settings, and the same scoping rules apply. You can use the [system()](system) and [architecture()](architecture) settings without platforms, and you can use otherwise non-platform settings in a platform configuration. If you've ever done build configurations like "Debug Static", "Debug DLL", "Release Static", and "Release DLL", platforms can really simplify things. 

```
#!lua
configurations { "Debug", "Release" }
platforms { "Static", "DLL" }

configuration { "Static" }
    kind "StaticLib"

configuration { "DLL" }
    kind "SharedLib"
    defines { "DLL_EXPORTS" }
```

## Per-Project Configurations ##

Configurations and platform lists may now be specified per-project. As an example, a project that should build for Windows, but not for a game console, can remove that platform:

```
#!lua
solution "MySolution"
    configurations { "Debug", "Release" }
    platforms { "Windows", "PS3" }

project "MyProject"
    removeplatforms { "PS3" }
```

A related feature, configuration maps, translate a solution-level configuration to project-level values, allowing projects with different configuration and platform lists to be combined in a single solution. For example, a unit test library might be configured with the generic debug and release configurations.

```
#!lua
project "UnitTest"
    configurations { "Debug", "Release" }

```

To reuse that test project in a solution which contains a more complex set of configurations, create a mapping between the two sets of configurations.

```
#!lua
solution "MySolution"
    configurations { "Debug", "Development", "Profile", "Release" }

project "UnitTest"
    configmap {
        ["Development"] = "Debug",
        ["Profile"] = "Release"
    }
```

It is important to note that projects can't *add* new configurations to the solution. They can only remove support for existing solution configurations, or map them to a different project configuration.