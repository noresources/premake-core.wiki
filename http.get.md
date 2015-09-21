Gets an HTTP resource from the specified URL as a string.

```lua
http.get("url", progress, headers)
```

### Parameters ###

`url` is the URL to be downloaded. `file` is the destination path where the resource will be saved. `progress` is an optional Lua callback function that receives two numeric arguments representing total and current download progress in bytes. `headers` is an optional Lua table with HTTP headers to be used on the request.


### Return Value ###

Resource as a string if successful, otherwise nil and an error message.


### Examples ###

```lua
local res = http.get("http://example.com/api.json")
```

```lua
local res = http.get("http://example.com/api.json", nil, {"From: Premake", "Referer: Premake"})
```


### Remarks ###

HTTPS requests are not supported yet.


### Availability ###

Premake 5.0 or later.


### See Also ###

* [http.download](http.download)