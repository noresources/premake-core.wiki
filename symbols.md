Turn on/off debug symbol table generation.

```lua
symbols "switch"
```

By default, the generated project files will use the compilers default settings for debug symbol generation. This might be on, or off, or entirely dependent on the configuration.

### Parameters ###

`switch` can be 'On', 'Off' or 'Default'.

### Applies To ###

Project configurations.

### Availability ###

Premake 5.0 or later.

### Examples ###

This project generates debug symbol information for better debugging.

```lua
project "MyProject"
    symbols "On"
```

### See Also ###

 * [symbolspath](symbolspath)
