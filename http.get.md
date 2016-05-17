Gets an HTTP resource from the specified URL as a string.

```lua
http.get(url, { options })
```

### Parameters ###

`url` is the URL to be downloaded. 

`options` is a table of options used for this HTTP retrieval

 * `progress` is a Lua callback function that receives two numeric arguments representing total and current download progress in bytes. 
 * `headers` is a Lua table with HTTP headers to be used on the request.
 * `userpwd` is a username and optional password in the format of username:password which will be used to authenticate the request
 * `username` is the username which will be used to authenticate the request
 * `password` is the password which will be used to authenticate the request

### Return Value ###

Resource as a string if successful, otherwise nil and an error message.

### Examples ###

```lua
local result, error = http.get("http://example.com/api.json")
```

```lua
function progress(total, current)
  local ratio = current / total;
  ratio = math.min(math.max(ratio, 0), 1);
  local percent = math.floor(ratio * 100);
  print("Download progress (" .. percent .. "%/100%)")
end

local result, error = http.get("http://example.com/api.json", {
    progress = progress,
    headers = { "From: Premake", "Referer: Premake" }, 
    userpwd = "username:password"
})
```

### Backward compatible function signature ###

The previous signature of this function was

```lua
http.get(url, progress, headers)
```

and continues to be supported. This is equivalent to

```lua
http.get(url, { progress = progress, headers = headers })
```

### Availability ###

Premake 5.0 or later.

### See Also ###

* [http.download](http.download)