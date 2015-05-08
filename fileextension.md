The **fileextension** function specifies the target file extensions for a [custom build rule](Custom-Rules).

```lua
fileextension "ext"
```

### Parameters ###

*ext* is the target file extension for the rule, including the leading dot.


### Applies To ###

Rules.


### Availability ###

Premake 5.0 or later.


### Examples ###

```lua
rule "Cg"
  display "Cg Compiler"
  fileextension ".cg"
```


### See Also ###

* [Custom Rules](Custom-Rules)
* [rule](rule)
