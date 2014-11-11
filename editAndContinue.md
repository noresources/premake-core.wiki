The **editAndContinue** function turns the edit-and-continue features of a toolset or platform on and off.

```
#!lua
editAndContinue "value"
```

If no value is set for a configuration, the toolset's default setting (usually "On") will be used.

### Parameters ###

*value* is a boolean value, i.e. "On" or "Off".

### Applies To ###

Solutions, projects, and project configurations.

### Availability ###

Premake 5.0.

## Examples ##

```
#!lua
-- Turn off edit and continue
editAndContinue "Off"
```
