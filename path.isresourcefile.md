Returns true if the specified path represents a Windows resource file, based on its file extension.

```lua
path.isresourcefile("path")
```

### Parameters ###

`path` is the file system path to be tested.


### Return Value ###

True if the path matches has an **.rc** extension.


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
* [path.isobjectfile](path.isobjectfile)
