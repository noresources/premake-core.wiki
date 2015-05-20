Returns true if the specified path represents an object file, based on its file extension.

```lua
path.isobjectfile("path")
```

### Parameters ###

*path* is the file system path to be tested.


### Return Value ###

True if the path matches a well-known object file extension, which currently includes **.o**, and **.obj**.


### Availability ###

Premake 5.0 or later.


### See Also ###

* [path.getextension](path.getextension)
* [path.hasextension](path.hasextension)
* [path.iscfile](path.iscfile)
* [path.iscppfile](path.iscppfile)
* [path.iscppheader](path.iscppheader)
* [path.isframework](path.isframework)
* [path.islinkable](path.islinkable)
* [path.isresourcefile](path.isresourcefile)
