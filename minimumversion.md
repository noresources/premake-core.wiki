Specifies the minimum version of Premake required to run a project script.

```lua
minimumversion ("version", { "module", version }, ...)
```

If the minimum version requirement is not met, Premake will display an error message and stop execution of the script.

**This is still just a proposal, and has not yet been implemented.**


### Parameters ###

`version` is a string version identifier of the form `"major.minor.patch.dev"`. **Major**, **minor**, and **patch** are integer numbers, i.e. "4" or "5", and higher numbers are considered greater than lower numbers. **Dev** is a development version, such as "alpha1" for the first alpha release or "beta3" for the third beta.

Trailing parts of the version may be omitted, in which case any value is considered acceptable. See below for examples.

Optionally, one or more third-party module versions may be specified as name-version pairs. Again, see below for examples.


### Availability ###

Premake 5.0 or later.


### Examples ###

Require Premake version 5.0 or later.

```lua
minimumversion "5.0"

-- or just...
minimumversion "5"
```

Require Premake 4.4 or later.

```lua
minimumversion "4.4"
```

Require a version 5.0 alpha 3 or later.

```lua
minimumversion "5.0.0.alpha3"
```

Require Premake 5.0, and version 1.1 of the (imaginary) "foo" module.

```lua
minimumversion ("5.0.", { "foo", "1.1" })
```

Require Premake 5.0, and version 1.1 of the "foo" module and 2.0 of the (also imaginary) "bar" module.

```lua
minimumversion ("5.0.", { "foo", "1.1" }, { "bar", "2.0" })
```

### See Also ###

* [_PREMAKE_VERSION](_PREMAKE_VERSION)
