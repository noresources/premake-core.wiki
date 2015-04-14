The **cleanExtensions** function specifies one or more file extensions to find and remove when cleaning the project.

```
#!lua
cleanExtensions { ".ext1", ".ext2" }
```

This function is currently implemented only for Visual Studio 201x.

### Parameters ###

A list of dot-prefixed file extensions to be cleaned.

### Applies To ###

Solutions, projects, and project configurations.

### Availability ###

Premake 5.0 or later.

## Examples ##

Remove .zip files from the output directory when cleaning.

```
#!lua
cleanExtensions { ".zip" }
```
