The **externalRule** function provides a way to reference rules that were created manually, outside of Premake.

```
#!lua
externalRule ("ruleName")
```

The externalRule() function behaves just like [rule()](rule), except that it does not output any rule file(s) at project generation time. You may use it to reference a hand-written or pre-existing rule file.


### Parameters ###

*ruleName* is name of the rule. As with [rule()](rule), it is used as the default file name, and may be overridden with [filename](filename) and [location](location).


### Availability ###

Premake 5.0 or later; currently Visual Studio only.


## Examples ##

```
#!lua
externalRule "luac"
  location "../rules"
  filename "lua-to-c"

  propertyDefinition {
    name = "StripDebugInfo",
    kind = "boolean",
  }
```

You do not need to specify all of the properties in the rule, only those you intend to set from your project scripts.

The external rule file does not need to exist at the time the solution is generated.
