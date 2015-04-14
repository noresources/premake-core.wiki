The **prebuildmessage** function specifies a message to display to the user before starting execution of any specified [pre-build commands](prebuildcommands).

```
#!lua
prebuildmessage ("message")
```

### Applies To ###

Project configurations.

### Parameters ###

*message* is the message to be displayed.

### Examples ###

```
#!lua
project "MyProject"
   prebuildcommands { "copy dependencies/*.lib bin" }
   prebuildmessage "Copying dependencies..."
```

## See Also ##

* [prebuildcommands](prebuildcommands)
* [postbuildmessage](postbuildmessage)
* [prelinkmessage](prelinkmessage)