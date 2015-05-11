The **makesettings** function adds arbitrary GNU make markup to a generated Makefile.

```lua
makesettings { "values" }
```

### Parameters ###

*values* specifies one or more lines to be written to the Makefile.


### Applies To ###

Configurations. Only used for makefile generating actions.


### Availability ###

Premake 5.0 or later.


### Examples ###

```lua
makesettings [[
  ifeq ($(strip $(DEVKITPPC)),)
    $(error "DEVKITPPC environment variable is not set")'
  endif
  include $(DEVKITPPC)/wii_rules'
]]
```
