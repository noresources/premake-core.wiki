Returns true if the specified path represents a Cocoa framework bundle, based on its file extension.

```lua
path.isframework("path")
```

### Parameters ###

`path` is the file system path to be tested.


### Return Value ###

True if the path matches has a **.framework** extension.


### Availability ###

Premake 5.0 or later.


### See Also ###

* [path.getextension](path.getextension)
* [path.hasextension](path.hasextension)
* [path.iscfile](path.iscfile)
* [path.iscppfile](path.iscppfile)
* [path.iscppheader](path.iscppheader)
* [path.islinkable](path.islinkable)
* [path.isobjectfile](path.isobjectfile)
* [path.isresourcefile](path.isresourcefile)
