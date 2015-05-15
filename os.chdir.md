The **os.chdir** function changes the current working directory.

```lua
ok, err = os.chdir("path")
```

### Parameters ###

*path* is the file system path to the new working directory.

### Return Value ###

**True** if successful, otherwise **nil** and an error message.

### See Also ###

* [os.getcwd](os.getcwd)
* [os.mkdir](os.mkdir)
