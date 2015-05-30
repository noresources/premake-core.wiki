Returns an array of strings, each of which is a substring formed by splitting on the provided pattern.

```lua
parts = string.explode("str", "pattern")
```

### Parameters ###

`str` is the string to be split. *pattern* is the separator pattern at which to split; it may use Lua's pattern matching syntax.


### Return Value ###

A list of substrings.


### Availability ###

Premake 4.0 or later.


### See Also ###

* [string.startswith](string.startswith)
