Specifies the minimum version of Premake required to run a project script.

```lua
minimumversion (version)
```

If the minimum version requirement is not met, Premake will display an error message and stop execution of the script.


### Parameters ###

`version` is a string version identifier of the form `"major.minor.patch.dev"`, or a table of the form `{ "major", "minor", "patch", "dev" }`.

Trailing parts of the version may be omitted, in which case any value is considered acceptable. See below for examples.

**Major**, **minor**, and **patch** are integer numbers, i.e. "4" or "5", and higher numbers are considered greater than lower numbers.

**Dev** is a development version, such as "alpha1" for the first alpha release or "beta3" for the third beta.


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


### See Also ###

* [_PREMAKE_VERSION](_PREMAKE_VERSION)
