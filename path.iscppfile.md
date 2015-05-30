Returns true if the specified path represents a C++ source code file, based on its file extension.

```lua
path.iscppfile("path")
```

### Parameters ###

`path` is the file system path to be tested.


### Return Value ###

True if the path matches a well-known C file extension, which currently includes `.cc`, `.cpp`, `.cxx`, `.c`, `.s`, `.m`, and `.mm`.


### Availability ###

Premake 4.0 or later.


### See Also ###

* [path.getextension](path.getextension)
* [path.hasextension](path.hasextension)
* [path.iscfile](path.iscfile)
* [path.iscppheader](path.iscppheader)
* [path.isframework](path.isframework)
* [path.islinkable](path.islinkable)
* [path.isobjectfile](path.isobjectfile)
* [path.isresourcefile](path.isresourcefile)
