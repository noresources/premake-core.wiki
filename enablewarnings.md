The **enablewarnings** function enables specific warnings.

```lua
enablewarnings { "warnings" }
```

### Parameters ###

**warnings** is a list of warnings to enable.

For Visual Studio, the MSC warning number should be used to specify the warning. On other compilers, the warning should be identified by name.

### Applies To ###

Solutions, projects, and configurations.

### Availability ###

Premake 5.0.

### See Also ###

* [disablewarnings](disablewarnings)
* [fatalwarnings](fatalwarnings)
