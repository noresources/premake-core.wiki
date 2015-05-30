Sets the programming language used by a project.

```lua
language ("lang")
```

### Parameters ###

`lang` is the language identifier. Premake supports `C`, `C++`, and `C#` out of the box. Other languages may be added by [add-on modules](Modules).

### Applies To ###

Project configurations.

### Availability ###

Premake 4.0 or later.

### Examples ###

Set the project language to C++.

```lua
language "C++"
```

Set the project language to C#

```lua
language "C#"
```
