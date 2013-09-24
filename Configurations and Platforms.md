*Lots of information missing here; see the [old 4.x documentation](http://industriousone.com/configurations-0) for some of the missing details.*

Configurations and platform lists may now be specified per-project. As an example, a project that should build for Windows, but not for a game console, can remove that platform:

```
#!lua
solution "MySolution"
    configurations { "Debug", "Release" }
    platforms { "Windows", "PS3" }

project "MyProject"
    removeplatforms { "PS3" }
```

A related feature, configuration maps, translate a solution-level configuration to project-level values, allowing projects with different configuration and platform lists to be combined in a single solution. For example. a unit test library might be configured with the generic debug and release configurations.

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