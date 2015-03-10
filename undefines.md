[Home](Home) > [Project API](Project API) > undefines

---

# undefines #

The **undefines** function removes preprocessor or compiler symbols from a project.

```
#!lua
undefines { "symbols" }
```

If a project includes multiple calls to **undefines** the lists are concatenated, in the order in which they appear in the script.

## Applies To ##

Solutions, projects, and configurations.

## Parameters ##

*symbols* specifies a list of symbols to be undefined.

## Examples ##

Undefine two symbols in the current project.

```
#!lua
undefines { "DEBUG", "TRACE" }
```
