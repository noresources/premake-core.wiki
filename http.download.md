Downloads an HTTP resource from the specified URL to a file.

```lua
http.download("url", "file", progress, headers)
```

### Parameters ###

`url` is the URL to be downloaded. `file` is the destination path where the resource will be saved. `progress` is an optional Lua callback function that receives two numeric arguments representing total and current download progress in bytes. `headers` is an optional Lua table with HTTP headers to be used on the request.


### Return Value ###

True if successful, otherwise nil and an error message.


### Examples ###

```lua
http.download("http://example.com/file.zip", "file.zip")
```

```lua
http.download("http://example.com/file.zip", "file.zip", nil, {"From: Premake", "Referer: Premake"})
```


### Remarks ###

HTTPS requests are not supported yet.


### Availability ###

Premake 5.0 or later.


### See Also ###

* [http.get](http.get)