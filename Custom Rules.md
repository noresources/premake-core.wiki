Rule file generation is a new and experimental feature of Premake 5.0, which currently only supports Visual Studio. It allows you describe how to build a particular kind of file, similar to [custom build commands](Custom_Build_Commands), but in a more generic way, and with variables that can be set in your project script.

At generation time, Premake will output the appropriate rule files for the target action, just as it does for solutions and projects.  For Visual Studio, Premake will generate RuleName.props, RuleName.targets, and RuleName.xml. Currently, no other actions are supported.

The documentation for this feature is still very incomplete. Feel free to ask questions over on the developer forums.

### Your First Rule ###

To define a build rule, use the [rule](rule) and [fileExtension](fileExtension) functions:

```
#!lua
rule "luac"
  fileExtension ".lua"

  -- (TODO: add command lines and outputs)
```

To use this rule in a project:

```
#!lua
project "MyProject"
  rules { "luac" }
```


### Rule Properties ###

You can define properties for the rule with [propertyDefinition](propertyDefinition), including default values which can be overridden by specific project configurations.

```
#!lua
rule "luac"
  fileExtension ".lua"

  propertyDefinition {
    name = "StripDebugInfo",
    kind = "boolean",
    value = false,
    -- (TODO: show additional files like displayName, etc.)
  }
```

To set this variable for a specific configuration, Premake will create a setter function of the format *ruleName*Vars().

```
#!lua
project "MyProject"
  rules { "luac" }

  filter { "configurations:Release" }
    luacVars {
      StripDebugInfo = true
    }
```
