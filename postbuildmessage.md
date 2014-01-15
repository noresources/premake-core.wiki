The **postbuildmessage** function specifies a message to display to the user before starting execution of any specified [post-build commands](postbuildcommands).

```
#!lua
postbuildmessage ("message")
```

### Applies To ###

Project configurations.

### Parameters ###

*message* is the message to be displayed.

### Examples ###

```
#!lua
project "MyProject"
   postbuildcommands { "copy dependencies/*.lib bin" }
   postbuildmessage "Copying dependencies..."
```

## See Also ##

* [postbuildcommands](postbuildcommands)
* [prebuildmessage](prebuildmessage)
* [prelinkmessage](prelinkmessage)