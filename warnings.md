The **warnings** function controls the number of warnings that are shown by the compiler.

```
#!lua
warnings "value"
```

If no value is set for a configuration, the toolset's default warning level will be used.

### Parameters ###

*value* specifies the desired level of optimization:

| Value       | Description                                            |
|-------------|--------------------------------------------------------|
| Off         | Do not show any warning messages.                      |
| Default     | Use the toolset's default warning level.               |
| Extra       | Enable the toolset's maximum warning level.            |

### Applies To ###

Solutions, projects, and project configurations.

### Availability ###

Premake 5.0.

## Examples ##

```
#!lua
warnings "Extra"
```