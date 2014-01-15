The **prelinkmessage** function specifies a message to display to the user before starting execution of any specified [pre-link commands](prelinkcommands).

```
#!lua
prelinkmessage ("message")
```

### Applies To ###

Project configurations.

### Parameters ###

*message* is the message to be displayed.

### Examples ###

```
#!lua
project "MyProject"
   prelinkcommands { "copy dependencies/*.lib bin" }
   prelinkmessage "Copying dependencies..."
```

## See Also ##

* [prelinkcommands](prelinkcommands)
* [prebuildmessage](prebuildmessage)
* [postbuildmessage](postbuildmessage)